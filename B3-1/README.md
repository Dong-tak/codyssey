# B3-1. 내가 만든 웹사이트를 인터넷에 올려 누구나 쓰게 하기

AWS에 VPC를 직접 구성하고, EC2에 Nginx를 배포해 외부에서 접속할 수 있게 만든 과제입니다.

> 실습이 끝난 뒤 모든 자원을 삭제했습니다. 아래 URL은 지금은 접속되지 않고, 스크린샷이 증빙입니다.

| 항목 | 내용 |
|---|---|
| 접속 검증 방식 | **(A) 브라우저 접속** |
| URL | `http://43.201.55.9` (삭제됨) |
| 리전 | 서울 `ap-northeast-2` |
| 실습 일자 | 2026-12-30 |
| 발표 자료 | [slides.html](slides.html) (내려받아 브라우저로 열고 ← → 로 넘기기) |

## 아키텍처

![아키텍처](docs/architecture.png)

```text
브라우저 → 인터넷 → IGW → Route Table → Public Subnet → Security Group → EC2 (Nginx)
```

## 구성

| 자원 | 이름 | 설정 |
|---|---|---|
| VPC | `codyssey-vpc` | `10.0.0.0/16` |
| Public Subnet | `codyssey-public` | `10.0.1.0/24`, `ap-northeast-2a`, 퍼블릭 IP 자동 할당 |
| Internet Gateway | `codyssey-igw` | VPC에 연결 |
| Route Table | `codyssey-rt` | `0.0.0.0/0 → codyssey-igw` |
| Security Group | `codyssey-sg` | 22: 내 IP(`/32`)만, 80: `0.0.0.0/0` |
| EC2 | `codyssey-web` | Ubuntu 26.04, `t3.micro`, EBS 8GiB |
| IAM 사용자 | `codyssey-user` | EC2/VPC 권한만, 서울 리전 제한 |

## 진행 순서

1. **계정 준비:** 루트 MFA, 월 5 USD 예산 알림, IAM 정책과 사용자 생성
2. **네트워크:** VPC → 서브넷 → IGW → 라우팅 테이블 → 보안 그룹
3. **서버:** EC2 생성 → SSH 접속 → Nginx 설치
4. **검증:** 서버 안(`localhost`)과 밖(브라우저)에서 접속
5. **트러블슈팅:** 80번 규칙을 지워 시간 초과를 재현하고 복구
6. **정리:** 모든 자원 삭제 후 청구서 확인

```bash
ssh -i ~/.ssh/<키>.pem ubuntu@<퍼블릭IP>
curl -I https://example.com
sudo apt update && sudo apt install -y nginx
echo "Hello Cloud" | sudo tee /var/www/html/index.html
curl -i http://localhost
```

## 접근 제어와 최소 권한

| | Security Group | IAM |
|---|---|---|
| 정하는 것 | 어느 IP가 서버의 어느 포트로 들어오는가 | 누가 AWS에서 무엇을 할 수 있는가 |
| 적용 대상 | EC2 | 사용자 |

- IAM 정책: [docs/iam-policy.json](docs/iam-policy.json). `AdministratorAccess`는 부여하지 않았고 S3, RDS 권한도 없습니다.
- 로그인 암호 변경용 AWS 관리형 정책 `IAMUserChangePassword`가 함께 붙어 있습니다.
- 루트 계정은 계정 준비와 청구서 확인에만 썼고, 인프라는 모두 IAM 사용자로 만들었습니다.

## 검증 결과

**외부 브라우저 접속**

![외부 접속](docs/images/access.png)

<details>
<summary>그 밖의 증빙 (IAM, 네트워크, 보안 그룹, Nginx, 아웃바운드)</summary>

![IAM 사용자](docs/images/iam.png)
![VPC 리소스 맵](docs/images/vpc.png)
![보안 그룹](docs/images/sg.png)
![Nginx와 localhost 200](docs/images/nginx.png)
![아웃바운드 통신](docs/images/outbound.png)

</details>

## 제출물

| 제출물 | 위치 |
|---|---|
| 아키텍처 다이어그램 | [docs/architecture.png](docs/architecture.png) |
| 외부 접속 증빙 | 이 문서 |
| 트러블슈팅 보고서 | [docs/troubleshooting.md](docs/troubleshooting.md) |
| 리소스 정리 체크리스트 | [docs/cleanup-checklist.md](docs/cleanup-checklist.md) |

스크린샷의 북마크 줄과 개인 IP는 가렸습니다. 보너스 과제(HTTPS, Docker)는 하지 않았습니다.
