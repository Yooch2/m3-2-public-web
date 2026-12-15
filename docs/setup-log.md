# 구성 기록

- 실습일: 2026-12-15
- 리전: 아시아 태평양(서울) `ap-northeast-2`
- AWS 출력 시각은 UTC라서 뒤에 KST를 괄호로 같이 적었다.
- 아래 명령은 모두 실습 전용 IAM 사용자로 실행했다. 명령마다 `--profile`을 붙이지 않은
  것은 셸에서 환경변수로 먼저 지정했기 때문이다.

```
$ export AWS_PROFILE=m3-2
$ export AWS_DEFAULT_REGION=ap-northeast-2
```

## 1. 실습용 IAM 사용자와 최소 권한

### 1-1. 사용자 생성

루트 계정으로는 콘솔에도 CLI에도 접근하지 않았다. 이 미션 전용 사용자
`codyssey-m3-2`를 따로 만들었다.

```
$ aws iam create-user --user-name codyssey-m3-2 --tags Key=Project,Value=codyssey-m3-2 \
    --query 'User.{Name:UserName,Arn:Arn,Created:CreateDate}'
{
    "Name": "codyssey-m3-2",
    "Arn": "arn:aws:iam::344530146249:user/codyssey-m3-2",
    "Created": "2026-12-15T12:42:03+00:00"
}
```

생성 시각은 2026-12-15T12:42:03Z (2026-12-15 21:42:03 KST)다.

### 1-2. 관리형 정책 대신 커스텀 정책을 만든 이유

처음에는 관리형 정책 `AmazonEC2FullAccess` 하나를 붙이면 되겠다고 생각했다.
관리자 권한도 아니고 이름도 EC2라서 미션 조건에 맞아 보였다. 그런데 정책 문서를
열어 보니 EC2만 들어 있는 게 아니었다.

```
$ aws iam get-policy-version --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess \
    --version-id v5 --query 'PolicyVersion.Document'
```

문서에 들어 있는 액션을 추려 보면 이렇다.

| 액션 | 범위 |
|---|---|
| `ec2:*` | EC2/VPC/보안 그룹 전부 (리전 제한 없음) |
| `elasticloadbalancing:*` | 로드밸런서 생성·삭제 |
| `cloudwatch:*` | 지표·알람 |
| `autoscaling:*` | 오토스케일링 그룹 |
| `iam:CreateServiceLinkedRole` | 서비스 연결 역할 생성 |

미션은 "실습과 무관한 서비스 권한은 부여하지 않는다"고 했는데, 이 미션에서 로드밸런서나
오토스케일링은 쓰지 않는다. 게다가 ELB는 미션 7절이 과금 추적 대상으로 지목한
리소스다. 실수로 만들 수 있는 권한을 애초에 안 갖고 있는 쪽이 낫다고 판단해서
필요한 액션만 적은 정책 `codyssey-m3-2-ec2vpc`를 직접 만들었다
([infra/iam-policy-m3-2.json](../infra/iam-policy-m3-2.json)).

정책은 하는 일에 따라 문단(Statement) 5개로 나눴다.

| Sid | 하는 일 | 액션 수 |
|---|---|---|
| `ReadNetworkAndComputeInSeoul` | 조회 (`Describe*`) | 18 |
| `BuildNetworkInSeoul` | VPC·서브넷·IGW·라우팅 생성과 삭제 | 17 |
| `ControlSecurityGroupInSeoul` | 보안 그룹 생성과 규칙 추가·삭제 | 4 |
| `RunInstanceInSeoul` | 키페어, 인스턴스 시작·종료, 볼륨 삭제 | 7 |
| `CheckWhoAmI` | 내 신원과 내게 붙은 정책 조회 | 3 |

조회를 따로 뗀 이유는, 쓰기 권한 없이 상태만 보고 싶을 때 이 문단만 남기면 되기
때문이다. 앞 4개 문단에는 리전 조건을 걸었다.

```json
"Condition": {
  "StringEquals": { "aws:RequestedRegion": "ap-northeast-2" }
}
```

미션 제약이 "모든 리소스는 서울 리전에 생성한다"라서, 권한 자체를 서울 리전으로
묶어 두면 리전을 잘못 골라 다른 곳에 리소스를 만드는 사고를 권한 단계에서 막을 수 있다.
리전을 잘못 고르면 그 리소스는 콘솔 기본 화면에 안 보여서 정리할 때 빠뜨리기 쉽고,
그대로 과금이 계속된다.

넣지 않은 액션도 있다. `ec2:AllocateAddress`(Elastic IP 할당)는 이번 실습에서
Elastic IP를 쓰지 않기로 해서 뺐다. 할당할 권한이 없으면 실수로 만들어 놓고 잊어버려
요금이 붙는 일 자체가 생기지 않는다.

### 1-3. 권한이 실제로 제한되는지 확인

정책을 붙인 뒤 이 사용자로 할 수 있는 일과 없는 일을 직접 호출해서 확인했다.

```
$ aws sts get-caller-identity --profile m3-2
{
    "UserId": "AIDAVAN4Y2PEQESAAY7B2",
    "Account": "344530146249",
    "Arn": "arn:aws:iam::344530146249:user/codyssey-m3-2"
}
```

`Arn`이 `user/codyssey-m3-2`로 끝나므로 루트가 아니라 실습 전용 사용자로 접근한 것이다.

**허용되는 일** — 서울 리전 EC2 조회

```
$ aws ec2 describe-vpcs --profile m3-2 --region ap-northeast-2 --query 'Vpcs[].CidrBlock' --output text
172.31.0.0/16
```

**막히는 일 1** — 실습과 무관한 서비스(S3)

```
$ aws s3api list-buckets --profile m3-2
An error occurred (AccessDenied) when calling the ListBuckets operation:
User: arn:aws:iam::344530146249:user/codyssey-m3-2 is not authorized to perform:
s3:ListAllMyBuckets because no identity-based policy allows the s3:ListAllMyBuckets action
```

**막히는 일 2** — 다른 리전(버지니아 북부)의 같은 조회

```
$ aws ec2 describe-vpcs --profile m3-2 --region us-east-1
An error occurred (UnauthorizedOperation) when calling the DescribeVpcs operation:
You are not authorized to perform this operation. User: arn:aws:iam::344530146249:user/codyssey-m3-2
is not authorized to perform: ec2:DescribeVpcs because no identity-based policy allows the
ec2:DescribeVpcs action
```

같은 명령이 서울에서는 되고 버지니아에서는 거부된다. 액션 이름은 같으니 리전 조건이
실제로 적용된 것이 이 둘을 나란히 놓으면 드러난다.

**막히는 일 3** — RDS 조회

```
$ aws rds describe-db-instances --profile m3-2
An error occurred (AccessDenied) when calling the DescribeDBInstances operation:
User: arn:aws:iam::344530146249:user/codyssey-m3-2 is not authorized to perform:
rds:DescribeDBInstances on resource: arn:aws:rds:ap-northeast-2:344530146249:db:*
```

