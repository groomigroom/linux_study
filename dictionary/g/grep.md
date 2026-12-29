```
리눅스에서 grep은 파일이나 명령어 출력에서 지정한 문자열이나 정규 
표현식 패턴이 포함된 줄을 찾아 화면에 출력하는 검색 명령어예요. 
원래 Global Regular Expression Print(g/re/p)에서 유래했습니다. 
[1] (https://recipes4dev.tistory.com/157), [2] (https://learnix.kr/command/grep), 
[3] (https://www.servermon.kr/board/board.html?code=servermon_board2&type=v&num1=999657&num2=00000&srsltid=AY6E961qa3EcOWd1zUXRn3npFtw0cqhnf_yhepb9wjGHNFjg-9Dtntq6), 
[4] (https://m.blog.naver.com/spahqhdl/222030133131), [5] (https://note.com/tekada/n/ne61ed74f89b5?hl=ko)
```
# 기본 구조

```bash
grep [옵션] [패턴] [대상파일]
```
# 자주 쓰는 옵션
```
• -i: 대소문자를 구분하지 않고 검색
• -n: 찾은 줄의 행 번호를 함께 표시
• -r: 하위 디렉터리까지 재귀적으로 검색
• -v: 패턴과 일치하지 않는 줄만 출력
• -c: 일치하는 줄의 개수만 출력
• -l: 패턴이 포함된 파일 이름만 출력 
[1] (https://wikidocs.net/389003), [2] (https://recipes4dev.tistory.com/157), [3] (https://m.blog.naver.com/spahqhdl/222030133131)
```
# 자주 쓰는 예시
```
• 파일에서 특정 단어 찾기: grep "ERROR" server.log
• 대소문자 무시하고 하위 폴더까지 찾기: grep -ir "rocky" .
• 다른 명령어 결과 걸러내기(파이프 활용): ps aux | grep sshd 
[1] (https://labex.io/ko/tutorials/linux-linux-grep-command-pattern-searching-219192), [2] (https://namu.wiki/w/grep), [3] (https://m.blog.naver.com/enfflghd12/220648286567), [4] (https://wikidocs.net/389003)
자세한 예시는 리눅스 grep 명령어 사용법이나 grep 명령어 정리에서 더 확인할 수 있어요. 
[1] (https://recipes4dev.tistory.com/157), [2] (https://wikidocs.net/389003)
원하시는 검색 상황(로그 파일 분석, 설정값 찾기, 프로세스 필터링 등)이나 정규식 조건을 알려주시면 바로 쓸 수 있는 grep 명령어를 만들어 드릴게요.
```
