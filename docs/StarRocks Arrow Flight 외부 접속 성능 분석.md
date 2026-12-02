# StarRocks Arrow Flight 외부 접속 성능 분석 (Cilium + BGP 환경)

Kubernetes에 배포한 StarRocks에 Arrow Flight SQL 클라이언트로 접속할 때, **클러스터 내부 Pod**에서 접속하면 빠르고 **클러스터 외부 PC**에서 접속하면 크게 느려지는 현상의 원인과 점검 방법을 정리한 문서입니다.

**대상 환경**

- CNI: Cilium (kube-proxy replacement), **native routing 모드** (캡슐화 없음)
- 외부 노출: `type: LoadBalancer`, `externalTrafficPolicy: Cluster`
- LB IP: Cilium LB IPAM, `lbipam.cilium.io/sharing-key`로 여러 StarRocks 클러스터가 하나의 VIP를 공유하고 포트로 구분
- VIP 광고: Cilium BGP Control Plane

---

## 0. 배경: Apache Arrow Flight

- **Arrow**: 언어에 관계없이 같은 메모리 레이아웃을 쓰는 열 지향(columnar) 인메모리 포맷입니다.
- **Arrow Flight**: gRPC 위에서 Arrow 레코드 배치를 주고받는 RPC 프레임워크입니다. 데이터 본문을 Protobuf로 직렬화하지 않고 Arrow 버퍼 그대로 전송하므로, JDBC/ODBC처럼 행↔열 변환과 직렬화/역직렬화를 하는 비용이 없습니다.
- **주요 흐름**: `GetFlightInfo`로 스키마와 endpoint 목록(Ticket + Location)을 받은 뒤, 각 Location에 `DoGet(ticket)`을 호출해 레코드 배치 스트림을 받습니다. endpoint가 여러 노드에 있으면 **병렬로** 받을 수 있습니다.
- **Flight SQL**: Flight 위에 SQL 쿼리, prepared statement, 메타데이터 조회 등을 정의한 프로토콜입니다. ADBC나 Flight SQL JDBC 드라이버로 사용합니다.

```
Client ──GetFlightInfo──▶ FE
       ◀── endpoints: [BE1/ticketA, BE2/ticketB, BE3/ticketC]

Client ──DoGet(ticketA)──▶ BE1 ┐
Client ──DoGet(ticketB)──▶ BE2 ├─ 병렬 Arrow 스트림
Client ──DoGet(ticketC)──▶ BE3 ┘
```

---

## 1. StarRocks 데이터 경로: FE 프록시 모드 (가장 먼저 확인)

StarRocks(v3.5.1+)의 Arrow Flight SQL에서는 FE가 쿼리를 계획하고, 실제 데이터는 BE/CN 노드의 Arrow Flight 포트에서 받습니다. k8s에서는 BE 주소가 Pod IP나 내부 DNS라서 외부에서 직접 접근할 수 없습니다. 그래서 StarRocks는 **FE가 BE 데이터를 클라이언트로 중계하는 Arrow Flight 프록시 기능**을 제공합니다. 대신 성능 오버헤드가 어느 정도 생깁니다.

- `arrow_flight_proxy_enabled`: 프록시 모드 사용 여부 (기본값은 활성화)
- `arrow_flight_proxy`: 프록시 호스트명. 비어 있으면 현재 FE 노드가 프록시 역할을 함

**프록시 모드에서 느려질 수 있는 이유**

- 여러 BE가 병렬로 보내던 스트림이 **FE 한 대로 모여서** 병목이 됩니다. FE의 NIC, CPU, JVM 메모리/GC가 처리량 상한이 됩니다.
- 네트워크 홉이 하나 더 생기고, 데이터를 한 번 더 복사합니다.

**확인할 것**