**막히는 일 4** — 자기 자신에게 관리자 권한 붙이기

```
$ aws iam attach-user-policy --user-name codyssey-m3-2 \
    --policy-arn arn:aws:iam::aws:policy/AdministratorAccess --profile m3-2
An error occurred (AccessDenied) when calling the AttachUserPolicy operation:
User: arn:aws:iam::344530146249:user/codyssey-m3-2 is not authorized to perform:
iam:AttachUserPolicy on resource: user codyssey-m3-2
```

네 번째가 중요하다고 봤다. 권한을 좁혀 놔도 그 사용자가 스스로 권한을 넓힐 수 있으면
좁혀 둔 의미가 없기 때문이다. 정책에 넣은 IAM 액션은 읽기 세 개(`GetUser`,
`ListAttachedUserPolicies`, `sts:GetCallerIdentity`)뿐이라 권한을 바꾸는 호출은 전부 막힌다.

### 1-4. 액세스 키를 둔 곳

액세스 키는 발급 즉시 로컬에만 두었다. 비밀 키는 `aws configure set`으로
`~/.aws/credentials`의 `[m3-2]` 프로필에만 넣었고, 받아 둔 임시 파일은 `shred -u`로 지웠다.
저장소에는 키 값이 들어가지 않도록 `.gitignore`에 `credentials*`, `*.env`를 넣어 두었다.

## 2. 네트워크 구성

### 2-1. VPC 생성

```
$ aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
    --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=m3-2-vpc}]' \
    --query 'Vpc.{ID:VpcId,CIDR:CidrBlock,State:State,Tenancy:InstanceTenancy}'
{
    "ID": "vpc-073da2c81325130e7",
    "CIDR": "10.0.0.0/16",
    "State": "pending",
    "Tenancy": "default"
}
```

기본 VPC(`172.31.0.0/16`)가 이미 있지만 쓰지 않고 새로 만들었다. 미션이 요구한 것이
서브넷 `10.0.1.0/24`를 가진 VPC라서이기도 하고, 기본 VPC는 모든 서브넷이 이미 인터넷에
연결되도록 만들어져 있어서 "라우팅을 붙여야 외부와 통신된다"는 걸 직접 겪어 볼 수 없기
때문이다.

`10.0.0.0/16`은 사설 주소 대역이라 인터넷에서 바로 찾아올 수 없는 주소다. 그래서 뒤에
나오는 퍼블릭 IP와 인터넷 게이트웨이가 필요해진다.

VPC 안에서 DNS 이름을 쓸 수 있게 속성 두 개를 확인했다.

```
$ aws ec2 modify-vpc-attribute --vpc-id vpc-073da2c81325130e7 --enable-dns-hostnames

$ aws ec2 describe-vpc-attribute --vpc-id vpc-073da2c81325130e7 \
    --attribute enableDnsHostnames --query 'EnableDnsHostnames.Value'
True

$ aws ec2 describe-vpc-attribute --vpc-id vpc-073da2c81325130e7 \
    --attribute enableDnsSupport --query 'EnableDnsSupport.Value'
True
```

`enableDnsSupport`는 기본으로 켜져 있었고 `enableDnsHostnames`는 꺼져 있어서 켰다.
이게 꺼져 있으면 인스턴스가 퍼블릭 DNS 이름을 못 받는다. 뒤에서 인스턴스 안에서
`apt-get`으로 패키지를 받아야 하는데, 이름 해석이 안 되면 그 단계에서 막힌다.

### 2-2. 퍼블릭 서브넷 생성

```
$ aws ec2 create-subnet --vpc-id vpc-073da2c81325130e7 --cidr-block 10.0.1.0/24 \
    --availability-zone ap-northeast-2a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=m3-2-public-subnet}]' \
    --query 'Subnet.{ID:SubnetId,CIDR:CidrBlock,AZ:AvailabilityZone,FreeIPs:AvailableIpAddressCount,MapPublicIP:MapPublicIpOnLaunch}'
{
    "ID": "subnet-0fe1ed7254c1c6902",
    "CIDR": "10.0.1.0/24",
    "AZ": "ap-northeast-2a",
    "FreeIPs": 251,
    "MapPublicIP": false
}
```

`/24`는 주소 256개인데 쓸 수 있는 건 251개로 나온다. AWS가 서브넷마다 5개를 가져가기
때문이다(네트워크 주소, 라우터용, DNS용, 예약, 브로드캐스트 자리).

만든 직후에는 `MapPublicIP`가 `false`다. 이 상태로 인스턴스를 만들면 퍼블릭 IP를 못 받아
외부에서 접속할 수 없다. 그래서 켰다.

```
$ aws ec2 modify-subnet-attribute --subnet-id subnet-0fe1ed7254c1c6902 --map-public-ip-on-launch

$ aws ec2 describe-subnets --subnet-ids subnet-0fe1ed7254c1c6902 --query 'Subnets[].MapPublicIpOnLaunch'
[
    true
]
```

### 2-3. 인터넷 게이트웨이 생성과 연결

```
$ aws ec2 create-internet-gateway \
    --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=m3-2-igw}]' \
    --query 'InternetGateway.{ID:InternetGatewayId,Attachments:Attachments}'
{
    "ID": "igw-0056c21afeb45fb9e",
    "Attachments": []
}
```

만든 직후 `Attachments`가 빈 목록이다. 게이트웨이는 만들기만 해서는 어느 VPC에도
붙어 있지 않다. VPC에 붙여야 그 VPC의 출입구가 된다.

```
$ aws ec2 attach-internet-gateway --internet-gateway-id igw-0056c21afeb45fb9e \
    --vpc-id vpc-073da2c81325130e7

$ aws ec2 describe-internet-gateways --internet-gateway-ids igw-0056c21afeb45fb9e \
    --query 'InternetGateways[].Attachments[].{VPC:VpcId,State:State}'
[
    {
        "VPC": "vpc-073da2c81325130e7",
        "State": "available"
    }
]
```

### 2-4. 라우팅 테이블

VPC를 만들면 메인 라우팅 테이블이 하나 같이 생기는데, 거기엔 경로가 하나뿐이다.

```
$ aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-073da2c81325130e7 \
    --query 'RouteTables[].{ID:RouteTableId,Main:Associations[0].Main,Routes:Routes[].{Dest:DestinationCidrBlock,Target:GatewayId}}'
[
    {
        "ID": "rtb-0103d9dd91fc511ce",
        "Main": true,
        "Routes": [
            {
                "Dest": "10.0.0.0/16",
                "Target": "local"
            }
        ]
    }
]
```

`10.0.0.0/16 → local`만 있다. VPC 안끼리는 통신되지만 바깥으로 나가는 길은 없다는 뜻이다.
인터넷 게이트웨이를 VPC에 붙였어도 이 표에 경로가 없으면 패킷은 게이트웨이로 가지 않는다.

