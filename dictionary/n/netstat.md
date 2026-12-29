```
리눅스에서 netstat(Network Statistics)는 현재 시스템의 네트워크 연결 상태, 열린 포트, 
라우팅 테이블, 인터페이스 트래픽 통계를 보여주는 명령어예요. 쉽게 말해 "지금 이 리눅스가 
누구랑 어떤 포트로 연결돼 있고, 어떤 프로그램이 포트를 잡고 있는지"를 들여다보는 도구입니다. 
[1] (https://wikidocs.net/388999), [2] (https://ko.wikipedia.org/wiki/Netstat), 
[3] (https://blog.voidmainvoid.net/201), 
[4] (https://becomekw.tistory.com/entry/Linux-%EB%A6%AC%EB%88%85%EC%8A%A4-netstat-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%9A%A9%EB%B2%95-%EC%A0%95%EB%A6%AC-%EB%B0%8F-%EC%9E%90%EC%A3%BC-%EC%93%B0%EC%9D%B4%EB%8A%94-%EC%98%B5%EC%85%98-%EC%A0%95%EB%A6%AC)
```
# 자주 쓰는 조합과 의미
```
• netstat -tulnp (또는 -antp): TCP/UDP 소켓 중 대기(LISTEN) 중인 포트와 그걸 점유한 프로세스(PID/이름)를 한눈에 확인
	• -t / -u: TCP / UDP
	• -l: 접속 대기(LISTEN) 상태만
	• -n: 도메인·서비스명 대신 IP와 포트 번호를 숫자로 바로 출력
	• -p: 프로세스 ID와 프로그램명 표시 [1] (https://change-words.tistory.com/entry/netstat-meaning), 
	[2] (https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=pxkey&logNo=221276188823),
	[3] (https://translate.google.com/translate?u=https://www.quora.com/What-is-the-purpose-of-the-netstat-t-command-in-Linux&hl=ko&sl=en&tl=ko&client=sge),
	[4] (https://wikidocs.net/388999), 
	[5] (https://becomekw.tistory.com/entry/Linux-%EB%A6%AC%EB%88%85%EC%8A%A4-netstat-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%9A%A9%EB%B2%95-%EC%A0%95%EB%A6%AC-%EB%B0%8F-%EC%9E%90%EC%A3%BC-%EC%93%B0%EC%9D%B4%EB%8A%94-%EC%98%B5%EC%85%98-%EC%A0%95%EB%A6%AC)
• netstat -rn: 라우팅 테이블을 숫자로 출력 
[1] (https://www.reddit.com/r/SysAdminBlogs/comments/1j9mgee/linux_netstat_command_explained_monitor/?tl=ko),
[2] (https://becomekw.tistory.com/entry/Linux-%EB%A6%AC%EB%88%85%EC%8A%A4-netstat-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%9A%A9%EB%B2%95-%EC%A0%95%EB%A6%AC-%EB%B0%8F-%EC%9E%90%EC%A3%BC-%EC%93%B0%EC%9D%B4%EB%8A%94-%EC%98%B5%EC%85%98-%EC%A0%95%EB%A6%AC)
• netstat -i: 네트워크 인터페이스별 송수신 패킷·오류 통계 
[1] (https://www.servermon.kr/board/board.html?code=servermon_board2&type=v&num1=999825&num2=00000), 
[2] (https://becomekw.tistory.com/entry/Linux-%EB%A6%AC%EB%88%85%EC%8A%A4-netstat-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%9A%A9%EB%B2%95-%EC%A0%95%EB%A6%AC-%EB%B0%8F-%EC%9E%90%EC%A3%BC-%EC%93%B0%EC%9D%B4%EB%8A%94-%EC%98%B5%EC%85%98-%EC%A0%95%EB%A6%AC)
```
# 출력에서 꼭 보는 상태(State)
```
• LISTEN: 접속 요청을 기다리는 중(예: 웹/DB/SSH 서버 포트)
• ESTABLISHED: 연결이 완료돼 실제 데이터를 주고받는 중
• TIME_WAIT: 연결 종료 후 잔여 패킷 정리를 위해 잠시 소켓을 열어둔 상태 
[1] (https://cafe24.zendesk.com/hc/ko/articles/9801441063449-LINUX-netstat-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%83%81%EC%84%B8-%EC%84%A4%EB%AA%85), 
[2] (https://support.mcloudoc.com/portal/ko/kb/articles/netstat-%EC%84%9C%EB%B2%84-%EA%B4%80%EC%A0%9C-%EB%A1%9C%EA%B7%B8-%ED%95%AD%EB%AA%A9-%EB%B0%8F-%EB%B9%84%EC%A0%95%EC%83%81-%ED%8C%90%EB%8B%A8-%EA%B8%B0%EC%A4%80), [3] (https://blog.voidmainvoid.net/201), [4] (https://www.reddit.com/r/SysAdminBlogs/comments/1j9mgee/linux_netstat_command_explained_monitor/?tl=ko)
```
# 요즘 리눅스에서의 위치와 대체 명령어
```
netstat은 오래된 net-tools 패키지에 속해 있어 최신 배포판에서는 기본 설치가 안 된 경우가 많고, 보통 iproute2의 ss 명령어(ss -tulnp)로 대체해 씁니다. 
더 자세한 항목별 해석은 카페24 LINUX netstat 명령어 상세 설명이나 netstat 명령어 사용법 정리에서 확인할 수 있어요.
[1] (https://ko.wikipedia.org/wiki/Netstat), [2] (https://cafe24.zendesk.com/hc/ko/articles/9801441063449-LINUX-netstat-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%83%81%EC%84%B8-%EC%84%A4%EB%AA%85), [3] (https://becomekw.tistory.com/entry/Linux-%EB%A6%AC%EB%88%85%EC%8A%A4-netstat-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%9A%A9%EB%B2%95-%EC%A0%95%EB%A6%AC-%EB%B0%8F-%EC%9E%90%EC%A3%BC-%EC%93%B0%EC%9D%B4%EB%8A%94-%EC%98%B5%EC%85%98-%EC%A0%95%EB%A6%AC)
확인하려는 목적(예: 특정 포트 충돌 점검, 외부 접속 여부 확인, command not found 해결)이나 배포판을 알려주시면 바로 쓸 수 있는 실행 명령어와 해석을 정리해 드릴게요.
```
-------------
-------------
-------------
# 예시 1
```
sudo netstat -tplan | grep 80
```
#### 🔍 80번 포트 점유 상태 확인
`netstat` 명령으로 어떤 프로세스가 80번 포트를 사용하고 있는지 확인합니다.

- **`sudo`**: 모든 네트워크 정보를 보기 위해 관리자 권한 사용
- **`netstat -tplan`**: TCP 포트(-t), 리스닝 상태(-l), 프로그램 이름(-p), 숫자 주소(-n) 표시
- **`| grep 80`**: 출력 결과에서 '80'이 포함된 줄만 필터링

> 💡 출력 결과에서 `nginx`가 80번 포트를 사용(LISTEN)하고 있음을 확인할 수 있습니다.
