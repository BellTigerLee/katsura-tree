# katsura-agent

Linux 노드마다 하나의 Pod에서 `lldpd`와 Go 수집기를 실행한다. 두 컨테이너는 [values.yaml](values.yaml)의 `image.repository`와 `image.tag`로 지정한 이미지를 공유한다. 이미지를 비공개로 운영한다면 설치 네임스페이스의 레지스트리 Secret을 `imagePullSecrets`에 지정한다.

## 설치

저장소 루트에서 다음과 같이 설치한다. 배치 전에 대상 노드에 기존 `lldpd`나 동일한 DaemonSet이 없는지 확인한다.

```sh
helm upgrade --install katsura-agent ./charts/katsura-agent \
  --namespace katsura-system --create-namespace
```

## 노드와 인터페이스 선택

기본 이미지는 GHCR의 `0.2.0`을 digest로 고정한다. `image.tag`를 비워 두면 차트 `appVersion`(`0.2.0`)만 쓴다. 아래 예시는 설치 없이 렌더링만 한다.

```sh
helm template katsura-agent ./charts/katsura-agent \
  --namespace katsura-system \
  --set-string collector.mode=grpc \
  --set service.enabled=true,service.port=9579
```

### Headless Service로 노드별 스크랩

차트 0.2.1은 기본적으로 Service를 만들지 않고 `127.0.0.1:9579`에서만 수신한다. `grpc` 모드에서 `service.enabled=true`를 지정하면 릴리스 이름의 Headless Service(`clusterIP: None`)를 만든다. 위 예시에서는 `<릴리스 이름>.<네임스페이스>.svc`를 조회하면 준비된 에이전트의 주소가 반환된다. 수집 요청자는 주기적으로 DNS 목록을 새로 조회하고 **각 주소**의 TCP `service.port`에 `ScrapeTopology` 또는 `ScrapeHardware`를 개별 호출해야 한다. 서비스 이름으로 gRPC 채널 하나만 열면 모든 노드를 스크랩하는 것이 아니다. TCP readiness probe는 리스너만 점검하며 수집을 유발하지 않는다.

리스너는 `status.podIP`에 바인딩한다. `hostNetwork: true`이면 이 주소는 노드 IP다. gRPC에는 인증·TLS가 없고 headless Service는 접근제어가 아니므로 **배포 전 호스트 방화벽 등으로 lumber에서 오는 연결만 허용**한다. 외부 접근이 필요 없으면 `service.enabled=false`로 로컬 전용 기본값을 복원한다. 이전 values에 `collector.grpcListen`을 명시했다면 headless 사용 시 제거하거나 빈 문자열로 설정한다. `collector.mode=poll-lldp`에서는 Service를 만들지 않는다.

배포 후 확인: `kubectl -n katsura-system get endpointslice -l kubernetes.io/service-name=katsura-agent -o wide`.

기본 `nodeSelector: []`는 라벨 제한을 두지 않는다. Linux/amd64 이미지를 혼합 클러스터에 배포한다면 아래처럼 `my-values.yaml`에 대상을 지정하고 설치 명령에 `-f my-values.yaml`을 추가한다.

```yaml
nodeSelector:
  kubernetes.io/os: linux
  kubernetes.io/arch: amd64
```

`hostNetwork: true`는 호스트 NIC를 관측하기 위한 기본값이다. `interfaceName`을 비우면 LLDP는 `en*`, gRPC의 sysfs·IP 원본은 모든 인터페이스가 대상이다. 단일 NIC는 `--set-string interfaceName=eth0`로 지정한다. 전체 설정은 [values.yaml](values.yaml)을 참고한다.