메인 테이블을 고치는 대신 퍼블릭용 테이블을 따로 만들었다.

```
$ aws ec2 create-route-table --vpc-id vpc-073da2c81325130e7 \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=m3-2-public-rtb}]' \
    --query 'RouteTable.{ID:RouteTableId,Routes:Routes[].{Dest:DestinationCidrBlock,Target:GatewayId}}'
{
    "ID": "rtb-0f75736e47022a4fd",
    "Routes": [
        {
            "Dest": "10.0.0.0/16",
            "Target": "local"
        }
    ]
}
```

메인을 고치면 이 VPC에 서브넷을 하나 더 만들었을 때 그 서브넷도 자동으로 인터넷에
연결된다. 메인 테이블은 명시적으로 연결하지 않은 서브넷 전부에 적용되기 때문이다.
인터넷에 열려야 하는 서브넷에만 따로 만든 테이블을 붙이면, 나중에 추가되는 서브넷은
기본적으로 닫혀 있게 된다.

기본 경로를 넣고 퍼블릭 서브넷에 연결했다.

```
$ aws ec2 create-route --route-table-id rtb-0f75736e47022a4fd \
    --destination-cidr-block 0.0.0.0/0 --gateway-id igw-0056c21afeb45fb9e
{
    "Return": true
}

$ aws ec2 associate-route-table --route-table-id rtb-0f75736e47022a4fd \
    --subnet-id subnet-0fe1ed7254c1c6902 --query '{AssocID:AssociationId,State:AssociationState.State}'
{
    "AssocID": "rtbassoc-00386378faf0f79d5",
    "State": "associated"
}
```

결과는 이렇다.

```
$ aws ec2 describe-route-tables --route-table-ids rtb-0f75736e47022a4fd \
    --query 'RouteTables[].{ID:RouteTableId,Routes:Routes[].{Dest:DestinationCidrBlock,Target:GatewayId,State:State},Assoc:Associations[].{Subnet:SubnetId,Main:Main}}'
[
    {
        "ID": "rtb-0f75736e47022a4fd",
        "Routes": [
            {
                "Dest": "10.0.0.0/16",
                "Target": "local",
                "State": "active"
            },
            {
                "Dest": "0.0.0.0/0",
                "Target": "igw-0056c21afeb45fb9e",
                "State": "active"
            }
        ],
        "Assoc": [
            {
                "Subnet": "subnet-0fe1ed7254c1c6902",
                "Main": false
            }
        ]
    }
]
```

두 경로가 같이 있는 게 중요하다. 라우팅은 더 좁은(prefix가 긴) 경로를 먼저 보기 때문에,
VPC 안 주소(`10.0.0.0/16`)로 가는 패킷은 `local`로 가고 그 외 전부(`0.0.0.0/0`)가
인터넷 게이트웨이로 간다. `0.0.0.0/0` 하나만 있어도 VPC 안 통신이 끊기지 않는 이유가 이것이다.

같은 VPC의 두 테이블을 나란히 보면 차이가 분명하다.

```
$ aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-073da2c81325130e7 \
    --query 'RouteTables[].{ID:RouteTableId,Main:Associations[0].Main,Dests:Routes[].DestinationCidrBlock}'
[
    {
        "ID": "rtb-0103d9dd91fc511ce",
        "Main": true,
        "Dests": [
            "10.0.0.0/16"
        ]
    },
    {
        "ID": "rtb-0f75736e47022a4fd",
        "Main": false,
        "Dests": [
            "10.0.0.0/16",
            "0.0.0.0/0"
        ]
    }
]
```

### 2-5. 여기까지 각 요소가 맡은 역할

| 요소 | 역할 | 없으면 |
|---|---|---|
| VPC `10.0.0.0/16` | 내 전용 사설 네트워크 범위 | 리소스를 둘 네트워크 자체가 없다 |
| 퍼블릭 서브넷 `10.0.1.0/24` | VPC 안에서 실제로 인스턴스가 들어가는 구역(가용 영역 하나에 속함) | 인스턴스를 배치할 자리가 없다 |
| 인터넷 게이트웨이 | VPC와 인터넷 사이의 출입구. 사설 IP와 퍼블릭 IP를 서로 바꿔 준다 | 패킷이 VPC 밖으로 나갈 통로가 없다 |
| 라우팅 테이블의 `0.0.0.0/0 → igw` | VPC 밖으로 갈 패킷을 게이트웨이로 보내라는 지시 | 게이트웨이가 붙어 있어도 패킷이 거기로 안 간다 |
| 서브넷의 퍼블릭 IP 자동 할당 | 인스턴스가 인터넷에서 찾아올 수 있는 주소를 받게 함 | 사설 IP만 있어 밖에서 도달할 수 없다 |

이 다섯 개 중 하나만 빠져도 외부 접속이 안 된다. 실제로 그런지 확인하려고 구성을 마친
뒤 라우팅 경로와 보안 그룹 규칙을 하나씩 지워 보고 증상을 비교했다. 기록은
[troubleshooting.md](troubleshooting.md) 4번에 있다.

## 3. 보안 그룹

### 3-1. 생성

```
$ aws ec2 create-security-group --group-name m3-2-web-sg \
    --description "m3-2 web server: HTTP/HTTPS public, SSH from my IP only" \
    --vpc-id vpc-073da2c81325130e7 \
    --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=m3-2-web-sg}]' \
    --query 'GroupId' --output text
sg-05b28a66f73927067
```

만든 직후 상태다.

```
$ aws ec2 describe-security-groups --group-ids sg-05b28a66f73927067 \
    --query 'SecurityGroups[].{In:IpPermissions,Out:IpPermissionsEgress[].{Proto:IpProtocol,Cidr:IpRanges[].CidrIp}}'
[
    {
        "In": [],
        "Out": [
            {
                "Proto": "-1",
                "Cidr": [
                    "0.0.0.0/0"
                ]
            }
        ]
    }
]
```

인바운드는 비어 있고 아웃바운드는 전체 허용(`-1`은 모든 프로토콜)이다. 보안 그룹은
기본이 "들어오는 건 다 막고 나가는 건 다 허용"이라 들어올 포트는 직접 적어 줘야 한다.
나가는 쪽을 열어 둔 덕분에 인스턴스에서 `apt-get`으로 패키지를 받을 수 있다.

### 3-2. SSH(22) — 내 IP에서만

먼저 내 공인 IP를 확인했다.

```
$ curl -s https://checkip.amazonaws.com
112.166.158.21
```

