```
user@webterm:~$
which ls
/usr/bin/ls
```

```
정리하기 ---------------------------

which는 PATH 환경 변수에 등록된 디렉토리를 순서대로 뒤져서 특정 명령어가 실제로 어디서 실행되는지(첫 번째 실행 파일 경로) 찾아주는 명령어입니다. 
[1] (https://wikidocs.net/389003), [2] (https://labex.io/ko/tutorials/linux-linux-which-command-command-locating-215210)

기본 사용법

bash
which 명령어 [명령어2 ...]
코드를 사용할 때는 주의가 필요합니다.
• 예: which python → /usr/local/bin/python (시스템/가상환경에 따라 다름)
• 예: which docker gcc → 여러 명령어 경로를 한 번에 확인 [1] (https://faq.hostway.co.kr/Linux_ETC/1583?sort_index=readed_count&listStyle=list&m=0&page=9), 
[2] (https://labex.io/ko/tutorials/linux-linux-which-command-command-locating-215210)

자주 쓰는 옵션

• -a: PATH 전체에서 일치하는 실행 파일 경로를 모두 출력합니다. (예: which -a python으로 여러 버전/경로 겹침 확인) [1] (https://webdir.tistory.com/158)

같이 알아두면 좋은 비교

• whereis: 실행 파일(바이너리)뿐 아니라 매뉴얼(man), 소스 경로까지 함께 찾습니다.
• type: 셸 내장 명령어(cd 등), 별칭(alias, ll 등), 함수, 외부 실행 파일 중 무엇인지 구분해서 보여줍니다. which는 별칭이나 내장 명령어를 제대로 못 잡는 경우가 있습니다. 
[1] (https://m.blog.naver.com/jooeun0502/221869461356), [2] (https://www.youtube.com/watch?v=BUruGXN5_Sc&t=180), 
[3] (https://webdir.tistory.com/158), [4] (https://www.youtube.com/watch?v=jf-Ut6YPlmk&vl=ko&t=83), [5] (https://withcoding.com/96), [6] (https://m.blog.naver.com/jeong57281/221281481090)
더 자세한 예시는 리눅스 which 명령어 사용법(LainyZine)에서 확인할 수 있습니다. 
[1] (https://www.lainyzine.com/ko/article/linux-which-command-printing-directory-of-executable-command/)
특정 명령어의 경로 충돌 확인이나 별칭(alias) 점검이 목적이라면 확인하려는 명령어 이름을 알려주세요. 실제 터미널 출력과 함께 원인 파악을 도와드릴게요.
```