- 클러스터 내부 클라이언트와 외부 클라이언트의 세션 설정이 같은지 확인합니다. 내부에서는 BE에서 직접 병렬로 받고, 외부에서만 FE를 거치고 있을 수 있습니다.
- 클라이언트에서 `GetFlightInfo` 결과의 `endpoints[].locations`를 출력해서 실제로 어느 주소에서 데이터를 가져오는지 확인합니다.
- 프록시를 끈 상태에서 외부 PC가 Pod IP나 내부 DNS로 접속을 시도하면, 연결 타임아웃과 재시도가 지연의 대부분을 차지할 수 있습니다.

참고: https://docs.starrocks.io/docs/unloading/arrow_flight/

---

## 2. eTP=Cluster + BGP ECMP + SNAT 때문에 생기는 우회 경로

**외부 PC에서 오는 트래픽**

```
PC → 라우터 (ECMP로 아무 노드 선택) → 노드 A (FE Pod 없음)
   → [Cilium이 DNAT + SNAT 후 노드 B로 포워딩 (native routing이므로 캡슐화 없이 라우팅)]
   → 노드 B (FE Pod) → 응답도 노드 A를 거쳐 되돌아감 (SNAT 모드)
```

> native routing이라 캡슐화 오버헤드는 없지만, SNAT 모드에서는 **노드 하나를 더 거치는 홉과 NAT 처리**가 그대로 남아 있습니다. 이 환경에서는 이 우회 경로가 가장 큰 구조적 차이입니다.

- eTP=Cluster이면 BGP가 **모든 노드에서** VIP를 광고합니다. 라우터는 백엔드가 없는 노드를 고를 수도 있습니다.
- Cilium LB의 기본값은 `loadBalancer.mode=snat`입니다. 이 모드에서는 **요청과 응답 모두** 진입 노드를 거칩니다. 대용량 다운로드는 응답 쪽 트래픽이 대부분이라 영향이 큽니다. 응답이 진입 노드 NIC를 두 번 지나가고, 노드 간 링크도 한 번 더 사용합니다.

**클러스터 내부 Pod에서 오는 트래픽**

- Cilium socket-LB가 `connect()` 시점에 Service 주소를 백엔드 Pod IP로 바꿉니다. 패킷 단위 NAT도, 진입 노드를 경유하는 홉도 없습니다. 같은 VIP로 접속하더라도 경로가 완전히 다릅니다.

**확인할 것**

```bash
kubectl -n kube-system exec ds/cilium -- cilium-dbg status --verbose | \
  grep -iE "KubeProxyReplacement|Routing|Mode|MTU|Masquerading|DSR"
```

- `Routing`: 이 환경은 `Native`
- LB 모드가 `SNAT`인지 `DSR`인지 `Hybrid`인지
- `Host Routing`이 `BPF`인지 `Legacy`인지. `Legacy`면 외부 트래픽 포워딩이 커널 네트워크 스택(netfilter 포함)을 거치므로 느려집니다. 커널 요구사항을 만족하면 `bpf.hostLegacyRouting=false`로 BPF host routing을 쓰는 것이 좋습니다.
- `Masquerading`이 `BPF`인지 `iptables`인지

---

## 3. MTU 문제 (native routing에서는 우선순위 낮음)

터널(VXLAN/Geneve) 모드였다면 캡슐화 오버헤드 때문에 외부에서 들어온 1500바이트 패킷이 노드 간 포워딩에서 MTU를 넘는 문제가 대표적인 원인입니다. **이 환경은 native routing이라 캡슐화가 없으므로**, Pod MTU와 노드 MTU가 같다면 클러스터 안에서는 이 문제가 생기지 않습니다.

다만 다음 경우에는 여전히 확인이 필요합니다.