```
$ aws ec2 authorize-security-group-ingress --group-id sg-05b28a66f73927067 \
    --ip-permissions "IpProtocol=tcp,FromPort=22,ToPort=22,IpRanges=[{CidrIp=112.166.158.21/32,Description='my laptop only'}]" \
    --query 'SecurityGroupRules[].{ID:SecurityGroupRuleId,Port:FromPort,Cidr:CidrIpv4}'
[
    {
        "ID": "sgr-0aa2e41a32911ee1d",
        "Port": 22,
        "Cidr": "112.166.158.21/32"
    }
]
```

`/32`는 주소 하나만 가리킨다. SSH를 `0.0.0.0/0`으로 열면 인터넷 전체가 22번 포트에
접근할 수 있게 되고, 공개 IP를 가진 서버는 자동화된 로그인 시도를 계속 받는다.
웹 서버와 달리 SSH는 나 말고 누가 쓸 일이 없으므로 출처를 좁히는 비용이 없다.

### 3-3. HTTP(80) — 누구나

```
$ aws ec2 authorize-security-group-ingress --group-id sg-05b28a66f73927067 \
    --ip-permissions "IpProtocol=tcp,FromPort=80,ToPort=80,IpRanges=[{CidrIp=0.0.0.0/0,Description='public web'}]" \
    --query 'SecurityGroupRules[].{ID:SecurityGroupRuleId,Port:FromPort,Cidr:CidrIpv4}'
[
    {
        "ID": "sgr-0ae052a633bd1b392",
        "Port": 80,
        "Cidr": "0.0.0.0/0"
    }
]
```

여기는 반대로 전체에 열어야 한다. 미션 제목이 "누구나 쓰게 하기"고, 방문자가 누구일지
미리 알 수 없는 것이 웹 서비스이기 때문이다. 같은 `0.0.0.0/0`이라도 80번 하나만 여는
것과 전체 포트를 여는 것은 다르다. 전자는 웹 서버 프로세스 하나만 노출되지만, 후자는
그 서버에서 실행 중인 모든 포트가 노출된다.

### 3-4. 최종 인바운드와 금지 규칙 확인

```
$ aws ec2 describe-security-group-rules --filters Name=group-id,Values=sg-05b28a66f73927067 \
    --query 'SecurityGroupRules[?IsEgress==`false`].{Proto:IpProtocol,From:FromPort,To:ToPort,Cidr:CidrIpv4,Desc:Description}' --output table
----------------------------------------------------------------
|                  DescribeSecurityGroupRules                  |
+--------------------+------------------+-------+--------+-----+
|        Cidr        |      Desc        | From  | Proto  | To  |
+--------------------+------------------+-------+--------+-----+
|  0.0.0.0/0         |  public web      |  80   |  tcp   |  80 |
|  112.166.158.21/32 |  my laptop only  |  22   |  tcp   |  22 |
+--------------------+------------------+-------+--------+-----+
```

미션이 금지한 "0.0.0.0/0에 전체 포트 허용" 규칙이 없다는 것도 조회로 확인했다.
프로토콜이 `-1`(전체)이거나 포트 범위가 `0-65535`인 인바운드 규칙을 걸러 봤고 결과가
빈 목록이다.

```
$ aws ec2 describe-security-group-rules --filters Name=group-id,Values=sg-05b28a66f73927067 \
    --query 'SecurityGroupRules[?IsEgress==`false` && (IpProtocol==`-1` || (FromPort==`0` && ToPort==`65535`))]'
[]
```

### 3-5. 보안 그룹과 IAM의 역할 차이

둘 다 "제한"이지만 막는 대상이 다르다.

| | 보안 그룹 | IAM |
|---|---|---|
| 무엇을 막나 | 인스턴스로 들어오고 나가는 **네트워크 패킷** | AWS API를 호출하는 **사람·프로그램의 작업** |
| 기준 | 포트, 프로토콜, 출발지 IP | 누가(Principal), 어떤 액션을, 어떤 리소스에 |
| 이번 실습의 예 | 22번은 내 IP만, 80번은 전체 | `codyssey-m3-2`는 서울 리전 EC2/VPC만 |
| 뚫렸을 때 | 서버의 열린 포트에 아무나 접근 | 계정 전체의 리소스를 생성·삭제당함 |

예를 들어 SSH 키가 유출되면 보안 그룹의 IP 제한이 접속을 막아 주지만, IAM 액세스 키가
유출되면 보안 그룹과 상관없이 콘솔/API로 인스턴스를 새로 만들거나 지울 수 있다.
그래서 둘 중 하나만 조여서는 부족하고, 이번 실습에서도 양쪽을 다 좁혔다.

## 4. 인스턴스 생성과 접속

### 4-1. 키페어

```
$ aws ec2 create-key-pair --key-name m3-2-key --query 'KeyMaterial' --output text > ~/.ssh/m3-2-key.pem
$ chmod 400 ~/.ssh/m3-2-key.pem
$ ls -l ~/.ssh/m3-2-key.pem
-r--------  1 ych  staff  1679 12월 15 21:47 /Users/ych/.ssh/m3-2-key.pem

$ aws ec2 describe-key-pairs --key-names m3-2-key \
    --query 'KeyPairs[].{Name:KeyName,ID:KeyPairId,Type:KeyType,Created:CreateTime,Fingerprint:KeyFingerprint}'
[
    {
        "Name": "m3-2-key",
        "ID": "key-09d4aa5b2d569e764",
        "Type": "rsa",
        "Created": "2026-12-15T12:47:41.257000+00:00",
        "Fingerprint": "c9:eb:df:11:e8:5e:14:a5:06:87:d8:91:dd:53:ad:f0:ec:cc:72:ec"
    }
]
```

CLI로 만들면 프라이빗 키가 표준 출력으로 한 번만 나오므로 바로 `~/.ssh/`에 저장하고
권한을 400으로 바꿨다. AWS는 프라이빗 키를 보관하지 않아서 이 파일을 잃어버리면 같은
키로는 다시 접속할 수 없다. 저장소에는 `.gitignore`의 `*.pem`으로 올라가지 않게 막았다.

### 4-2. 인스턴스 시작

```
$ aws ec2 run-instances \
    --image-id ami-092b1329d209924aa \
    --instance-type t3.micro \
    --key-name m3-2-key \
    --subnet-id subnet-0fe1ed7254c1c6902 \
    --security-group-ids sg-05b28a66f73927067 \
    --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=8,VolumeType=gp3,DeleteOnTermination=true}' \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=m3-2-web}]' \
                         'ResourceType=volume,Tags=[{Key=Name,Value=m3-2-web-root}]' \
    --query 'Instances[].{ID:InstanceId,Type:InstanceType,AZ:Placement.AvailabilityZone,State:State.Name,Subnet:SubnetId,PrivateIP:PrivateIpAddress,AMI:ImageId}'
[
    {
        "ID": "i-0d0ada21ca43533ce",
        "Type": "t3.micro",
        "AZ": "ap-northeast-2a",
        "State": "pending",
        "Subnet": "subnet-0fe1ed7254c1c6902",
        "PrivateIP": "10.0.1.60",
        "AMI": "ami-092b1329d209924aa"
    }
]
```

