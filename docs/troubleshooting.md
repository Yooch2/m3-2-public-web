# 트러블슈팅 보고서

m3-2 실습 중 막혔던 지점과, 원인을 어떻게 좁혀 갔는지 적었다.
형식은 증상 → 가설 → 검증 → 조치 → 결과 → 재발방지 순이다.

---

## 1. 사이트를 올렸더니 서버에 정체불명의 `._` 파일이 같이 생겼다

### 증상

m1-1 포트폴리오를 `tar`로 묶어 인스턴스로 보낸 뒤 파일 목록을 보니, 내가 만든 적 없는
파일이 섞여 있었다.

```
$ find ~/site -type f | sort
/home/ubuntu/site/images/._screenshot-dark.png
/home/ubuntu/site/images/._screenshot-desktop.png
/home/ubuntu/site/images/._screenshot-projects.png
/home/ubuntu/site/images/profile.jpg
/home/ubuntu/site/images/screenshot-dark.png
...
```

전송할 때 경고도 같이 나왔다.

```
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.quarantine'
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
```

### 가설

1. 전송이 중간에 깨져서 생긴 조각 파일이다
2. macOS가 파일에 붙여 둔 추가 정보가 따로 떨어져 나온 것이다

### 검증

이름 규칙이 단서였다. `._screenshot-dark.png`처럼 **원본과 같은 이름 앞에 `._`가 붙은**
형태이고, 원본 파일도 그대로 다 있었다. 전송이 깨진 거라면 원본이 빠지거나 크기가 달라야
하는데 그렇지 않았다. 경고 메시지에 나온 `com.apple.quarantine`은 macOS가 인터넷에서
받은 파일에 붙이는 표시다.

```
$ ls -l /var/www/html/images
-rw-r--r-- 1 root root  8077 Dec 15 12:52 profile.jpg
-rw-r--r-- 1 root root 38504 Dec 15 12:52 screenshot-dark.png
```

원본 크기가 내 노트북의 원본과 같았으므로 가설 2가 맞다. macOS는 파일에 붙은 확장 속성을
그 파일 안에 넣어 두는데, 다른 파일 시스템으로 옮길 때는 담을 데가 없어서 `._이름`이라는
별도 파일로 떼어 낸다(AppleDouble 형식).

### 조치

사이트에 필요 없는 파일이라 지웠다.

```
$ sudo find /var/www/html ~/site -name "._*" -delete
$ sudo find /var/www/html -name "._*" | wc -l
0
```

### 결과

문서 루트에 내가 올린 파일만 남았다. 이 파일들은 웹 서버가 내보내지는 않지만, `images/`
목록에 섞여 있으면 나중에 뭐가 진짜 파일인지 헷갈린다.

### 재발 방지

다음에 같은 전송을 할 때는 묶는 단계에서 거르는 게 낫다.

```
$ tar --exclude='._*' --exclude='.DS_Store' -czf - index.html css js images | ssh ...
```

컨테이너 이미지를 만들 때는 빌드 컨텍스트를 만들면서 `find ... -name "._*" -delete`를
먼저 돌렸다. 이미지에 한 번 들어가면 레이어에 남아서 나중에 지워도 이미지 크기는 줄지 않는다.

---

## 2. 브라우저로 퍼블릭 IP에 접속했더니 페이지 대신 보안 경고가 떴다

### 증상

`curl`로는 200이 잘 왔는데, Chrome 주소창에 `http://54.180.246.159`를 넣으니 사이트가
아니라 경고 화면이 나왔다.

```
이 사이트는 보안 연결을 지원하지 않습니다
공격자는 사용자가 사이트에서 보내거나 받는 정보를 보고 변경할 수 있습니다.
[ 사이트로 이동 ]  [ 뒤로 이동 ]
```

### 가설

1. 서버가 80번 요청을 거부하거나 잘못된 응답을 준다
2. 서버는 정상이고 브라우저가 접속 전에 막고 있다

### 검증

같은 주소를 `curl`로 요청하면 200이 온다.

```
$ curl -sI http://54.180.246.159 | head -2
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
```

서버가 문제였다면 `curl`도 실패해야 한다. 그리고 경고 문구가 "접속할 수 없음"이 아니라
"보안 연결을 지원하지 않습니다"였다. 이건 연결 실패가 아니라 **암호화되지 않은 연결이라서**
브라우저가 멈춰 세운 것이다. 최근 Chrome은 주소를 입력하면 HTTPS부터 시도하고, 평문으로
떨어질 때 이 화면을 보여준다. 즉 가설 2.

### 조치

경고 화면의 `사이트로 이동`을 눌러 진행했고, 페이지가 정상 표시됐다.

