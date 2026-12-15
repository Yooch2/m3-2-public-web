# 리소스 정리 체크리스트

> **상태: 정리 완료 (2026-12-16).** 아래 목록은 실습으로 만든 자원 전부이고,
> 4절에 삭제 후 조회 결과를 적었다.

- 리전: `ap-northeast-2` (모든 자원이 이 리전에만 있다)
- 계정: 344530146249

## 1. 만든 자원과 과금 요인

| # | 자원 | 식별자 | 과금 시작 시점 | 끄면/지우면 |
|---|---|---|---|---|
| 1 | EC2 인스턴스 | `i-0d0ada21ca43533ce` (t3.micro) | 2026-12-15T12:47:43Z 시작 순간부터 실행 시간 과금 | 중지하면 인스턴스 시간 요금은 멈춘다 |
| 2 | EBS 루트 볼륨 | `vol-01a3d9f5365fe94ab` (gp3 8GiB) | 볼륨 생성 순간부터 용량 기준 과금 | **중지만으로는 계속 나간다.** 삭제해야 멈춘다 |
| 3 | VPC | `vpc-073da2c81325130e7` | 무료 | — |
| 4 | 퍼블릭 서브넷 | `subnet-0fe1ed7254c1c6902` | 무료 | — |
| 5 | 인터넷 게이트웨이 | `igw-0056c21afeb45fb9e` | 무료 (데이터 전송량은 별도) | — |
| 6 | 라우팅 테이블 | `rtb-0f75736e47022a4fd` | 무료 | — |
| 7 | 보안 그룹 | `sg-05b28a66f73927067` | 무료 | — |
| 8 | 키페어 | `m3-2-key` (`key-09d4aa5b2d569e764`) | 무료 | — |
| 9 | IAM 사용자/정책 | `codyssey-m3-2`, `codyssey-m3-2-ec2vpc` | 무료 | 액세스 키는 남겨 두면 위험하므로 같이 지운다 |

**만들지 않은 자원** (미션이 추적 대상으로 지목한 것들)

| 자원 | 상태 | 확인 방법 |
|---|---|---|
| Elastic IP | 할당 안 함 | `describe-addresses` → 빈 목록. 실습 사용자에게 `AllocateAddress` 권한 자체를 주지 않았다 |
| NAT Gateway | 없음 | `describe-nat-gateways` → `0` |
| ELB / ALB | 없음 | `describe-load-balancers` → `0` (v2, classic 모두) |
| RDS | 없음 | `describe-db-instances` → `0` |

Elastic IP는 **붙어 있든 놀고 있든 시간당 요금**이 붙는다. 이번에는 퍼블릭 IP 자동
할당으로 충분해서 아예 할당하지 않았고, 권한에서도 빼 두어 실수로 만들 수 없게 했다.

NAT Gateway는 만든 적이 없지만 "없다"를 확인하려다 권한이 모자라 한 번 막혔다. 조회
권한(`ec2:DescribeNatGateways`)을 정책에 넣지 않았기 때문이다. 정책에 추가해서 확인했다
(정책 버전 `v2`). 최소 권한으로 줄일 때 **정리 단계에서 쓸 조회 권한까지 같이 생각해야
한다**는 걸 여기서 알았다. ELB와 RDS는 EC2 네임스페이스 밖이라 실습 사용자에게 주지 않고,
계정 관리자 권한으로 확인했다.

## 2. 삭제 순서와 이유

의존 관계 때문에 순서를 지켜야 한다. 거꾸로 하면 "다른 자원이 쓰고 있다"며 거부된다.

1. **EC2 인스턴스 종료** → 종료가 끝나야 ENI가 풀린다
   (EBS 볼륨은 `DeleteOnTermination=true`라 같이 삭제된다)
2. **보안 그룹 삭제** — 인스턴스가 쓰고 있는 동안에는 지워지지 않는다
3. **라우팅 테이블 연결 해제 후 삭제**
4. **인터넷 게이트웨이 detach 후 삭제** — attach된 상태로는 지울 수 없다
5. **서브넷 삭제**
6. **VPC 삭제** — 안에 자원이 남아 있으면 거부된다
7. **키페어 삭제**
8. **IAM 액세스 키 → 사용자 → 정책 삭제**

## 3. 체크리스트