- **PC와 클러스터 사이 경로의 MTU가 1500보다 작은 경우**: VPN, IPsec, PPPoE, GRE 구간 등. PMTUD(ICMP Frag Needed)가 중간 방화벽에서 막히면 큰 패킷이 계속 버려지고 재전송이 반복됩니다.
- **노드 MTU와 Pod/`cilium_host` MTU가 다르게 설정된 경우**: 예를 들어 노드는 9000인데 경로 중간 장비는 1500인 경우.
- **DSR을 Geneve dispatch로 켜는 경우**: 진입 노드에서 백엔드 노드로 가는 구간에만 캡슐화가 생겨서 이 문제가 다시 나타날 수 있습니다(8번 참고).
- **증상**: "작은 쿼리는 괜찮은데 결과가 크면 극단적으로 느려진다"면 MTU를 의심해 봅니다.

**확인할 것**

```bash
# 외부 PC에서 DF 비트를 설정하고 크기를 줄여가며 테스트
ping -M do -s 1472 <VIP>     # Linux
ping -f -l 1472 <VIP>        # Windows

# 드롭 확인
hubble observe --ip <PC_IP> --verdict DROPPED
kubectl -n kube-system exec ds/cilium -- cilium-dbg monitor --type drop
```

**해결 방법**: 경로 MTU가 작다면 VPN이나 경계 장비에서 TCP MSS clamping을 설정합니다.

---

## 4. VIP 공유(sharing key) 때문에 FE 프록시를 쓸 수밖에 없는 구조

하나의 VIP를 포트로 나눠 쓰면 외부에 **BE 각각을 따로 노출하기 어렵습니다.** BE 수 × 클러스터 수만큼 포트가 필요하기 때문입니다. 결국 외부 클라이언트는 FE 프록시를 거쳐 데이터를 받게 됩니다.

- 내부에서는 여러 BE에서 병렬로 받지만, 외부에서는 **FE 한 대가 모든 데이터를 중계**합니다. 여기에 2번의 SNAT 우회 경로까지 더해집니다.
- FE가 반환하는 Location 주소를 확인해야 합니다. 기본값은 FE 자신의 주소인데, 보통 `fe-0.xxx.svc.cluster.local` 같은 내부 주소입니다. 외부 PC가 이 주소를 해석하지 못하면 접속 실패나 타임아웃 후 재시도가 생깁니다. 이럴 때는 `arrow_flight_proxy`를 외부 `VIP:포트`로 지정합니다.
- **FE replica가 여러 개라면 주의할 점이 있습니다.** `GetFlightInfo`를 처리한 FE와, Location(VIP)으로 새로 연결된 `DoGet`이 도착한 FE가 다를 수 있습니다. eTP=Cluster에서는 연결마다 백엔드를 새로 고르기 때문입니다. 이 경우 ticket을 찾지 못하거나 재시도가 생길 수 있습니다. FE 프록시용 Service에 `sessionAffinity: ClientIP`를 설정하거나, FE별로 전용 포트를 두는 방법을 검토합니다.

---

## 5. 높은 RTT 구간에서의 TCP 혼잡 제어

외부 구간은 RTT가 길기 때문에 하나의 gRPC 스트림 처리량이 혼잡 제어와 윈도우 크기에 크게 좌우됩니다. 처리량 상한은 대략 `윈도우 크기 / RTT`입니다.

- Cilium Bandwidth Manager의 **BBR** 옵션(`bandwidthManager.enabled=true`, `bandwidthManager.bbr=true`, 커널 5.18 이상)을 켜면, Pod에서 외부로 나가는 장거리 흐름의 처리량이 좋아지는 경우가 많습니다.
- FE/BE Pod에 `kubernetes.io/egress-bandwidth` 어노테이션이 붙어 있다면 대역폭이 제한되고 있을 수 있으니 확인합니다.

---

## 6. BGP와 ECMP 관련

- 하나의 gRPC 연결은 5-tuple 해시로 노드 하나에 고정되므로 보통은 문제가 없습니다. 하지만 **BGP 세션이 흔들리거나 노드가 추가/제거되면 ECMP 해시가 바뀌어** 다른 노드로 패킷이 갑니다. Cilium은 Maglev 해싱으로 같은 백엔드를 유지할 수 있지만, 기본값인 random이면 연결이 끊길 수 있습니다. 장시간 스트림이 가끔 끊긴다면 `loadBalancer.algorithm=maglev`를 고려합니다.
- 라우터에서 `show ip route <VIP>`로 next-hop이 몇 개인지, 대역폭이 다른 링크가 섞여 있지 않은지 확인합니다.