근본 조치는 서버에 HTTPS를 붙이는 것이라서, 보너스 1에서 도메인을 연결하고 Let's Encrypt
인증서를 적용했다. 적용 후에는 같은 사이트에 `https://yooch-m3-2.duckdns.org`로 들어가면
경고가 나오지 않는다.

### 결과

| 접속 주소 | 브라우저 동작 |
|---|---|
| `http://54.180.246.159` | 경고 화면 → 눌러서 진행하면 표시 |
| `https://yooch-m3-2.duckdns.org` | 바로 표시, 경고 없음 |

### 재발 방지

서버 문제인지 클라이언트 문제인지는 **다른 클라이언트로 같은 요청을 해 보면** 갈린다.
브라우저에서 안 되고 `curl`에서 되면 서버가 아니라 브라우저 쪽을 봐야 한다.
그리고 IP 주소에는 인증서를 발급받기 어려우므로, 외부에 공개할 서비스라면 처음부터
도메인을 붙이고 HTTPS를 전제로 하는 편이 낫다.

---

## 3. HTTPS를 적용했더니 퍼블릭 IP로 들어오던 접속이 404가 됐다

### 증상

`certbot --nginx`로 인증서를 붙인 직후, 도메인은 잘 되는데 퍼블릭 IP로 들어오면
404가 나왔다. 미션 요구사항 5의 (A)가 깨진 상태다.

```
$ curl -s -o /dev/null -w "%{http_code}\n" http://54.180.246.159
404
$ curl -s -o /dev/null -w "%{http_code}\n" https://yooch-m3-2.duckdns.org
200
```

본문은 Nginx가 돌려준 404였다.

```
$ curl -s http://54.180.246.159 | head -4
<html>
<head><title>404 Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
```

### 가설

1. 컨테이너가 죽어서 프록시가 실패한다
2. 사이트 파일이 지워졌다
3. Nginx가 요청을 받긴 받았는데 어느 server 블록에서도 처리하지 않아 404를 준다

404 본문에 `nginx`가 찍혀 있다는 점이 중요했다. 네트워크가 막혔으면 타임아웃이고,
프록시 대상이 죽었으면 502가 난다. 404라는 건 **Nginx까지는 정상 도달했다**는 뜻이다.
그래서 1·2보다 3이 유력하다고 봤다.

### 검증

컨테이너와 파일부터 확인했다. 둘 다 멀쩡했다.

```
$ sudo docker ps
... Up 2 minutes (healthy)   127.0.0.1:8080->80/tcp   portfolio
$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080
200
```

그다음 certbot이 고쳐 놓은 설정을 열어 봤다.

```nginx
server {
    if ($host = yooch-m3-2.duckdns.org) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80 default_server;
    server_name yooch-m3-2.duckdns.org;
    return 404; # managed by Certbot
}
```

원인이 보였다. certbot은 원래 80번 블록을 "도메인으로 오면 HTTPS로 보내고, **그 외는
404**"로 바꿔 놓는다. 그런데 이 블록이 `default_server`라서, Host가 도메인이 아닌
요청(= IP로 직접 접속)이 전부 여기로 들어와 `return 404`를 맞는다.

즉 Nginx가 server 블록을 고르는 기준이 원인이었다. 요청의 `Host` 헤더가 어느
`server_name`과도 맞지 않으면 `default_server`로 간다.

### 조치

평문 80번을 두 블록으로 나눠서, 도메인으로 온 요청과 이름이 맞지 않는 요청을 다르게
처리하게 했다.

```nginx
# 도메인으로 온 평문 → HTTPS 로 올린다
server {
    listen 80;
    server_name yooch-m3-2.duckdns.org;
    return 301 https://$host$request_uri;
}

# 이름이 안 맞는 평문(= 퍼블릭 IP 직접 접속) → 사이트를 그대로 준다
server {
    listen 80 default_server;
    server_name _;
    include snippets/m3-2-proxy.conf;
}
```

적용 전에 문법 검사를 하고 `reload`로 반영했다.

```
$ sudo nginx -t
nginx: configuration file /etc/nginx/nginx.conf test is successful
$ sudo systemctl reload nginx
```

### 결과

```
http://54.180.246.159                         → HTTP 200
http://54.180.246.159/health                  → HTTP 200
http://yooch-m3-2.duckdns.org                 → HTTP 301
https://yooch-m3-2.duckdns.org                → HTTP 200
https://yooch-m3-2.duckdns.org/health         → HTTP 200
```

IP 접속(미션 요구)과 도메인 HTTPS(보너스)가 동시에 성립한다.

### 재발 방지

- 자동화 도구가 설정을 고친 뒤에는 **고치기 전에 되던 것이 아직 되는지** 다시 확인한다.
  이번에는 "HTTPS가 됐다"만 보고 넘어갈 뻔했다
