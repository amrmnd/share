# Cilium ClusterMesh 글로벌 서비스 부하 편중 분석 (StarRocks → AIStor)

Cilium ClusterMesh의 global service로 상대 클러스터의 AIStor(MinIO)에 접근할 때 **특정 서버 두 대에만 부하가 몰리는** 현상의 원인과 확인 방법을 정리한 문서입니다.

**대상 환경**

- CNI: Cilium (kube-proxy replacement, native routing), BGP, ClusterMesh
- 클라이언트: StarRocks BE/CN (내장 AWS SDK C++ S3 클라이언트)
- 서버: 상대 클러스터의 AIStor (MinIO), global service(`service.cilium.io/global: "true"`)로 노출

**결론 요약**: "두 서버에만 부하가 몰린다"는 증상의 원인은 보통 다음 중 하나입니다.

- **A. 경로/설정 문제**: 원격 백엔드가 LB 대상에 없거나, global service가 아닌 다른 경로(원격 VIP, 특정 Pod DNS)를 쓰고 있음
- **B. 연결 고정**: 백엔드는 다 있는데 AWS SDK의 keep-alive 커넥션 풀 때문에 연결이 일부 서버에 고정됨 (가장 유력)
- **C. LB 문제가 아님**: AIStor 내부 구조(서버 풀 배치, 리밸런스, heal 등)

---

## 1. 실제로 어떤 경로로 접속하는지 확인

StarRocks에 설정된 endpoint를 확인합니다.

```sql
SHOW STORAGE VOLUMES;
DESC STORAGE VOLUME <name>;                  -- shared-data 모드: aws.s3.endpoint 확인
SHOW CATALOGS; SHOW CREATE CATALOG <name>;   -- external catalog를 쓰는 경우
```

BE/CN Pod 안에서 그 이름이 어떤 IP로 해석되는지 봅니다.

```bash
kubectl exec -it <be-pod> -- getent hosts <endpoint host>
```

| 해석 결과 | 의미 |
|---|---|
| 로컬 클러스터의 **global service ClusterIP** | ClusterMesh 경로입니다. 연결마다 Cilium socket-LB가 원격 Pod 중 하나를 고릅니다 |
| 상대 클러스터의 **LoadBalancer VIP** | **ClusterMesh와 관계없습니다.** 라우터 ECMP → 원격 노드 → eTP=Cluster SNAT 경로를 탑니다([StarRocks Arrow Flight 외부 접속 성능 분석](StarRocks%20Arrow%20Flight%20외부%20접속%20성능%20분석.md)의 우회 경로 문제가 그대로 적용됨) |
| **headless / 특정 Pod DNS** (`aistor-0.aistor-hl...`) | 처음부터 특정 서버로 고정됩니다 |

---

## 2. ClusterMesh / global service 설정 확인

### 2.1 ClusterMesh 연결 상태

```bash
cilium clustermesh status --context <cluster1> --wait
cilium clustermesh status --context <cluster2> --wait
kubectl -n kube-system exec ds/cilium -- cilium-dbg troubleshoot clustermesh
kubectl -n kube-system exec ds/cilium -- cilium-dbg status --verbose | grep -iA5 clustermesh
```

- 모든 노드가 원격 클러스터에 연결되어 있는지 확인합니다.
- 동기화된 서비스와 엔드포인트 수가 0이 아닌지 확인합니다.
- cluster ID와 cluster name이 클러스터마다 다른지 확인합니다.

### 2.2 서비스 어노테이션

```bash
for c in cluster1 cluster2; do
  kubectl --context $c -n <ns> get svc <svc> -o jsonpath='{.metadata.annotations}{"\n"}'
done
```

- **두 클러스터 모두에** 이름과 namespace가 같은 Service가 있고, `service.cilium.io/global: "true"`가 붙어 있어야 합니다.
- `service.cilium.io/affinity: local`: 정상인 로컬 백엔드가 있으면 원격 백엔드는 쓰지 않습니다. 로컬 클러스터에 AIStor Pod가 없다면 영향은 없지만, 로컬 Service의 selector에 다른 Pod가 걸려 있지 않은지 확인합니다.
- `service.cilium.io/shared: "false"`: 이 어노테이션이 붙은 클러스터는 자기 엔드포인트를 다른 클러스터에 공유하지 않습니다. **AIStor가 있는 클러스터**의 Service에 붙어 있으면 안 됩니다.
- 배포 환경이나 버전에 따라 namespace에 `clustermesh.cilium.io/global` 어노테이션이 필요할 수도 있습니다. 사용 중인 버전 문서를 확인합니다.