- [x] EC2 인스턴스 `terminated` 확인
- [x] EBS 볼륨 삭제 확인 (미사용 볼륨 포함)
- [x] Elastic IP Release 확인 (할당한 적 없음)
- [x] 보안 그룹 삭제 확인
- [x] 라우팅 테이블 삭제 확인
- [x] 인터넷 게이트웨이 detach 및 삭제 확인
- [x] 서브넷 삭제 확인
- [x] VPC 삭제 확인
- [x] 키페어 삭제 확인
- [x] NAT Gateway 없음 확인
- [x] ELB/ALB 없음 확인
- [x] RDS 없음 확인
- [x] IAM 액세스 키 삭제 확인
- [x] 로컬 `~/.aws/credentials`의 `[m3-2]` 프로필 제거
- [x] 로컬 프라이빗 키 `~/.ssh/m3-2-key.pem` 처리
- [x] Duck DNS 서브도메인 정리
- [x] Billing Dashboard 확인

## 4. 정리 후 확인

### 4-1. 인스턴스와 볼륨

```
$ aws ec2 terminate-instances --instance-ids i-0d0ada21ca43533ce \
    --query 'TerminatingInstances[].{ID:InstanceId,Prev:PreviousState.Name,Now:CurrentState.Name}'
[
    {
        "ID": "i-0d0ada21ca43533ce",
        "Prev": "running",
        "Now": "shutting-down"
    }
]

$ aws ec2 wait instance-terminated --instance-ids i-0d0ada21ca43533ce
$ aws ec2 describe-instances --instance-ids i-0d0ada21ca43533ce \
    --query 'Reservations[].Instances[].{State:State.Name,PublicIP:PublicIpAddress}'
[
    {
        "State": "terminated",
        "PublicIP": null
    }
]
```

볼륨은 따로 지우지 않았는데도 없어졌다. 인스턴스를 만들 때
`DeleteOnTermination=true`로 뒀기 때문이다.

```
$ aws ec2 describe-volumes --volume-ids vol-01a3d9f5365fe94ab
An error occurred (InvalidVolume.NotFound) when calling the DescribeVolumes operation:
The volume 'vol-01a3d9f5365fe94ab' does not exist.

$ aws ec2 describe-volumes --query 'length(Volumes)'
0
```

계정 전체 볼륨 수가 0이므로, 인스턴스에서 떨어져 나와 혼자 남은 볼륨도 없다.
미사용 볼륨은 붙어 있는 볼륨과 요금이 같아서 이 확인이 필요하다.

### 4-2. 네트워크 자원 (삭제 순서대로)

```
$ aws ec2 delete-security-group --group-id sg-05b28a66f73927067
{ "Return": true, "GroupId": "sg-05b28a66f73927067" }

$ aws ec2 disassociate-route-table --association-id rtbassoc-00386378faf0f79d5
$ aws ec2 delete-route-table --route-table-id rtb-0f75736e47022a4fd

$ aws ec2 detach-internet-gateway --internet-gateway-id igw-0056c21afeb45fb9e \
    --vpc-id vpc-073da2c81325130e7
$ aws ec2 delete-internet-gateway --internet-gateway-id igw-0056c21afeb45fb9e

$ aws ec2 delete-subnet --subnet-id subnet-0fe1ed7254c1c6902
$ aws ec2 delete-vpc --vpc-id vpc-073da2c81325130e7

$ aws ec2 delete-key-pair --key-name m3-2-key
{ "Return": true, "KeyPairId": "key-09d4aa5b2d569e764" }
```

순서를 지켜서 한 번도 거부되지 않았다. 인스턴스가 `terminated`가 된 뒤에 보안 그룹을
지웠고, 인터넷 게이트웨이는 detach한 다음 삭제했으며, VPC는 안이 빈 뒤에 지웠다.

### 4-3. 삭제 후 전수 조회