고른 값과 이유다.

- `t3.micro`: 미션이 지정한 프리 티어 대상 인스턴스
- `ami-092b1329d209924aa`: Canonical 공식 Ubuntu 26.04 LTS. 목록에 더 최신인 26.10이
  있었지만 LTS가 아니라서 골랐다 (Ubuntu는 짝수 해 4월 릴리스가 LTS다)
- 볼륨 8GiB `gp3`, `DeleteOnTermination=true`: 미션 권장이 8~10GiB다. 종료 시 같이
  삭제되게 해 두면 인스턴스만 지우고 볼륨을 남겨 요금이 계속 나가는 사고를 막을 수 있다
- 볼륨에도 `Name` 태그를 붙였다. 정리할 때 어느 실습 볼륨인지 바로 보이게 하려고다

AMI 이름 확인이다.

```
$ aws ec2 describe-images --owners 099720109477 \
    --filters "Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-*-amd64-server-*" "Name=state,Values=available" \
    --query 'reverse(sort_by(Images,&CreationDate))[:3].{AMI:ImageId,Name:Name,Created:CreationDate}' --output table
--------------------------------------------------------------------------------------------------------------------------------
|                                                        DescribeImages                                                        |
+-----------------------+---------------------------+--------------------------------------------------------------------------+
|          AMI          |          Created          |                                  Name                                    |
+-----------------------+---------------------------+--------------------------------------------------------------------------+
|  ami-09e4f91adca54d033|  2026-12-15T02:55:27.000Z |  ubuntu/images/hvm-ssd-gp3/ubuntu-stonking-26.10-amd64-server-20261215   |
|  ami-062548e6dc31c8244|  2026-12-11T10:51:03.000Z |  ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-20261211      |
|  ami-092b1329d209924aa|  2026-12-11T06:40:04.000Z |  ubuntu/images/hvm-ssd-gp3/ubuntu-resolute-26.04-amd64-server-20261211   |
+-----------------------+---------------------------+--------------------------------------------------------------------------+
```

`--owners 099720109477`은 Canonical의 계정 번호다. 이걸 빼면 아무나 올린 이미지가
섞여 나오므로, 같은 이름을 흉내 낸 이미지를 고르지 않으려면 소유자를 지정해야 한다.

실행 상태가 되기를 기다린 뒤 조회했다.

```
$ aws ec2 wait instance-running --instance-ids i-0d0ada21ca43533ce
$ aws ec2 describe-instances --instance-ids i-0d0ada21ca43533ce \
    --query 'Reservations[].Instances[].{State:State.Name,PublicIP:PublicIpAddress,PublicDNS:PublicDnsName,PrivateIP:PrivateIpAddress,Launch:LaunchTime,Vol:BlockDeviceMappings[0].Ebs.VolumeId}'
[
    {
        "State": "running",
        "PublicIP": "54.180.246.159",
        "PublicDNS": "ec2-54-180-246-159.ap-northeast-2.compute.amazonaws.com",
        "PrivateIP": "10.0.1.60",
        "Launch": "2026-12-15T12:47:43+00:00",
        "Vol": "vol-01a3d9f5365fe94ab"
    }
]
```

- 퍼블릭 IPv4: `54.180.246.159` (서브넷의 자동 할당 설정 덕분에 받았다)
- 프라이빗 IPv4: `10.0.1.60` — 내가 만든 서브넷 `10.0.1.0/24` 범위 안이다
- 시작 시각: 2026-12-15T12:47:43Z (2026-12-15 21:47:43 KST)

상태 검사 두 가지가 모두 통과한 것도 확인했다.

```
$ aws ec2 wait instance-status-ok --instance-ids i-0d0ada21ca43533ce
$ aws ec2 describe-instance-status --instance-ids i-0d0ada21ca43533ce \
    --query 'InstanceStatuses[].{Instance:InstanceStatus.Status,System:SystemStatus.Status}'
[
    {
        "Instance": "ok",
        "System": "ok"
    }
]
```

### 4-3. SSH 접속

```
$ ssh -i ~/.ssh/m3-2-key.pem ubuntu@54.180.246.159
Warning: Permanently added '54.180.246.159' (ED25519) to the list of known hosts.

$ hostname
ip-10-0-1-60
$ whoami
ubuntu
$ head -2 /etc/os-release
PRETTY_NAME="Ubuntu 26.04.1 LTS"
NAME="Ubuntu"
$ uptime
 12:50:25 up 2 min,  1 user,  load average: 0.06, 0.10, 0.04
```

`hostname`이 `ip-10-0-1-60`인데 앞에서 조회한 프라이빗 IP `10.0.1.60`과 같다.
내 노트북이 아니라 인스턴스 안에서 실행한 것이 이 값으로 확인된다.

인스턴스 스스로 보는 자기 정보도 메타데이터로 확인했다.

```
$ T=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" \
      -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
$ for k in instance-id local-ipv4 public-ipv4 placement/availability-zone; do
    printf "%-28s %s\n" "$k" "$(curl -s -H "X-aws-ec2-metadata-token: $T" \
      http://169.254.169.254/latest/meta-data/$k)"
  done
instance-id                  i-0d0ada21ca43533ce
local-ipv4                   10.0.1.60
public-ipv4                  54.180.246.159
placement/availability-zone  ap-northeast-2a
```

### 4-4. 아웃바운드 통신 확인

미션 요구사항 1번의 마지막 항목이다.

```
$ curl -sI https://example.com | head -3
HTTP/2 200
date: Tue, 15 Dec 2026 12:50:26 GMT
content-type: text/html; charset=utf-8

$ curl -s https://checkip.amazonaws.com
54.180.246.159
```

두 번째 명령은 "바깥에서 보는 내 주소"를 돌려주는데, 그 값이 인스턴스의 퍼블릭 IP와
같다. 인스턴스에는 `10.0.1.60`밖에 없는데 밖에서는 `54.180.246.159`로 보인다는 뜻이고,
사설 IP와 퍼블릭 IP를 바꿔 주는 일을 인터넷 게이트웨이가 한다는 것이 이 한 줄로 확인된다.

## 5. 웹 서버 설치와 사이트 배포

### 5-1. Nginx 설치

```
$ sudo apt-get update -qq && sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -qq nginx

$ nginx -v
nginx version: nginx/1.28.3 (Ubuntu)
```

웹 서버로 Nginx를 고른 이유는 Ubuntu 저장소에 패키지가 있어서 설치 한 번으로 서비스
등록까지 끝나고, 뒤에서 할 리버스 프록시와 HTTPS 적용도 같은 설정 파일에서 이어서
할 수 있기 때문이다.

```
$ systemctl is-active nginx
active
$ systemctl is-enabled nginx
enabled
$ systemctl status nginx --no-pager | head -5
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-15 12:52:29 UTC; 5s ago
```