### 2.3 데이터패스에 원격 백엔드가 들어가 있는지 (확정 단계)

**BE가 있는 노드의** cilium agent에서 확인합니다.

```bash
kubectl -n kube-system exec <BE 노드의 cilium pod> -- \
  cilium-dbg service list --clustermesh-affinity | grep -A30 <global svc ClusterIP>
kubectl -n kube-system exec <BE 노드의 cilium pod> -- \
  cilium-dbg bpf lb list | grep -A30 <global svc ClusterIP>
```

- 원격 AIStor Pod IP가 **모두** 백엔드 목록에 있는지 확인합니다.
- `(preferred)` 표시가 일부 백엔드에만 붙어 있다면 affinity 설정 때문입니다.

### 2.4 native routing에서 원격 Pod로 갈 수 있는지

native routing에서는 상대 클러스터의 PodCIDR로 가는 경로가 언더레이(BGP)에 있어야 하고, 두 클러스터의 PodCIDR이 겹치면 안 됩니다.

```bash
kubectl exec -it <pod> -- curl -m3 http://<원격 aistor pod IP>:9000/minio/health/live
```

원격 백엔드가 목록에는 있는데 갈 수 없다면, 부하가 쏠리기보다는 간헐적인 접속 실패나 타임아웃으로 나타납니다.

---

## 3. 부하의 종류 나누기: 요청 수가 쏠리는가, 디스크가 쏠리는가

AIStor에서는 **요청을 받은 노드가 coordinator 역할**을 합니다. erasure 인코딩/디코딩, bitrot 해시 계산, TLS 처리, 다른 노드로의 데이터 분산을 그 노드가 담당합니다. 반면 디스크 I/O는 erasure set에 속한 모든 서버로 퍼집니다.

- **CPU와 네트워크만 두 서버에 쏠린다면**: 요청이 그 두 서버로만 들어오고 있다는 뜻입니다. LB나 연결 문제(A, B)입니다.
- **디스크 I/O도 두 서버에 쏠린다면**: AIStor 내부의 데이터 배치 문제(C)일 가능성이 큽니다.

서버별 요청 수 확인:

```bash
# 실시간 요청 trace: 결과에 처리한 노드가 표시됨
mc admin trace <alias> --call s3 -a
```

Prometheus를 쓴다면 S3 요청 메트릭(`minio_s3_requests_total` 등)을 **server 라벨별로** 비교합니다. 메트릭 이름은 AIStor/MinIO 버전(v2/v3 메트릭)에 따라 다를 수 있습니다.

---

## 4. 연결 고정 확인 (가장 유력한 원인)

Cilium LB는 **L4, 즉 연결 단위로** 백엔드를 고릅니다. 요청 단위가 아닙니다. AWS SDK C++는 기본적으로 libcurl 커넥션 풀에서 **keep-alive 연결을 재사용**하고, Cilium socket-LB는 **연결을 맺을 때(connect) 한 번만** 백엔드를 고릅니다. 그래서 다음 조건이 겹치면 늘 같은 서버로만 요청이 갑니다.

- BE/CN 수가 적다
- 동시 요청이 적어서 풀 안의 연결 몇 개만 계속 재사용된다
- 연결이 끊기지 않는다(AIStor 쪽 idle timeout보다 자주 요청이 간다)

### 4.1 새 연결(SYN)이 어느 백엔드로 가는지 집계

```bash
hubble observe --from-label <BE pod label> --to-namespace <aistor ns> \
  --tcp-flags SYN --last 10000 -o jsonpb | \
  jq -r '.flow.destination | "\(.cluster_name)/\(.pod_name)"' | sort | uniq -c
```

- **새 연결은 고르게 나뉘는데 부하는 쏠린다면**: 연결 재사용 때문입니다. Cilium LB는 정상입니다.
- **새 연결 자체가 두 서버로만 간다면**: 1~2번(경로, 백엔드 목록) 문제입니다.

### 4.2 BE별로 유지 중인 연결 수

```bash
kubectl exec <be-pod> -- ss -tn state established '( dport = :9000 or dport = :443 )' | wc -l
```

BE 하나당 연결이 몇 개 안 되고 오래 유지된다면 연결 고정이 확실합니다.

### 4.3 짧은 연결로 분산이 되는지 테스트

BE와 같은 namespace에 디버그 Pod를 띄우고 요청을 반복합니다. 매번 새 연결을 맺으므로 LB 분산만 따로 볼 수 있습니다.

