# 리소스 정리 체크리스트

증빙을 모두 모은 뒤 위에서부터 지웁니다. 안에 있는 자원이 남으면 바깥 자원이 삭제되지 않습니다.

| 완료 | 순서 | 작업 | 확인 기준 |
|---|---|---|---|
| [x] | 1 | EC2 인스턴스 종료 | 상태 "종료됨" |
| [x] | 2 | EBS 볼륨 삭제 | 볼륨 목록이 비어 있음 |
| [x] | 3 | Elastic IP 릴리스 (할당했다면) | 목록이 비어 있음 |
| [ ] | 4 | 키 페어 삭제, 내 PC의 `.pem` 삭제 | 목록에 없음 |
| [x] | 5 | 보안 그룹 `codyssey-sg` 삭제 | 목록에 없음 |
| [x] | 6 | 서브넷 삭제 | 목록에 없음 |
| [x] | 7 | 라우팅 테이블 `codyssey-rt` 삭제 | 목록에 없음 |
| [x] | 8 | Internet Gateway 분리 후 삭제 | 목록에 없음 |
| [x] | 9 | VPC 삭제 | 목록에 없음 |
| [x] | 10 | NAT Gateway, ELB, RDS 없음 확인 | 각 목록이 비어 있음 |
| [x] | 11 | Billing 확인 | 예상 밖의 요금 없음 |

정리 날짜: 2026-12-30

## 증빙

EC2 종료
![](images/cleanup-ec2.png)

EBS 볼륨 없음
![](images/cleanup-volume.png)

키 페어 삭제
![](images/cleanup-keypair.png)

VPC와 서브넷, 라우팅 테이블, IGW, 보안 그룹 삭제 (남은 1개는 기본 VPC)
![](images/cleanup.png)

NAT 게이트웨이 없음 (ELB, RDS는 생성하지 않음. 목록 확인은 별도)
![](images/cleanup-nat.png)

Billing 확인 (2026-12-30 13:12, 2026년 12월): 예상 총합계 USD 0.00. 요금은 늦게 반영될 수 있음.
ELB와 RDS는 생성하지 않아 목록은 따로 확인하지 않음. 실습 사용자 권한은 EC2뿐이라 만들 수 없음.
![](images/cleanup-billing.png)
