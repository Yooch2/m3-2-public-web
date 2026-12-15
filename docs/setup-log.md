# 구성 기록

- 실습일: 2026-12-15
- 리전: 아시아 태평양(서울) `ap-northeast-2`
- AWS 출력 시각은 UTC라서 뒤에 KST를 괄호로 같이 적었다.
- 아래 명령은 모두 실습 전용 프로필 `--profile m3-2`로 실행했다.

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
