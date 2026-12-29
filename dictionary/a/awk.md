```
리눅스에서 awk는 텍스트 파일이나 명령어 출력을 행(레코드)과 열(필드) 단위로 읽어서 
필터링·가공·출력하는 명령어이자 스크립트 언어예요. 
이름은 개발자 세 명(Alfred Aho, Peter Weinberger, Brian Kernighan 중 Aho, Weinberger, Kernighan)의 
성에서 따왔습니다. 더 자세한 문법과 예시는 리눅스 awk 명령어 사용법이나 AWK 명령어 문법 총정리에서 확인할 수 있어요. 
[1] (https://recipes4dev.tistory.com/171), [2] (https://inpa.tistory.com/entry/LINUX-%F0%9F%93%9A-awk-%EB%AA%85%EB%A0%B9%EC%96%B4-%EB%AC%B8%EB%B2%95-%EB%A7%88%EC%8A%A4%ED%84%B0-%F0%9F%92%AF-%EC%B4%9D%EC%A0%95%EB%A6%AC), 
[3] (https://wikidocs.net/blog/@yulian/4869/), [4] (https://blog.naver.com/auken/223788933894?viewType=pc)
```
# 기본 구조와 핵심 개념

```bash
awk [옵션] '패턴 { 동작 }' 파일명
```
```
• 패턴(pattern): 어떤 줄을 처리할지 정하는 조건이에요. 비워 두면 모든 줄을 대상으로 합니다.
• 동작(action): 조건에 맞은 줄에 대해 실행할 출력·계산·제어 코드예요.
• 필드 변수: 한 줄 전체는 $0, 구분자(기본은 공백)로 나뉜 각 열은 $1, $2, …로 참조합니다. 
[1] (https://www.incodom.kr/Linux/%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4/awk), 
[2] (https://wiseworld.tistory.com/entry/%EB%A6%AC%EB%88%85%EC%8A%A4-awk-%EB%AA%85%EB%A0%B9%EC%96%B4%EC%9D%98-%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-%EC%82%AC%EC%9A%A9%EB%B0%A9%EB%B2%95), 
[3] (https://recipes4dev.tistory.com/171), [4] (https://blog.naver.com/auken/223788933894?viewType=pc)
```
# 자주 쓰는 옵션·변수
```
• -F 구분자: 열을 나누는 기준 문자 변경(예: -F:는 콜론 기준)
• -f 파일: 작성해 둔 .awk 스크립트 실행
• BEGIN / END: 입력 처리 전 한 번 실행 / 모든 줄 처리 후 한 번 실행
• NR / NF: 현재 줄 번호 / 현재 줄의 필드 개수($NF는 마지막 필드) [1] (https://learnix.kr/command/awk), 
[2] (https://recipes4dev.tistory.com/171), [3] (https://www.incodom.kr/Linux/%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4/awk)
```
# 실전 예시
```
• 특정 열만 뽑기: ls -al | awk '{ print $9 }' (9번째 열 출력)
• 구분자 바꿔서 계정명만 보기: awk -F: '{ print $1 }' /etc/passwd
• 조건 필터링: df | awk '$2 > 10000' (2번째 열이 10000 초과인 줄)
• 합계 내기: awk '{ sum += $3 } END { print sum }' data.txt [1] (https://learnix.kr/command/awk), 
[2] (https://recipes4dev.tistory.com/171), [3] (https://www.incodom.kr/Linux/%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4/awk)
참고로 단순 치환이나 삭제 위주라면 sed가 더 직관적이고, 열 계산·집계·포맷 출력이 섞이면 awk가 편해요. 
[1] (https://wikidocs.net/232520), [2] (https://recipes4dev.tistory.com/171)
원하시는 로그·출력 예시나 뽑고 싶은 열/조건을 알려주시면 바로 쓸 수 있는 한 줄 명령어로 만들어 드릴게요.
```