---

## 7. 그 밖의 일반적인 원인

- **`kubectl port-forward`**: API 서버와 kubelet을 거쳐 SPDY/WebSocket으로 터널링되므로 대용량 스트림 전송에서는 매우 느립니다.
- **Ingress (L7)**: gRPC/HTTP2를 종료하고 다시 연결하면서 버퍼링이 생기고, 여러 스트림이 하나의 upstream 연결로 다중화되면서 병렬성이 사라질 수 있습니다.
- **TLS**: 외부 구간에서만 TLS를 종료하거나 재암호화하면 암호화 비용과 핸드셰이크 RTT가 추가됩니다.
- **물리 대역폭**: 노드 사이는 25/100GbE인데 PC는 1GbE, Wi-Fi, VPN이라면 이것만으로도 수십 배 차이가 납니다.
- **방화벽 / DPI**: 사내망 경계 장비가 HTTP/2 스트림을 검사하거나 대역폭을 제한할 수 있습니다.
- **클라이언트 쪽 차이**: ADBC와 Flight SQL JDBC의 성능 차이(JDBC에서 `ResultSet`을 행 단위로 읽으면 열 지향의 장점이 사라짐), `to_pandas()` 변환, PC 메모리 부족이나 스왑, 백신 프로그램, 라이브러리 버전 차이.

---

## 8. 개선 방향

native routing 환경이므로 **DSR/Hybrid 모드를 바로 적용할 수 있는 조건**을 갖추고 있습니다. 우선순위 순으로 정리했습니다.

| 우선순위 | 방법 | 효과 | 고려할 점 |
|---|---|---|---|
| 1 | **Hybrid 모드** (`loadBalancer.mode=hybrid`) 또는 **DSR 모드** (`loadBalancer.mode=dsr`) | 응답이 백엔드 노드에서 PC로 바로 나가서 우회 경로와 응답 쪽 SNAT가 사라짐. 대용량 다운로드에 가장 효과가 큼 | 아래 "DSR 적용 시 확인할 것" 참고. Hybrid는 TCP에만 DSR을 쓰고 UDP는 SNAT를 쓰므로 더 무난함 |
| 2 | **BPF host routing** (`bpf.hostLegacyRouting=false`) | 포워딩이 커널 네트워크 스택을 우회해서 노드 처리 비용 감소 | 커널 버전 요구사항 확인 |
| 3 | **XDP 가속** (`loadBalancer.acceleration=native`) | 외부에서 들어오는 LB 트래픽을 NIC 드라이버 단계(XDP)에서 처리 | NIC 드라이버가 native XDP를 지원해야 함. DSR/Hybrid와 같이 쓰는 것이 일반적 |
| 4 | **BBR** (`bandwidthManager.enabled=true`, `bandwidthManager.bbr=true`) | RTT가 긴 외부 구간의 처리량 개선 | 커널 5.18 이상 |
| 5 | **eTP=Local** | 백엔드가 있는 노드에서만 VIP를 광고하므로 홉과 SNAT가 사라짐 | ⚠️ sharing key로 IP를 공유하면 서비스별 백엔드 노드가 다릅니다. /32가 노드들의 **합집합**으로 광고되면 A 서비스 트래픽이 A의 Pod가 없는 노드로 가서 **드롭될 수 있습니다.** 공유 IP 구조에서는 DSR/Hybrid가 더 현실적입니다 |

### DSR 적용 시 확인할 것

