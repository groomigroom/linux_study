리눅스에서 whatis는 지정한 명령어나 키워드의 매뉴얼 페이지에서 한 줄짜리 요약 설명만 빠르게 뽑아 보여주는 명령어예요. LabEx Linux Journey whatis 가이드에서 기본 흐름을 확인할 수 있고, 세부 옵션은 Arch manual pages의 whatis(1)에 정리되어 있습니다. [1] (https://man.archlinux.org/man/whatis.1.ko), [2] (https://labex.io/ko/lesson/whatis-command), [3] (https://maru-daily.tistory.com/34)

기본 사용법

bash
whatis <명령어 또는 키워드>
코드를 사용할 때는 주의가 필요합니다.
예시:
bash
whatis ls
# ls (1) - list directory contents
코드를 사용할 때는 주의가 필요합니다.
여러 개를 한꺼번에 조회할 수도 있어요.
bash
whatis ls cat grep
코드를 사용할 때는 주의가 필요합니다.
괄호 안 숫자(1, 5, 8 등)는 매뉴얼 섹션 번호를 뜻하고, man -f <명령어>와 같은 역할을 해요. [1] (https://kurukurucoding.tistory.com/87), [2] (https://labex.io/ko/lesson/whatis-command)

자주 쓰는 옵션

• -w: 와일드카드 패턴으로 검색 (특수문자가 셸에 해석되지 않게 따옴표로 감싸는 게 안전)bash
whatis -w "mk*"
코드를 사용할 때는 주의가 필요합니다.
• -r: 정규 표현식으로 검색bash
whatis -r "^git-"
코드를 사용할 때는 주의가 필요합니다.
• -s <목록>: 특정 매뉴얼 섹션만 지정해 검색bash
whatis -s 1,8 mount
코드를 사용할 때는 주의가 필요합니다.
• -l: 결과를 긴 목록 형태로 출력 [1] (https://man.archlinux.org/man/whatis.1.ko), [2] (https://www.youtube.com/shorts/t_Mu9v0ak0A)

결과가 안 나올 때 & 연관 명령어

• nothing appropriate가 뜨는 경우: 매뉴얼 색인 DB가 비어 있거나 최신 상태가 아닐 수 있어요. 환경에 따라 sudo mandb로 DB를 갱신해 보세요. (웹 기반 미니 터미널 환경처럼 man DB가 빠져 있으면 아예 동작하지 않을 수도 있어요.) [1] (https://www.networkworld.com/video/663082/how-to-use-the-whatis-command.html), [2] (https://man.archlinux.org/man/whatis.1.ko), [3] (https://www.youtube.com/shorts/t_Mu9v0ak0A)
• 더 깊은 정보가 필요할 때:
	• 옵션·예제 전체: man <명령어> 또는 <명령어> --help
	• 설명 문구로 역검색: apropos <키워드>
	• 실행 파일 경로 확인: which <명령어> [1] (https://jjluveeecom.tistory.com/3), [2] (https://labex.io/ko/lesson/whatis-command)
어떤 환경(일반 리눅스 배포판, WSL, Termux, 웹 터미널 등)에서 쓰시는지 알려주시면 DB 갱신 방법이나 대체 명령어까지 맞춰서 안내해 드릴게요.
