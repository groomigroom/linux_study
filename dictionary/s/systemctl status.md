```
systemctl status는 리눅스(systemd 기반 환경, 예: Rocky Linux 등)에서 특정 서비스(유닛)의 
현재 실행 상태, 부팅 자동 시작 여부, 리소스 사용량, 최근 로그 요약을 한 번에 확인하는 명령어입니다.
[1] (https://note.com/superasystem/n/n35ec8829ec1a?hl=ko),
[2] (https://codingdog.tistory.com/entry/systemctl-status-%EC%84%9C%EB%B9%84%EC%8A%A4%EC%9D%98-%EC%83%81%ED%83%9C%EB%A5%BC-%EB%B3%B8%EB%8B%A4),
[3] (https://learnix.kr/command/systemctl), [4] (https://joey0203.tistory.com/414), [5] (https://itwiki.kr/w/%EB%A6%AC%EB%88%85%EC%8A%A4_systemctl)
• systemctl: systemd 시스템 및 서비스 매니저를 제어하는 명령어
• status: 지정한 서비스나 PID의 상태를 조회하는 하위 명령
[1] (https://daebong-monk.tistory.com/entry/systemctl-status%EC%97%90%EC%84%9C%EC%9D%98-%EC%9D%98%EB%AC%B8%EC%A0%90), 
[2] (https://codingdog.tistory.com/entry/systemctl-status-%EC%84%9C%EB%B9%84%EC%8A%A4%EC%9D%98-%EC%83%81%ED%83%9C%EB%A5%BC-%EB%B3%B8%EB%8B%A4), [3] (https://learnix.kr/command/systemctl), [4] (https://itwiki.kr/w/%EB%A6%AC%EB%88%85%EC%8A%A4_systemctl)
더 자세한 설명과 예시는 systemctl 명령어 사용법이나 systemctl status 명령어 정리에서 확인할 수 있습니다.
[1] (https://codingdog.tistory.com/entry/systemctl-status-%EC%84%9C%EB%B9%84%EC%8A%A4%EC%9D%98-%EC%83%81%ED%83%9C%EB%A5%BC-%EB%B3%B8%EB%8B%A4), [2] (https://learnix.kr/command/systemctl)
```
# 주요 출력 항목 읽는 법
```
• Loaded: 유닛 파일 로드 여부와 enabled(부팅 시 자동 시작) / disabled 상태
• Active: 현재 동작 상태(active (running), inactive (dead), failed 등)와 실행 경과 시간
• Main PID: 서비스의 핵심 프로세스 ID
• Tasks / Memory / CPU / CGroup: 스레드 수, 메모리·CPU 사용량, 제어 그룹 트리
• 하단 로그: 실패 원인이나 종료 코드(status=1/FAILURE 등)를 볼 때 가장 먼저 확인하는 최근 로그 
[1] (https://note.com/superasystem/n/n35ec8829ec1a?hl=ko), [2] (https://daebong-monk.tistory.com/entry/systemctl-status%EC%97%90%EC%84%9C%EC%9D%98-%EC%9D%98%EB%AC%B8%EC%A0%90), [3] (https://learnix.kr/command/systemctl), [4] (https://joey0203.tistory.com/414)
```
# 자주 쓰는 예시
```
• systemctl status sshd — SSH 데몬 상태 확인
• systemctl status httpd --no-pager — 페이지 넘김 없이 한 번에 출력
• systemctl status 1234 — 특정 PID가 속한 서비스 조회
• systemctl status httpd sshd — 여러 서비스 상태 동시 확인
[1] (https://codingdog.tistory.com/entry/systemctl-status-%EC%84%9C%EB%B9%84%EC%8A%A4%EC%9D%98-%EC%83%81%ED%83%9C%EB%A5%BC-%EB%B3%B8%EB%8B%A4),
[2] (https://daebong-monk.tistory.com/entry/systemctl-status%EC%97%90%EC%84%9C%EC%9D%98-%EC%9D%98%EB%AC%B8%EC%A0%90), [3] (https://learnix.kr/command/systemctl)
확인하려는 서비스 이름이나 터미널에 찍힌 출력/에러 메시지를 알려주시면, 어떤 항목이 문제인지 바로 짚어드릴게요.
```
