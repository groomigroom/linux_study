터미널에서 ssh 명령어는 다른 컴퓨터(원격 서버, VM, 클라우드 인스턴스 등)에 암호화된
통로로 접속해 명령을 실행하는 클라이언트 명령어입니다. SSH(Secure Shell) 프로토콜을 사용하며,
보통 TCP 22번 포트로 연결합니다. [1] (https://daleseo.com/ssh/), [2] (https://wiki.snubayes.org/server/linux/ssh), [3] (https://wikidocs.net/355826), [4] (https://www.gpters.org/news/post/meaning-ssh-remote-access)
터미널이 '명령을 입력하는 창'이라면, ssh는 그 창을 타고 내 앞에 없는 컴퓨터의 셸(shell)에 들어가 작업하게 해 주는 연결 도구입니다. 자세한 원리는 SSH란 무엇인가: 원격 접속과 공개 키 인증의 원리에서 확인할 수 있습니다. [1] (https://wiki.snubayes.org/server/linux/ssh), [2] (https://daleseo.com/ssh/), [3] (https://www.gpters.org/news/post/meaning-ssh-remote-access)

기본 사용법

• 기본 접속: ssh 사용자명@호스트주소 (예: ssh ubuntu@192.168.0.10)
• 포트 지정 접속: ssh -p 2222 사용자명@호스트주소
• 단일 명령만 실행: ssh 사용자명@호스트주소 "uname -a"
• 접속 종료: exit [1] (https://www.youtube.com/watch?v=jITxy0R_21g), [2] (https://learn.microsoft.com/ko-kr/windows-hardware/manufacture/desktop/factoryos/connect-using-ssh?view=windows-11), [3] (https://wikidocs.net/355826), [4] (https://daleseo.com/ssh/), [5] (https://wiki.snubayes.org/server/linux/ssh)

자주 쓰는 옵션과 역할

• -i <개인키경로>: 비밀번호 대신 공개키 인증에 쓸 개인키 파일을 지정합니다.
• -L / -R / -D: 포트 포워딩이나 SSH 터널링으로 다른 서비스 트래픽을 안전하게 전달합니다.
• 연관 도구: 파일 복사용 scp·rsync, 키 생성용 ssh-keygen, 접속 별칭용 ~/.ssh/config와 함께 쓰이고, Git 원격 저장소 통신에도 활용됩니다. [1] (https://namu.wiki/w/Secure%20Shell), [2] (https://daleseo.com/ssh/), [3] (https://www.reddit.com/r/learnprogramming/comments/1lr71qp/can_someone_please_explain_ssh_to_me/?tl=ko), [4] (https://wikidocs.net/355826), [5] (https://m.blog.naver.com/apple8718/222040699352)

연결할 때 알아둘 점

• 클라이언트 vs 서버: 내 터미널에서 치는 ssh는 클라이언트이고, 받는 쪽에서는 데몬(sshd)이 떠 있어야 합니다.
• 최초 접속 확인: 처음 연결하는 호스트면 지문(호스트 키) 확인 메시지가 뜨며, yes를 입력하면 ~/.ssh/known_hosts 계열에 기록됩니다. [1] (https://daleseo.com/ssh/), [2] (https://wlsvud84.tistory.com/entry/%EB%A6%AC%EB%88%85%EC%8A%A4-ssh-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%9A%A9%EB%B2%95-%EC%9B%90%EA%B2%A9-%EC%A0%91%EC%86%8D-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9Ccentos7), [3] (https://www.youtube.com/watch?v=jITxy0R_21g)
지금 접속하려는 대상(VM, AWS/클라우드 서버, 공유기 뒤 PC 등)과 마주친 증상이나 목적을 알려주시면, 그 환경에 맞는 접속 명령어나 오류 해결 순서를 바로 정리해 드릴게요.