`enabled`라서 인스턴스를 재부팅해도 다시 뜬다. 실제로 켜고 듣고 있는 포트도 확인했다.

```
$ sudo ss -tlnp | grep -E ":(80|443)"
LISTEN 0      511          0.0.0.0:80        0.0.0.0:*
LISTEN 0      511             [::]:80           [::]:*
```

80번만 듣고 있고 443번은 아직 없다. HTTPS는 뒤(보너스 1)에서 붙인다.

### 5-2. 올린 사이트

기본 안내 페이지 대신 m1-1 미션에서 만든 포트폴리오 사이트를 올렸다. 이 미션 제목이
"내가 만든 웹사이트를 인터넷에 올려 누구나 쓰게 하기"라서, 앞 미션에서 직접 만든
사이트를 그대로 쓰는 게 맞다고 봤다.

```
$ tar czf - index.html css js images | ssh -i ~/.ssh/m3-2-key.pem ubuntu@54.180.246.159 \
    'mkdir -p ~/site && tar xzf - -C ~/site'

$ sudo rm -f /var/www/html/index.nginx-debian.html
$ sudo cp -r ~/site/. /var/www/html/
$ sudo chown -R root:root /var/www/html
$ ls -l /var/www/html
total 20
drwxr-xr-x 2 root root 4096 Dec 15 12:52 css
drwxr-xr-x 2 root root 4096 Dec 15 12:52 images
-rw-r--r-- 1 root root 4700 Dec 15 12:52 index.html
drwxr-xr-x 2 root root 4096 Dec 15 12:52 js
```

`scp -r` 대신 `tar`로 묶어 파이프로 넘긴 이유는, 디렉터리 구조와 파일 권한이 한 번에
그대로 옮겨 가고 전송도 한 번으로 끝나기 때문이다.

옮긴 뒤 macOS가 만드는 `._`로 시작하는 파일이 같이 따라간 걸 발견해서 지웠다. 자세한
건 [troubleshooting.md](troubleshooting.md) 1번에 적었다.

### 5-3. 인스턴스 내부 응답 (미션 요구사항 2)

```
$ curl -sI http://localhost | head -6
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Tue, 15 Dec 2026 12:52:53 GMT
Content-Type: text/html
Content-Length: 4700
Last-Modified: Tue, 15 Dec 2026 12:52:53 GMT

$ curl -s http://localhost | grep -m1 "<title>"
  <title>유창희 | 포트폴리오</title>
```

`Content-Length: 4700`이 올린 `index.html`의 크기와 같고 제목도 내 사이트 제목이다.
Nginx 기본 안내 페이지가 아니라 내가 올린 페이지가 응답된 것이 이 둘로 확인된다.

## 6. 외부 접속 검증 (미션 요구사항 5 — 방식 A)

미션이 제시한 두 방식 중 **(A) 브라우저로 `http://<퍼블릭IP>` 접속**을 골랐다.
올린 것이 정적 사이트라 페이지가 그대로 보이는 쪽이 "누구나 쓸 수 있다"를 더 직접
보여 준다고 봤다. (B)의 `/health`는 뒤의 보너스 2에서 컨테이너를 붙이면서 같이 만들었다.

### 6-1. 내 노트북에서 요청

인스턴스 안이 아니라 내 노트북에서 퍼블릭 IP로 요청했다.

```
$ curl -sI http://54.180.246.159 | head -5
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Tue, 15 Dec 2026 12:53:01 GMT
Content-Type: text/html
Content-Length: 4700

$ curl -s http://54.180.246.159 | grep -m1 "<title>"
  <title>유창희 | 포트폴리오</title>
```

HTML만이 아니라 페이지가 참조하는 파일도 모두 받아지는지 확인했다.

```
$ curl -s -o /dev/null -w "%{http_code} %{size_download}\n" http://54.180.246.159/css/style.css
200 10737
$ curl -s -o /dev/null -w "%{http_code} %{size_download}\n" http://54.180.246.159/js/main.js
200 12775
$ curl -s -o /dev/null -w "%{http_code} %{size_download}\n" http://54.180.246.159/images/profile.jpg
200 8077
```

### 6-2. 브라우저 화면

![퍼블릭 IP로 접속한 브라우저 화면](images/external-http.png)

주소창에 `54.180.246.159`가 있고 페이지가 정상적으로 표시된다.

처음 열었을 때는 페이지 대신 "이 사이트는 보안 연결을 지원하지 않습니다" 경고가 떴다.
원인과 조치는 [troubleshooting.md](troubleshooting.md) 2번에 적었다.

### 6-3. 요청이 지나온 경로

외부 요청이 여기까지 오려면 앞에서 만든 설정이 전부 맞물려야 한다.

```
내 노트북 (112.166.158.21)
   │  http://54.180.246.159  (TCP 80)
   ▼
인터넷
   │
   ▼
Internet Gateway (igw-0056c21afeb45fb9e)   ← VPC에 attach 되어 있어야 통과
   │  목적지 54.180.246.159 → 10.0.1.60 으로 변환
   ▼
라우팅 테이블 (rtb-0f75736e47022a4fd)      ← 0.0.0.0/0 → igw 경로가 있어야 함
   │
   ▼
퍼블릭 서브넷 10.0.1.0/24
   │
   ▼
보안 그룹 (sg-05b28a66f73927067)           ← 80/tcp 0.0.0.0/0 규칙에서 허용
   │
   ▼
EC2 i-0d0ada21ca43533ce (10.0.1.60)
   │
   ▼
Nginx (0.0.0.0:80) → /var/www/html/index.html → 200 OK
```

이 중 하나라도 빠지면 증상이 다르게 나타난다.

| 빠진 것 | 증상 |
|---|---|
| 퍼블릭 IP 미할당 | 접속할 주소 자체가 없다 |
| 라우팅의 `0.0.0.0/0 → igw` | 요청이 들어와도 응답이 나가지 못해 **타임아웃** |
| 보안 그룹의 80번 허용 | 패킷이 버려져 **타임아웃** (거절이 아니라 무응답) |
| Nginx 미실행 | 포트가 닫혀 있어 **Connection refused** |

타임아웃과 `Connection refused`가 갈리는 지점이 중요하다. 거절 응답이 온다는 건
네트워크 경로는 뚫렸고 그 포트에 프로세스가 없다는 뜻이라서, 보안 그룹이 아니라
서버 쪽을 봐야 한다는 신호가 된다.

## 7. (보너스 2) Docker 컨테이너로 웹 서비스 배포

### 7-1. 구성을 바꾼 이유

여기까지는 호스트의 Nginx가 `/var/www/html`의 파일을 직접 내보내고 있었다. 이걸
**컨테이너가 사이트를 서비스하고, 호스트 Nginx는 앞에서 받아 넘기기만 하는** 구조로 바꿨다.

```
[ 바깥 ] →  호스트 Nginx :80  →  컨테이너 :8080→80  →  사이트 파일
            (받아서 넘김)         (실제 서비스)
```