```bash
for i in $(seq 200); do
  curl -s -o /dev/null -D - http://<endpoint>:9000/minio/health/live | grep -i x-amz-id-2
done | sort | uniq -c
```

- MinIO 계열에서는 `x-amz-id-2` 응답 헤더 값이 노드마다 다르게 나오므로 어느 노드가 응답했는지 구분할 수 있습니다. 버전에 따라 다를 수 있으니, 값이 하나만 나오면 4.1의 Hubble 방법을 씁니다.
- 여기서 고르게 나뉜다면 원인은 **SDK 커넥션 재사용**으로 확정됩니다.

### 4.4 쏠림을 만드는 그 밖의 Service 설정

```bash
kubectl -n <ns> get svc <svc> -o yaml | grep -E "sessionAffinity|trafficDistribution|internalTrafficPolicy|topology"
helm -n kube-system get values cilium | grep -iE "serviceTopology|algorithm"
```

- `sessionAffinity: ClientIP`: 같은 클라이언트의 연결은 항상 같은 백엔드로 갑니다.
- `trafficDistribution: PreferClose` 또는 topology-aware hints(`loadBalancer.serviceTopology=true`): 같은 zone의 백엔드를 우선합니다.
- `internalTrafficPolicy: Local`: 같은 노드의 백엔드만 사용합니다.

---

## 5. LB는 고른데 쏠리는 경우: AIStor 내부

```bash
mc admin info <alias>                 # 서버, 드라이브, 풀 구성과 상태
mc admin rebalance status <alias>     # 풀 사이 리밸런스가 진행 중인지
mc admin decommission status <alias>  # decommission이 진행 중인지
```

- **서버 풀이 여러 개인 경우**: 새로 쓰는 객체는 **여유 공간이 많은 풀**에 우선 배치됩니다. 최근에 확장한 풀이나 비어 있는 풀이 두 서버로 구성되어 있다면, 쓰기와 그 데이터를 읽는 I/O가 그 서버들에 몰립니다.
- **하드웨어/드라이브 구성 차이**: 두 서버만 드라이브 수가 다르거나, 오프라인 드라이브 때문에 heal 작업이 돌고 있을 수 있습니다.
- **scanner, heal, rebalance**: 이런 백그라운드 작업이 특정 노드에 부하를 주고 있을 수 있습니다.

---

## 6. 원인별 해결 방향

| 원인 | 대응 |
|---|---|
| SDK keep-alive 때문에 연결 고정 | ① StarRocks와 AIStor 사이에 **L7 LB를 둡니다**(요청 단위 분산, MinIO 계열에서 흔히 쓰는 nginx/HAProxy/sidekick + least_conn 방식) ② AIStor 쪽 idle 연결 timeout을 줄여서 연결이 주기적으로 다시 맺어지게 합니다(재연결 비용은 늘어남) ③ StarRocks의 object storage 관련 커넥션 설정을 검토합니다(BE config의 `object_storage_*` 항목, 버전별로 확인 필요) |
| 원격 VIP를 쓰고 있음 | endpoint를 **global service 이름**으로 바꿉니다. Pod에서 Pod로 바로 가므로 ECMP, SNAT 우회도 사라집니다 |
| headless / 특정 Pod DNS를 쓰고 있음 | 일반 ClusterIP global service로 바꿉니다 |
| 어노테이션 / affinity / shared 설정 | 2.2 항목대로 수정합니다 |
| 풀 배치나 리밸런스 | AIStor 용량 계획이나 리밸런스 작업에서 해결합니다. 네트워크 쪽 문제가 아닙니다 |

---

## 7. 권장 확인 순서

1. endpoint가 어떤 IP로 해석되는지 확인합니다 (1번).
2. `mc admin trace`나 메트릭으로 서버별 요청 수를 확인합니다 (3번).
3. Hubble로 SYN이 어느 백엔드로 가는지 집계합니다 (4.1).
4. 디버그 Pod에서 짧은 연결 분산 테스트를 합니다 (4.3).

이 네 가지면 원인이 경로 문제(A)인지, 연결 고정(B)인지, AIStor 내부 문제(C)인지 갈립니다.

## 참고

- Cilium ClusterMesh Load-balancing & Service Discovery: https://docs.cilium.io/en/stable/network/clustermesh/services/
- Cilium ClusterMesh Service Affinity: https://docs.cilium.io/en/stable/network/clustermesh/affinity/
