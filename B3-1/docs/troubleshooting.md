# 트러블슈팅 보고서

2026-12-30, EC2 `codyssey-web`(43.201.55.9)에서 재현했습니다.

## 1. 외부에서 웹페이지 접속 시간 초과 (재현)

재현 방법: 보안 그룹의 80번 인바운드 규칙을 삭제하고 브라우저로 접속합니다.

| 항목 | 내용 |
|---|---|
| 증상 | 80번 규칙 삭제 후 브라우저에서 "This site can’t be reached / took too long to respond (`ERR_TIMED_OUT`)" |
| 원인 가설 | 보안 그룹에 80번 인바운드 규칙이 없어 요청이 EC2에 도달하지 못한다. |
| 검증 방법 | ① 서버에서 `curl -i http://localhost` ② 보안 그룹 인바운드 확인 ③ `sudo tail -n 20 /var/log/nginx/access.log`에 외부 요청이 있는지 확인 |
| 검증 결과 | ① 서버 내부 `curl`은 `200 OK`, Nginx 실행 중 ② 인바운드에 22번만 남아 있음 ③ 차단 중에는 `access.log`에 내부(`::1`) 요청만 있고 외부 요청 기록 없음 → 요청이 서버에 닿기 전에 차단됨 |
| 조치 내용 | 80/tcp, 소스 0.0.0.0/0 인바운드 규칙 추가 |
| 결과 | 규칙 추가 후 브라우저에 `Hello Cloud`가 다시 표시됨 |
| 재발 방지 | 배포 체크리스트에 "80번 인바운드 확인" 추가, 접속이 안 되면 퍼블릭 IP → Route Table → 보안 그룹 → Nginx 순서로 확인 |

### 화면

증상: 브라우저 시간 초과
![](images/trouble-error.png)

검증: 같은 시각 서버 내부는 200
![](images/trouble-server.png)

결과: 규칙 추가 후 정상
![](images/trouble-fixed.png)