이렇게 나눈 이유는 두 가지다.

1. 사이트를 바꿀 때 호스트를 건드리지 않아도 된다. 이미지를 새로 만들어 컨테이너만
   갈아 끼우면 되고, 문제가 생기면 이전 이미지로 되돌리면 된다.
2. 뒤에서 붙일 HTTPS 인증서를 호스트 Nginx 한 곳에서만 관리하면 된다. 컨테이너는
   평문 HTTP만 다루고 암호화는 앞단이 책임진다.

### 7-2. Docker 설치

```
$ sudo apt-get install -y -qq docker.io
$ docker --version
Docker version 29.1.3, build 29.1.3-0ubuntu4.1
$ systemctl is-active docker
active
$ systemctl is-enabled docker
enabled
```

Docker 공식 저장소를 추가하지 않고 Ubuntu 저장소의 `docker.io`를 썼다. 이번에 필요한
기능이 이미지 빌드와 컨테이너 실행뿐이라, 저장소 키를 추가하는 단계를 늘릴 이유가 없었다.

### 7-3. 이미지

빌드에 쓴 파일은 저장소의 [infra/container/](../infra/container/)에 있다.

`Dockerfile`:

```dockerfile
FROM nginx:1.27-alpine
COPY default.conf /etc/nginx/conf.d/default.conf
COPY site/ /usr/share/nginx/html/
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q -O- http://127.0.0.1/health || exit 1
```

베이스 이미지를 `alpine` 판으로 고른 이유는 내보낼 것이 정적 파일뿐이라 큰 이미지가
필요 없기 때문이다. `HEALTHCHECK`를 넣으면 컨테이너가 스스로 상태를 확인하고 그 결과가
`docker ps`의 `STATUS`에 `healthy`로 나온다. 프로세스가 떠 있는 것과 응답을 돌려주는
것은 다른 일이라, 떠 있지만 응답하지 못하는 상태를 구분하려면 이런 확인이 필요하다.

`default.conf`에 헬스체크 경로를 넣었다.

```nginx
location = /health {
    default_type text/plain;
    add_header Cache-Control "no-store" always;
    return 200 "OK\n";
}
```

`location =`은 정확히 그 경로일 때만 맞는다는 뜻이고, 파일을 읽지 않고 `return`으로
바로 응답하므로 디스크가 어떤 상태든 같은 답이 나온다. `no-store`를 넣은 이유는
헬스체크 응답이 캐시되면 서버가 죽은 뒤에도 "OK"를 받을 수 있기 때문이다.

빌드 결과다.

```
$ cd ~/app && sudo docker build -t m3-2-portfolio:1.0 .
...
Successfully built 03d2feacb07f
Successfully tagged m3-2-portfolio:1.0

$ sudo docker images m3-2-portfolio
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
m3-2-portfolio:1.0   03d2feacb07f       74.1MB         21.2MB
```

### 7-4. 컨테이너 실행과 포트 매핑

```
$ sudo docker run -d --name portfolio --restart unless-stopped \
    -p 127.0.0.1:8080:80 m3-2-portfolio:1.0
b2c23182c870ae18a605c501d5ea82a51db79e1b9ef30dcc965e9a4c5f9fbdfd
```

- **이미지**: `m3-2-portfolio:1.0`
- **포트 매핑**: `127.0.0.1:8080 → 컨테이너 80`
- **재시작 정책**: `unless-stopped` (인스턴스를 재부팅해도 컨테이너가 다시 뜬다)

`-p 8080:80`이 아니라 `-p 127.0.0.1:8080:80`으로 쓴 것이 중요하다. 앞에 IP를 적지
않으면 Docker가 모든 인터페이스(`0.0.0.0`)에 포트를 열고, 그 규칙을 iptables에 직접
넣기 때문에 보안 그룹에서 8080을 막아 두지 않았다면 바깥에서 컨테이너에 바로 닿을 수
있다. 루프백에만 묶어 두면 들어오는 길이 호스트 Nginx 하나로 고정된다.

```
$ sudo docker ps
CONTAINER ID   IMAGE                COMMAND                  CREATED         STATUS                   PORTS                    NAMES
b2c23182c870   m3-2-portfolio:1.0   "/docker-entrypoint.…"   9 seconds ago   Up 8 seconds (healthy)   127.0.0.1:8080->80/tcp   portfolio
```

![docker ps 결과](images/docker-ps.png)

`STATUS`가 `Up ... (healthy)`다. 컨테이너가 떠 있는 것과 `/health`가 200을 돌려주는
것이 모두 확인된 상태다.

### 7-5. 호스트 Nginx를 리버스 프록시로 전환

적용한 설정은 [infra/nginx/m3-2-site.conf](../infra/nginx/m3-2-site.conf)다.

```nginx
server {
    listen 80 default_server;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

`X-Forwarded-For`를 넘기는 이유는, 프록시를 거치면 컨테이너 입장에서 모든 요청이
호스트(`172.17.0.1`)에서 온 것으로 보이기 때문이다. 원래 방문자 IP를 로그에 남기려면
헤더로 따로 전달해야 한다.

바꾸기 전에 원본을 백업하고, 적용 전에 문법 검사를 했다.

```
$ sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak
$ sudo cp /tmp/m3-2-site.conf /etc/nginx/sites-available/default
$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
$ sudo systemctl reload nginx
```

`restart`가 아니라 `reload`를 쓴 이유는 처리 중인 연결을 끊지 않고 설정만 다시 읽기
때문이다. `nginx -t`를 먼저 돌리는 것도 같은 이유로, 문법이 틀린 설정으로 재시작하면
웹 서버가 아예 안 뜬다.

### 7-6. 검증

인스턴스 안에서:

```
$ curl -sI http://localhost | head -4
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
...
$ curl -s http://localhost/health
OK
```

바깥(내 노트북)에서:

```
$ curl -sI http://54.180.246.159 | head -3
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)

$ curl -s -w "\nHTTP %{http_code}\n" http://54.180.246.159/health
OK
HTTP 200
```

![브라우저에서 /health 호출 결과](images/external-health.png)

응답 헤더의 `Server`가 호스트 Nginx 버전(`1.28.3 (Ubuntu)`)으로 나오고, 컨테이너 안의
Nginx는 `1.27.5`다. 바깥에서는 프록시만 보이고 뒤에 무엇이 있는지는 드러나지 않는다.

이로써 미션이 요구한 두 검증 방식이 모두 확인됐다.

| 방식 | 결과 |
|---|---|
| (A) 브라우저로 `http://54.180.246.159` | 포트폴리오 페이지 정상 표시 |
| (B) `GET http://54.180.246.159/health` | `200`, 본문 `OK` |

## 8. (보너스 1) 도메인 연결과 HTTPS 적용

### 8-1. 서브도메인