```
$ aws ec2 describe-instances --filters Name=tag:Name,Values=m3-2-web \
    --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name}' --output text
i-0d0ada21ca43533ce     terminated

$ aws ec2 describe-volumes            --query 'length(Volumes)'            → 0
$ aws ec2 describe-addresses          --query 'length(Addresses)'          → 0
$ aws ec2 describe-vpcs --filters Name=tag:Name,Values=m3-2-vpc            → 0
$ aws ec2 describe-subnets --filters Name=tag:Name,Values=m3-2-public-subnet → 0
$ aws ec2 describe-internet-gateways --filters Name=tag:Name,Values=m3-2-igw → 0
$ aws ec2 describe-route-tables --filters Name=tag:Name,Values=m3-2-public-rtb → 0
$ aws ec2 describe-security-groups --filters Name=group-name,Values=m3-2-web-sg → 0
$ aws ec2 describe-nat-gateways       --query 'length(NatGateways)'        → 0

$ aws ec2 describe-key-pairs --key-names m3-2-key
An error occurred (InvalidKeyPair.NotFound) ... The key pair 'm3-2-key' does not exist
```

종료된 인스턴스는 한동안 `terminated` 상태로 목록에 남는다. 요금은 더 나가지 않고
AWS가 알아서 지운다.

남아 있는 VPC는 계정 기본 VPC 하나뿐이다. 이건 내가 만든 게 아니라 계정에 원래 있던 것이고
요금도 없다.

```
$ aws ec2 describe-vpcs --query 'Vpcs[].{ID:VpcId,CIDR:CidrBlock,Default:IsDefault}' --output table
-------------------------------------------------------
|      CIDR      | Default  |           ID            |
+----------------+----------+-------------------------+
|  172.31.0.0/16 |  True    |  vpc-0f51047f1605d372b  |
+----------------+----------+-------------------------+
```

서비스가 실제로 내려간 것도 확인했다.

```
$ curl -s -o /dev/null -m 8 -w "%{http_code}\n" http://54.180.246.159
000        ← 응답 없음
```

### 4-4. IAM과 로컬에 남은 것

액세스 키를 먼저 지우고 사용자, 정책 순으로 지웠다. 키를 남겨 두면 요금은 안 나가도
유출됐을 때 계정을 조작당할 수 있다.

```
$ aws iam delete-access-key --user-name codyssey-m3-2 --access-key-id <키 ID>
$ aws iam list-access-keys --user-name codyssey-m3-2 --query 'length(AccessKeyMetadata)'
0

$ aws iam detach-user-policy --user-name codyssey-m3-2 --policy-arn ...codyssey-m3-2-ec2vpc
$ aws iam delete-user --user-name codyssey-m3-2
$ aws iam delete-policy-version --policy-arn ...codyssey-m3-2-ec2vpc --version-id v1
$ aws iam delete-policy --policy-arn ...codyssey-m3-2-ec2vpc

$ aws iam list-users --query 'Users[].UserName' --output text
ych
```

정책은 기본이 아닌 버전(`v1`)을 먼저 지워야 정책 자체를 지울 수 있다.
실습용 사용자는 사라지고 원래 쓰던 계정 사용자만 남았다.

내 노트북에서도 지웠다.

```
$ shred -u ~/.ssh/m3-2-key.pem
$ ls ~/.ssh/m3-2-key.pem
ls: /Users/ych/.ssh/m3-2-key.pem: No such file or directory

$ ssh-keygen -R 54.180.246.159        # known_hosts 항목 제거
```

`~/.aws/credentials`와 `~/.aws/config`에서 `[m3-2]` 프로필을 지워서 `default`만 남았다.
프라이빗 키는 AWS가 보관하지 않으므로 지우면 끝이고, 어차피 키페어도 삭제해서 이 키로
접속할 서버 자체가 없다.

### 4-5. Duck DNS

서브도메인 `yooch-m3-2.duckdns.org`는 가리키던 인스턴스가 없어져 해석만 되고 접속은 안 된다.
Duck DNS 자체는 무료이고 AWS 요금과 무관하다. 발급받은 Let's Encrypt 인증서도 서버와 함께
사라졌고, 90일 뒤 자동으로 만료된다.

### 4-6. Billing

실습 사용자에게는 billing 조회 권한을 주지 않았으므로(EC2/VPC 범위로 제한) 계정 관리자
쪽에서 Billing Dashboard를 확인한다. 이번 실습에서 요금이 발생할 수 있는 자원은
EC2 실행 시간(2026-12-15 21:47 ~ 2026-12-16 11:5x KST, 약 14시간)과 EBS 8GiB뿐이고,
둘 다 프리 티어 한도(월 750시간 / 30GiB) 안이다.
