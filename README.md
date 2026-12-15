# m3-2 내가 만든 웹사이트를 인터넷에 올려 누구나 쓰게 하기

AWS 서울 리전(`ap-northeast-2`)에 VPC를 직접 만들고, 퍼블릭 서브넷의 EC2 인스턴스에
웹 서비스를 올려 외부에서 접속할 수 있게 구성한 기록이다.

## 문서

| 파일 | 내용 |
|---|---|
| [docs/setup-log.md](docs/setup-log.md) | IAM, 네트워크, 보안 그룹, 인스턴스, 웹 서비스 구성 기록 |
| [docs/architecture.png](docs/architecture.png) | 아키텍처 다이어그램 |
| [docs/troubleshooting.md](docs/troubleshooting.md) | 막혔던 구간의 증상 → 가설 → 검증 → 조치 → 결과 → 재발방지 |
| [docs/cleanup-checklist.md](docs/cleanup-checklist.md) | 리소스 정리 체크리스트와 정리 후 조회 결과 |
| [infra/](infra/) | IAM 정책 문서 등 저장소에 남긴 설정 파일 |

## 실습 환경

- 클라우드: AWS, 서울 리전 `ap-northeast-2`
- 네트워크: VPC `10.0.0.0/16`, 퍼블릭 서브넷 `10.0.1.0/24`
- 인스턴스: EC2 `t3.micro` 1대, Ubuntu LTS
- 웹 서버: Nginx

## 저장소에 넣지 않은 것

- 프라이빗 키 파일(`*.pem`) — `.gitignore`로 차단
- AWS 액세스 키 — 로컬 `~/.aws/credentials`의 프로필에만 두었다