무료 동적 DNS 서비스인 Duck DNS에서 `yooch-m3-2.duckdns.org`를 만들고 인스턴스의
퍼블릭 IP를 가리키게 했다.

```
$ dig +short yooch-m3-2.duckdns.org
54.180.246.159
```

`sslip.io`나 `nip.io`처럼 IP가 이름에 박혀 있어 가입 없이 쓰는 서비스도 있는데 쓰지
않았다. Let's Encrypt는 "등록 도메인 하나당 일정 기간 발급 수"에 한도를 두는데,
그런 서비스는 전 세계 사용자가 같은 등록 도메인(`sslip.io`)을 공유해서 한도에 걸릴 수
있기 때문이다. `duckdns.org`는 Public Suffix List에 올라 있어서 서브도메인 하나하나가
별개의 등록 도메인으로 취급되고, 한도도 따로 센다.

```
$ curl -s https://publicsuffix.org/list/public_suffix_list.dat | grep -E "^(sslip\.io|nip\.io|duckdns\.org)$"
duckdns.org
```

### 8-2. 인증서 발급 전 준비

**보안 그룹에 443 열기**

```
$ aws ec2 authorize-security-group-ingress --group-id sg-05b28a66f73927067 \
    --ip-permissions "IpProtocol=tcp,FromPort=443,ToPort=443,IpRanges=[{CidrIp=0.0.0.0/0,Description='public web tls'}]"
```

**certbot 설치**

```
$ sudo apt-get install -y -qq certbot python3-certbot-nginx
$ certbot --version
certbot 4.0.0
```

**server_name을 도메인으로 바꾸기**

`certbot --nginx`는 `-d`로 준 도메인이 `server_name`에 있는 블록을 찾아서 고친다.
`server_name _;`인 채로 두면 블록을 못 찾아 실패하므로 먼저 바꿔 두었다.

### 8-3. 발급

```
$ sudo certbot --nginx -d yooch-m3-2.duckdns.org --non-interactive --agree-tos \
    --register-unsafely-without-email --redirect
Account registered.
Requesting a certificate for yooch-m3-2.duckdns.org

Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/yooch-m3-2.duckdns.org/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/yooch-m3-2.duckdns.org/privkey.pem
This certificate expires on 2027-03-15.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

Successfully deployed certificate for yooch-m3-2.duckdns.org to /etc/nginx/sites-enabled/default
Congratulations! You have successfully enabled HTTPS on https://yooch-m3-2.duckdns.org
```

이메일 없이 등록(`--register-unsafely-without-email`)한 이유는 이 실습이 끝나면
인스턴스를 지울 것이라서다. 실제로 운영하는 서버라면 이메일을 등록해 만료 임박 알림을
받아야 한다. 알림이 없으면 갱신이 조용히 실패했을 때 90일 뒤 사이트가 통째로 멈춘다.

발급이 되려면 80번 포트로 Let's Encrypt가 보낸 요청이 이 서버에 닿아야 한다
(HTTP-01 방식). 앞에서 80번을 `0.0.0.0/0`으로 열어 둔 것이 여기서 쓰인다. 보안 그룹을
내 IP로만 열어 뒀다면 발급 단계에서 막혔을 것이다.

### 8-4. 인증서 확인

```
$ echo | openssl s_client -connect yooch-m3-2.duckdns.org:443 \
    -servername yooch-m3-2.duckdns.org 2>/dev/null | openssl x509 -noout -subject -issuer -dates
subject=CN=yooch-m3-2.duckdns.org
issuer=C=US, O=Let's Encrypt, CN=YE1
notBefore=Dec 15 12:09:57 2026 GMT
notAfter=Mar 15 12:09:56 2027 GMT
```

- 발급 대상(`subject`)이 내 도메인이고
- 발급자(`issuer`)가 Let's Encrypt이며
- 유효 기간이 90일이다 (Let's Encrypt는 90일짜리만 준다)

![HTTPS로 접속한 브라우저 화면](images/https-browser.png)

주소창에 `yooch-m3-2.duckdns.org`가 있고, 앞에서 IP로 접속했을 때 나오던 "주의 요함"
표시가 사라졌다.

### 8-5. 자동 갱신

```
$ systemctl list-timers certbot* --no-pager
NEXT                        LEFT LAST PASSED UNIT          ACTIVATES
Wed 2026-12-16 02:16:36 UTC  13h -         - certbot.timer certbot.service

$ sudo certbot renew --dry-run
Congratulations, all simulated renewals succeeded:
  /etc/letsencrypt/live/yooch-m3-2.duckdns.org/fullchain.pem (success)
```

`--dry-run`은 실제로 발급받지 않고 갱신 절차만 그대로 밟아 본다. 90일 뒤에 처음
갱신이 돌 때 실패하는 것보다, 지금 한 번 돌려 보고 성공을 확인해 두는 쪽이 낫다.

### 8-6. 최종 설정

certbot이 자동으로 고쳐 놓은 설정은 퍼블릭 IP로 직접 들어온 요청에 404를 돌려줬다.
미션 요구사항 5의 (A)가 깨지는 문제라 설정을 직접 정리했다. 경위는
[troubleshooting.md](troubleshooting.md) 3번에 있다.

정리한 설정은 [infra/nginx/m3-2-site.conf](../infra/nginx/m3-2-site.conf)이고,
컨테이너로 넘기는 부분은 HTTP/HTTPS 양쪽에서 같아서
[infra/nginx/proxy-to-container.conf](../infra/nginx/proxy-to-container.conf)로 빼서
`include`했다. 서버 블록은 셋이다.

| 블록 | 받는 요청 | 하는 일 |
|---|---|---|
| `listen 80; server_name <도메인>` | 도메인으로 온 평문 | `301` → HTTPS |
| `listen 80 default_server; server_name _` | 이름이 안 맞는 평문(= IP 직접 접속) | 사이트를 그대로 응답 |
| `listen 443 ssl; server_name <도메인>` | HTTPS | 사이트를 응답 |

### 8-7. 최종 동작 확인

```
$ for u in "http://54.180.246.159" "http://54.180.246.159/health" \
           "http://yooch-m3-2.duckdns.org" "https://yooch-m3-2.duckdns.org" \
           "https://yooch-m3-2.duckdns.org/health"; do
    printf "%-45s → HTTP %s\n" "$u" "$(curl -s -o /dev/null -w '%{http_code}' "$u")"
  done
http://54.180.246.159                         → HTTP 200
http://54.180.246.159/health                  → HTTP 200
http://yooch-m3-2.duckdns.org                 → HTTP 301
https://yooch-m3-2.duckdns.org                → HTTP 200
https://yooch-m3-2.duckdns.org/health         → HTTP 200

$ curl -sI http://yooch-m3-2.duckdns.org | grep -iE "^(HTTP|location)"
HTTP/1.1 301 Moved Permanently
Location: https://yooch-m3-2.duckdns.org/
```