- **Dispatch 방식** (`loadBalancer.dsrDispatch`)
  - `opt`(기본값): 서비스 정보를 IPv4 옵션 / IPv6 확장 헤더에 실어 백엔드 노드로 보냅니다. 캡슐화가 없어서 MTU 문제는 없지만, **IP 옵션이 붙은 패킷을 버리거나 느린 경로(slow path)로 처리하는 스위치/라우터/방화벽**이 노드 사이에 있으면 문제가 됩니다. 노드 간 구간이 같은 L2/L3 패브릭이라면 보통 괜찮습니다.
  - `geneve`: 진입 노드에서 백엔드 노드까지만 Geneve로 캡슐화합니다. IP 옵션 문제는 피할 수 있지만 그 구간에 캡슐화 오버헤드가 생기므로 **MTU/MSS를 맞춰야 합니다**(3번 참고). 지원 여부는 사용 중인 Cilium 버전 문서를 확인합니다.
- **소스가 VIP인 응답 패킷 허용**: DSR에서는 백엔드 노드가 `src=VIP`인 응답을 PC로 직접 보냅니다. ToR/라우터의 **uRPF(strict)**, 방화벽의 상태 기반 검사(SYN은 노드 A로, 응답은 노드 B에서 나가는 비대칭 경로), anti-spoofing ACL에서 이 패킷이 막히지 않는지 확인합니다. eTP=Cluster에서는 모든 노드가 VIP를 광고하므로 uRPF는 보통 통과하지만, 경계 방화벽이 비대칭 경로를 허용하는지가 더 흔한 걸림돌입니다.
- **클라이언트 IP 보존**: DSR/Hybrid에서는 FE Pod에 실제 PC IP가 보입니다. NetworkPolicy나 StarRocks 쪽 IP 화이트리스트가 있다면 규칙을 다시 확인합니다.
- **적용 방법**: Cilium agent를 재시작해야 하고 기존 연결이 끊길 수 있으므로 점검 시간에 적용합니다.

```bash
helm upgrade cilium cilium/cilium -n kube-system --reuse-values \
  --set loadBalancer.mode=hybrid \
  --set loadBalancer.dsrDispatch=opt
kubectl -n kube-system rollout restart ds/cilium
kubectl -n kube-system exec ds/cilium -- cilium-dbg status --verbose | grep -iA3 "KubeProxyReplacement"
```

---

## 9. 원인 좁히기 순서

1. `cilium-dbg status`로 LB 모드(SNAT/DSR/Hybrid), Host Routing(BPF/Legacy), Masquerading 방식을 확인합니다. native routing에서 SNAT + Legacy routing이라면 이것부터 개선합니다.
2. 라우터에서 VIP의 ECMP next-hop을 확인하고, 외부 PC 트래픽이 FE Pod가 없는 노드로 들어오는지 `hubble observe --ip <PC_IP>`로 경로를 확인합니다. 같은 명령에 `--verdict DROPPED`를 붙여 드롭도 확인합니다.
   - PC와 클러스터 사이에 VPN 같은 구간이 있다면 DF ping으로 경로 MTU도 확인합니다.
3. **두 단계로 나눠 시간을 측정합니다.** `GetFlightInfo`(계획)가 느리면 RTT, DNS, 타임아웃 문제이고, `DoGet`(전송)이 느리면 대역폭, 프록시, 흐름 제어 문제입니다.
4. 외부 PC에서 같은 VIP로 `iperf3`를 돌려 봅니다(같은 sharing key로 테스트용 Service 추가). 결과가 Flight 처리량과 비슷하면 네트워크 문제이고, iperf3가 훨씬 빠르면 FE 프록시나 StarRocks 쪽 문제입니다.
5. 클러스터 내부에서도 **외부 경로와 같은 조건**(FE 프록시 켜기)으로 측정해서 FE 프록시 자체의 오버헤드를 분리합니다. FE Pod의 CPU, 네트워크, GC 지표를 같이 봅니다.
6. 전송 중 `ss -ti`로 rtt, cwnd, retrans를 보거나 `tcpdump`로 재전송과 윈도우 크기를 확인합니다.
