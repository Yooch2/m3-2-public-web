# m3-2 내가 만든 웹사이트를 인터넷에 올려 누구나 쓰게 하기

AWS 서울 리전(`ap-northeast-2`)에 VPC를 직접 만들고, 퍼블릭 서브넷의 EC2 인스턴스에
웹 서비스를 올려 외부에서 접속할 수 있게 구성한 기록이다.
올린 사이트는 m1-1 미션에서 만든 포트폴리오다.

> 이 기록과 스크린샷은 **2026-12-15 배포 시점**의 것이다. 그 뒤 m1-1 포트폴리오의
> 디자인을 개편해서, 지금 [m1-1 저장소](https://github.com/Yooch2/m1-1-portfolio)를 열면
> 화면이 다르게 보인다. 아래 `Content-Length: 4700` 같은 수치도 그때 올린 파일 기준이다.
> 이 미션의 확인 대상은 사이트 디자인이 아니라 VPC·EC2·Nginx 구성이라 기록을 그대로 둔다.

![아키텍처](docs/architecture.png)

## 외부 접속 검증

미션이 제시한 두 방식 중 **(A) 브라우저로 `http://<퍼블릭IP>` 접속**을 선택했다.
구성 과정에서 `/health`도 만들어서 결과적으로 (B)도 함께 확인된다.

| 항목 | 값 |
|---|---|
| **선택한 방식** | **(A) 브라우저 접속** |
| 퍼블릭 IP | `54.180.246.159` |
| 접속 URL | `http://54.180.246.159` |
| 도메인 (보너스 1) | `https://yooch-m3-2.duckdns.org` |
| 헬스체크 (방식 B) | `http://54.180.246.159/health` → `200`, 본문 `OK` |

```
$ curl -sI http://54.180.246.159 | head -5
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Tue, 15 Dec 2026 12:53:01 GMT
Content-Type: text/html
Content-Length: 4700

$ curl -s -w "\nHTTP %{http_code}\n" http://54.180.246.159/health
OK
HTTP 200
```

### 접속 결과 스크린샷

**(A) 퍼블릭 IP로 브라우저 접속**

![퍼블릭 IP 접속](docs/images/external-http.png)

**(B) `/health` 호출**

![health 호출](docs/images/external-health.png)

**(보너스 1) 도메인 + HTTPS**

![HTTPS 접속](docs/images/https-browser.png)

> 실습 종료 후 리소스를 모두 삭제했기 때문에 위 주소는 지금은 열리지 않는다.
> 삭제 근거는 [docs/cleanup-checklist.md](docs/cleanup-checklist.md)에 있다.

## 구성

| 구분 | 값 |
|---|---|
| VPC | `vpc-073da2c81325130e7` · `10.0.0.0/16` |
| 퍼블릭 서브넷 | `subnet-0fe1ed7254c1c6902` · `10.0.1.0/24` · `ap-northeast-2a` |
| 인터넷 게이트웨이 | `igw-0056c21afeb45fb9e` (VPC에 attach) |
| 라우팅 테이블 | `rtb-0f75736e47022a4fd` · `0.0.0.0/0 → igw` |
| 보안 그룹 | `sg-05b28a66f73927067` |
| EC2 | `i-0d0ada21ca43533ce` · `t3.micro` · Ubuntu 26.04 LTS · EBS gp3 8GiB |
| IAM | `codyssey-m3-2` (EC2/VPC/SG 액션, 서울 리전 한정) |

### 보안 그룹 인바운드

| 포트 | 출처 | 이유 |
|---|---|---|
| 80/tcp | `0.0.0.0/0` | 웹 서비스는 방문자를 미리 알 수 없다 |
| 443/tcp | `0.0.0.0/0` | 같은 이유 (HTTPS) |
| 22/tcp | `112.166.158.21/32` | SSH는 나만 쓴다. 출처를 내 IP 하나로 제한 |

`0.0.0.0/0`에 전체 포트(0-65535)를 여는 규칙은 만들지 않았다.

## 보너스 1 — 도메인 연결과 HTTPS

- 도메인: `yooch-m3-2.duckdns.org` (Duck DNS 무료 서브도메인 → 퍼블릭 IP)
- 인증서: Let's Encrypt, `certbot --nginx`로 발급, 유효기간 90일
- `http://도메인` 요청은 `301`로 HTTPS에 보내고, 퍼블릭 IP 직접 접속은 평문 80에서 그대로 응답한다
- `certbot renew --dry-run`으로 자동 갱신이 되는 것까지 확인했다

## 보너스 2 — Docker 컨테이너로 배포

호스트 Nginx는 받아서 넘기기만 하고, 실제 사이트는 컨테이너가 서비스한다.

```
[ 바깥 ] → 호스트 Nginx :80/:443 → 컨테이너 127.0.0.1:8080 → 80 → 사이트
```

| 항목 | 값 |
|---|---|
| **이미지명** | `m3-2-portfolio:1.0` (직접 빌드, 베이스 `nginx:1.27-alpine`) |
| **실행 방식** | `sudo docker run -d --name portfolio --restart unless-stopped -p 127.0.0.1:8080:80 m3-2-portfolio:1.0` |
| **포트 매핑** | 호스트 `127.0.0.1:8080` → 컨테이너 `80` |
| 빌드 파일 | [infra/container/Dockerfile](infra/container/Dockerfile), [default.conf](infra/container/default.conf) |

`-p 8080:80`이 아니라 `-p 127.0.0.1:8080:80`으로 묶은 이유는, 앞에 IP를 적지 않으면
Docker가 모든 인터페이스에 포트를 열어 바깥에서 컨테이너로 바로 들어올 수 있기 때문이다.
루프백에 묶으면 들어오는 길이 호스트 Nginx 하나로 고정된다.

### 검증 스크린샷

**`docker ps` — 컨테이너 Up 상태**

![docker ps](docs/images/docker-ps.png)

**외부에서 `/health` 호출**

![health 호출](docs/images/external-health.png)

```
$ sudo docker ps
CONTAINER ID   IMAGE                COMMAND                  STATUS                   PORTS                    NAMES
b2c23182c870   m3-2-portfolio:1.0   "/docker-entrypoint.…"   Up 8 seconds (healthy)   127.0.0.1:8080->80/tcp   portfolio

$ curl -s http://54.180.246.159/health
OK
```

## 미션 요구사항 ↔ 문서 위치

### 4절 기능 요구사항

| 요구사항 | 지킨 방법 | 위치 |
|---|---|---|
| 1 — VPC 1개 생성 | `10.0.0.0/16`, 기본 VPC를 쓰지 않고 새로 만듦 | [setup-log 2-1](docs/setup-log.md#2-1-vpc-생성) |
| 1 — Public Subnet 1개 | `10.0.1.0/24`, `ap-northeast-2a`, 퍼블릭 IP 자동 할당 켬 | [setup-log 2-2](docs/setup-log.md#2-2-퍼블릭-서브넷-생성) |
| 1 — IGW를 VPC에 연결 | 생성 직후 `Attachments: []` → attach 후 `available` | [setup-log 2-3](docs/setup-log.md#2-3-인터넷-게이트웨이-생성과-연결) |
| 1 — Route Table에 `0.0.0.0/0 → IGW` | 메인이 아닌 별도 테이블을 만들어 서브넷에 연결 | [setup-log 2-4](docs/setup-log.md#2-4-라우팅-테이블) |
| 1 — 아웃바운드 통신 가능 | `curl -sI https://example.com` → `HTTP/2 200` | [setup-log 4-4](docs/setup-log.md#4-4-아웃바운드-통신-확인) |
| 2 — Public Subnet에 EC2 1대 | `t3.micro`, Ubuntu 26.04 LTS, EBS gp3 8GiB | [setup-log 4-2](docs/setup-log.md#4-2-인스턴스-시작) |
| 2 — SSH 접속 가능 | `hostname`이 프라이빗 IP와 일치, 메타데이터로 교차 확인 | [setup-log 4-3](docs/setup-log.md#4-3-ssh-접속) |
| 2 — 웹 서버 설치와 실행 상태 | Nginx 1.28.3, `is-active`/`is-enabled`, 80번 리스닝 | [setup-log 5-1](docs/setup-log.md#5-1-nginx-설치) |
| 2 — `curl http://localhost` 200 | `Content-Length: 4700`이 올린 파일 크기와 일치 | [setup-log 5-3](docs/setup-log.md#5-3-인스턴스-내부-응답-미션-요구사항-2) |
| 3 — HTTP(80) `0.0.0.0/0` 허용 | 방문자를 미리 알 수 없는 것이 웹 서비스라서 | [setup-log 3-3](docs/setup-log.md#3-3-http80-누구나) |
| 3 — SSH(22) 개인 IP만 | `112.166.158.21/32`, `checkip`으로 내 IP와 대조 | [setup-log 3-2](docs/setup-log.md#3-2-ssh22-내-ip에서만) |
| 3 — 전체 포트(0-65535) 개방 규칙 없음 | 조회로 확인, 결과가 빈 목록 | [setup-log 3-4](docs/setup-log.md#3-4-최종-인바운드와-금지-규칙-확인) |
| 4 — IAM 사용자 1개 사용 | `codyssey-m3-2`, 루트로는 콘솔·CLI 모두 접근 안 함 | [setup-log 1-1](docs/setup-log.md#1-1-사용자-생성) |
| 4 — EC2/VPC/SG 범위로 제한 | 관리형 대신 커스텀 정책. 액션 50개, 리전 조건 | [setup-log 1-2](docs/setup-log.md#1-2-관리형-정책-대신-커스텀-정책을-만든-이유) |
| 4 — 무관한 서비스 권한 미부여 | S3·RDS·타 리전·권한 확대 4건이 실제로 차단됨 | [setup-log 1-3](docs/setup-log.md#1-3-권한이-실제로-제한되는지-확인) |
| 4 — AdministratorAccess 미부여 | 자기 자신에게 붙이려는 시도도 `AccessDenied` | [setup-log 1-3](docs/setup-log.md#1-3-권한이-실제로-제한되는지-확인) |
| 5 — 외부 접속 검증, 방식 명시 | **(A)** 선택. (B) `/health`도 같이 확인됨 | [setup-log 6](docs/setup-log.md#6-외부-접속-검증-미션-요구사항-5-방식-a) |
| 6 — 리소스 정리와 근거 | EC2·EBS·EIP·IGW·VPC + IAM·로컬 키까지 | [checklist 4](docs/cleanup-checklist.md#4-정리-후-확인) |

### 2절 산출물 기준

| 기준 | 지킨 방법 |
|---|---|
| 다이어그램에 VPC·Subnet·IGW·EC2·SG와 트래픽 흐름 | 5개 요소 전부 + 하단에 ①~⑦ 경로 설명 ([architecture.png](docs/architecture.png)) |
| 접속 방식(A/B)과 접속 정보를 README에 기재 | 위 "외부 접속 검증" 표 |
| 접속 결과 스크린샷 1장 이상 | 4장 (IP 접속 · `/health` · HTTPS · `docker ps`) |
| 트러블슈팅 최소 1건, 증상→가설→검증→조치→결과→재발방지 | 3건 + 차단 재현 실험 ([troubleshooting](docs/troubleshooting.md)) |
| 정리 체크리스트와 과금 위험 항목 없음 | 17개 항목 전부 확인 ([checklist](docs/cleanup-checklist.md#3-체크리스트)) |

### 5절 보너스

| 기준 | 지킨 방법 | 위치 |
|---|---|---|
| 보너스1 — 서브도메인 연결 + HTTPS | Duck DNS + Let's Encrypt, 자동 갱신 dry-run 성공 | [setup-log 8](docs/setup-log.md#8-보너스-1-도메인-연결과-https-적용) |
| 보너스2 — 컨테이너로 웹 서비스 실행 | 직접 빌드한 `m3-2-portfolio:1.0` | [setup-log 7-3](docs/setup-log.md#7-3-이미지) |
| 보너스2 — 내부 `curl http://localhost` 200 | 호스트와 컨테이너 양쪽에서 확인 | [setup-log 7-6](docs/setup-log.md#7-6-검증) |
| 보너스2 — 외부 접속 또는 `/health` 200 | 둘 다 확인 | [setup-log 7-6](docs/setup-log.md#7-6-검증) |
| 보너스2 — 이미지명·실행 방식·포트 매핑 기재 | 위 "보너스 2" 표 | [setup-log 7-4](docs/setup-log.md#7-4-컨테이너-실행과-포트-매핑) |
| 보너스2 — 검증 스크린샷 2장 이상 | `docker ps` + 외부 `/health` | 위 스크린샷 |

## 문서

| 파일 | 내용 |
|---|---|
| [docs/setup-log.md](docs/setup-log.md) | IAM, 네트워크, 보안 그룹, 인스턴스, 웹 서비스, 컨테이너, HTTPS 구성 기록 |
| [docs/architecture.png](docs/architecture.png) | 아키텍처 다이어그램 ([HTML 원본](docs/architecture.html)) |
| [docs/troubleshooting.md](docs/troubleshooting.md) | 막혔던 지점 3건 + 네트워크 차단 재현 실험 |
| [docs/cleanup-checklist.md](docs/cleanup-checklist.md) | 리소스 정리 체크리스트와 삭제 후 조회 결과 |
| [infra/](infra/) | IAM 정책, Nginx 설정, Dockerfile |

## 저장소에 넣지 않은 것

- 프라이빗 키 파일(`*.pem`) — `.gitignore`로 차단
- AWS 액세스 키 — 로컬 `~/.aws/credentials`의 프로필에만 두었다
