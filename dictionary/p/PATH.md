```
리눅스에서 PATH는 터미널에 명령어를 입력했을 때 실행 파일을 찾을 디렉터리 목록을 콜론(:)으로 이어 붙인 환경 변수예요.
/usr/bin/ls처럼 전체 경로를 매번 적지 않고 ls만 쳐도 실행되는 이유가 바로 이 변수 덕분입니다.
[1] (https://bloofer.net/53/), [2] (https://daleseo.com/path-variable/),
[3] (https://wiki.kreonet.net/linux-guide/path-51119440.html), [4] (https://jacking75.github.io/OS_linux_path/)
```

어떻게 동작하나요?

• 왼쪽에서 오른쪽으로 검색: 여러 경로가 있으면 앞쪽 디렉터리부터 차례로 실행 파일을 찾고, 먼저 걸리는 걸 실행합니다.
• 대표 경로: /bin, /usr/bin 같은 기본 명령어 경로와 /usr/local/bin, $HOME/.local/bin 같은 사용자·추가 도구 경로가 주로 들어갑니다. [1] (https://daleseo.com/path-variable/), [2] (https://jacking75.github.io/OS_linux_path/)

확인하기

bash
echo $PATH        # 현재 경로 목록 확인
which ls          # 실제로 어떤 실행 파일이 선택되는지 확인
코드를 사용할 때는 주의가 필요합니다.

추가·수정하기

• 현재 터미널에만 적용 (임시):bash
export PATH="$HOME/bin:$PATH"        # 앞에 두면 우선순위 높음
export PATH="$PATH:$HOME/my_tools/bin" # 뒤에 두면 기존 경로보다 늦게 검색
코드를 사용할 때는 주의가 필요합니다.
• 영구 적용 (Bash 기준): ~/.bashrc 끝에 위 export 줄을 넣고 저장한 뒤 source ~/.bashrc로 반영합니다. 자세한 설정 흐름은 PATH 환경 변수 완벽 이해하기나 리눅스 PATH 환경변수, 셸(Shell) & ~/.bashrc에서도 참고할 수 있어요. [1] (https://m.blog.naver.com/songsite123/223907961137), [2] (https://wikidocs.net/355832), [3] (https://daleseo.com/path-variable/)

주의할 점

• export PATH=/새경로처럼 $PATH를 빼면 기존 경로가 통째로 덮어써져서 ls 같은 기본 명령어조차 안 될 수 있어요.
• 출처가 불분명하거나 누구나 쓸 수 있는 폴더는 넣지 않는 편이 안전합니다. [1] (https://wikidocs.net/355832), [2] (https://wiki.kreonet.net/linux-guide/path-51119440.html), [3] (https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=occidere&logNo=220821140420)
추가하려는 도구나 디렉터리 경로를 알려주시면, 기존 명령과의 충돌을 피하는 우선순위 배치와 셸 설정 파일 위치까지 맞춰서 정리해 드릴게요.
