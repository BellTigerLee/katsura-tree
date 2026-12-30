# Katsura Helm Charts

Katsura 구성 요소의 배포용 Helm 차트를 모아 둔다. 배포된 차트와 버전은 [공개 인덱스](docs/index.yaml)에서 확인한다. 애플리케이션 코드와 Docker 이미지는 이 저장소에서 빌드하지 않는다.

| 차트 | 용도 |
| --- | --- |
| [katsura-agent](charts/katsura-agent/) | Linux 노드의 LLDP 이웃을 수집하는 DaemonSet |
| [katsura-stick](docs/katsura-stick-0.1.1.tgz) | Kubernetes 관측 서버, 선택적 Collector와 관측기. 서버·관측기 이미지 `0.1.0-dev.8`의 digest 고정 |

## Katsura 로컬 저장소

아래는 개발 환경의 경로 예시이며, 게시된 차트 목록이나 설치 시 필요한 경로가 아니다.

| 구성 요소 | 역할 | 이 저장소 루트 기준 상대경로 |
| --- | --- | --- |
| Agent | 물리 하드웨어·네트워크 수집 | `../katsura-agent` |
| Lumber | 물리 자산·토폴로지 관리 | `../katsura-lumber` |
| Stick | Kubernetes 객체·관계 관리 | `../katsura-stick` |
| Leaf | 통합 가시성·관리 플랫폼 | `../katsura-leaf` |
| Tree | 공개 Helm 차트 배포 | `../katsura-tree` |

## Helm 저장소 등록 및 설치

GitHub Pages에 차트가 게시된 후 사용할 수 있다. Git 저장소를 복제할 필요는 없다.

```sh
helm repo add katsura https://belltigerlee.github.io/katsura-tree
helm repo update katsura
helm search repo katsura/katsura-agent --versions
```

### Stick 0.1.1

Lumber와 마찬가지로 Helm 저장소에서 패키지를 받는다. 기본값은 모든 구성 요소가 꺼져 있다. 아래 명령은 단독 설치 예시를 **렌더링만** 한다.

```sh
helm pull katsura/katsura-stick --version 0.1.1 --untar
helm template stick ./katsura-stick -n telemetry -f ./katsura-stick/examples/standalone.yaml
```

설치 전 패키지의 `README.md`를 확인하고 예시의 클러스터 UID와 송신자 DNS를 실제 값으로 바꿔 별도의 사이트 파일로 관리한다. cert-manager와 mTLS가 필수다. 0.1.0의 수동 TLS 설정은 그대로 재사용할 수 없다. 기존 Collector가 이미 송신 중이면 중복 수집하지 않도록 `sender.enabled=false`를 유지한다.

### Agent 0.2 계열

다음은 **기존 0.2 계열 전용** 설치 예시다. 0.2.1은 로컬 수신이 기본이며, [Headless Service](charts/katsura-agent/README.md#headless-service로-노드별-스크랩)는 보호된 네트워크에서만 선택한다. 0.4.1 등 상위 버전의 릴리스에 이 명령을 사용하면 다운그레이드된다.

```sh
helm upgrade --install katsura-agent katsura/katsura-agent \
  --version 0.2.1 --namespace katsura-system --create-namespace
```

클러스터에 설치하지 않고 차트만 내려받으려면 게시 후 `helm pull katsura/katsura-agent --version 0.2.1`을 실행한다.

## 차트 검증

저장소 루트에서 실행한다. 클러스터를 변경하지 않는다.

```sh
helm lint charts/katsura-agent --strict
helm template katsura-agent charts/katsura-agent --namespace katsura-system
```

## Helm 저장소 배포

### 관리자 게시 절차

**이미지는 GHCR, Helm 차트는 GitHub Pages (`main` 브랜치의 `/docs`)에 게시한다.** 클러스터 설치와는 별개다. 차트를 먼저 올리면 노드가 아직 없는 이미지를 pull할 수 있으므로 이미지부터 확인한다.

**1. 실행 이미지 게시** (Bash). 로컬 이미지가 없을 때만 agent 저장소에서 `./hack/build-image.sh --tag 0.2.0`을 실행한다. 로그인 시 Password 프롬프트에는 `write:packages` 권한의 GitHub PAT(classic)를 입력한다. 토큰을 명령줄이나 Git 파일에 쓰지 않는다.

```bash
V=0.2.0
IMAGE=ghcr.io/belltigerlee/katsura-agent:$V
docker login ghcr.io -u BellTigerLee
docker tag belltigerlee/katsura-agent:$V "$IMAGE"
docker push "$IMAGE"
docker buildx imagetools inspect "$IMAGE"
```

이미지 공개 여부와 클러스터의 pull 권한도 확인한다. 비공개로 유지하면 설치 네임스페이스에 `read:packages` 권한의 `imagePullSecrets`가 필요하다. 배포 이미지가 나온 소스 커밋을 별도로 기록하고, 이미 배포한 버전에 다른 내용을 덮어쓰지 않는다.

**2. 차트 게시** (`katsura-tree` 저장소 루트). 새 버전은 `Chart.yaml`의 `version`(차트)과 `appVersion`(기본 이미지 태그)을 확인하고 `helm lint charts/katsura-agent --strict`, `helm package charts/katsura-agent -d docs`, `helm repo index docs --url https://belltigerlee.github.io/katsura-tree` 순서로 준비한다. 기존 버전 `.tgz`는 유지한다. **이번 차트 0.2.1은 이미지 0.2.0을 그대로 사용하며 패키지와 인덱스가 준비되어 있다.** 이미지를 다시 게시하지 않고 아래부터 실행한다.

```bash
# katsura-tree 저장소 루트에서 실행
V=0.2.1
helm show chart "docs/katsura-agent-$V.tgz"
git add -- README.md charts/katsura-agent docs/index.yaml "docs/katsura-agent-$V.tgz"
git diff --cached --stat
# 검토한 변경만 있는지 확인한 뒤:
git commit -m "Publish katsura-agent chart $V"
git push origin main
```

**3. Pages 배포 완료 후 패키지 다운로드 확인** (클러스터 변경 없음):

```bash
helm repo add katsura https://belltigerlee.github.io/katsura-tree --force-update
helm repo update katsura
helm pull katsura/katsura-agent --version 0.2.1 --destination "$(mktemp -d)"
```

`charts/`는 소스 디렉터리다. `helm repo add`를 지원하려면 별도 배포 위치(예: GitHub Pages)에서 `index.yaml`과 각 버전의 차트 패키지(`.tgz`)를 HTTPS로 제공해야 한다. Git 저장소 URL 자체는 Helm 저장소 주소가 아니다. 이미 배포된 버전은 그대로 두고, 차트 변경을 배포할 때는 해당 `Chart.yaml`의 `version`을 올린다.