- 상태 코드로 범위를 좁힌다. 타임아웃이면 네트워크(보안 그룹·라우팅), 502면 프록시 대상,
  404면 웹 서버의 설정이다. 세 경우에 들여다볼 곳이 서로 다르다
- 설정 파일은 저장소에 두고 거기서 고쳐 올린다. 이번에도 `infra/nginx/`의 파일을 고쳐
  인스턴스에 복사하는 방식이라, 서버에서 직접 편집했을 때보다 무엇이 바뀌었는지 추적하기 쉬웠다

---

## 4. 네트워크 설정이 빠지면 어떤 증상이 나는지 직접 확인

실습 중 겪은 문제는 아니고, 구성을 마친 뒤 **일부러 설정을 하나씩 빼 보고** 증상을
비교한 기록이다. 막혔을 때 어디를 봐야 하는지 미리 알아 두려고 했다.

### 실험 1 — 보안 그룹에서 HTTP(80) 규칙 제거

```
$ aws ec2 revoke-security-group-ingress --group-id sg-05b28a66f73927067 \
    --security-group-rule-ids sgr-0ae052a633bd1b392
true

$ curl -s -o /dev/null -m 5 -w "%{http_code} / %{time_total}s\n" http://54.180.246.159
000 / 5.003837s      ← 응답 없음, 제한 시간까지 기다림
```

같은 시각에 SSH는 그대로 됐고, 인스턴스 안에서 자기 자신에게 요청하면 200이 나왔다.

```
$ ssh -i ~/.ssh/m3-2-key.pem ubuntu@54.180.246.159 'curl -s -o /dev/null -w "%{http_code}\n" http://localhost'
200
```

규칙을 되돌리니 바로 복구됐다.

```
$ aws ec2 authorize-security-group-ingress --group-id sg-05b28a66f73927067 \
    --ip-permissions "IpProtocol=tcp,FromPort=80,ToPort=80,IpRanges=[{CidrIp=0.0.0.0/0}]"
sgr-064c0fe9b05a0be73

$ curl -s -o /dev/null -m 8 -w "%{http_code} / %{time_total}s\n" http://54.180.246.159
200 / 0.139190s
```

### 실험 2 — 라우팅 테이블에서 `0.0.0.0/0 → IGW` 경로 삭제

```
$ aws ec2 delete-route --route-table-id rtb-0f75736e47022a4fd --destination-cidr-block 0.0.0.0/0

$ aws ec2 describe-route-tables --route-table-ids rtb-0f75736e47022a4fd \
    --query 'RouteTables[].Routes[].{Dest:DestinationCidrBlock,Target:GatewayId}' --output table
---------------------------
|     Dest     | Target   |
+--------------+----------+
|  10.0.0.0/16 |  local   |
+--------------+----------+

$ curl -s -o /dev/null -m 6 -w "%{http_code} / %{time_total}s\n" http://54.180.246.159
000 / 6.006875s

$ ssh -o ConnectTimeout=6 ubuntu@54.180.246.159 'echo 접속됨'
ssh: connect to host 54.180.246.159 port 22: Operation timed out
```

이번에는 **SSH까지 끊겼다.** 경로를 다시 넣으니 둘 다 돌아왔다.

```
$ aws ec2 create-route --route-table-id rtb-0f75736e47022a4fd \
    --destination-cidr-block 0.0.0.0/0 --gateway-id igw-0056c21afeb45fb9e
true

복구 후 HTTP: 200 / 0.036950s
SSH 복구됨
```

### 두 실험에서 배운 구분법

| 끊은 것 | HTTP(80) | SSH(22) | 인스턴스 내부 `curl localhost` |
|---|---|---|---|
| 보안 그룹 80 규칙 | 타임아웃 | **정상** | 200 |
| 라우팅 `0.0.0.0/0` | 타임아웃 | **타임아웃** | 200 |

바깥에서 보면 둘 다 똑같이 "응답 없음"이다. 구분은 **범위**로 한다.

- 특정 포트만 안 되면 → 보안 그룹의 그 포트 규칙
- 모든 포트가 안 되면 → 라우팅, 인터넷 게이트웨이, 퍼블릭 IP처럼 경로 전체에 걸리는 것
- 두 경우 모두 인스턴스 안에서는 `curl localhost`가 200이다 → **서버 프로세스는 멀쩡하다**

마지막 줄이 핵심이다. 서버에 들어갈 수만 있으면 `curl localhost`로 웹 서버가 살아 있는지
먼저 가르고, 살아 있으면 그 바깥(보안 그룹 → 라우팅 → 게이트웨이) 순으로 좁혀 간다.
