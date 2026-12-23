```
Rocky Linux에서 cat은 concatenate(연결하다)에서 온 명령어로, 
파일 내용을 터미널에 출력하거나 여러 파일을 이어 붙일 때 쓰는 기본 명령어예요. 
[1] (https://www.incodom.kr/Linux/%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4/cat), 
[2] (https://samso.tistory.com/entry/Linux-cat-%EB%AA%85%EB%A0%B9%EC%96%B4)
자세한 사용법과 옵션은 리눅스 cat 명령어 사용법 가이드나 Linux cat으로 파일 다루기 정리에서도 함께 확인할 수 있어요. 
[1] (https://recipes4dev.tistory.com/177), [2] (https://roroppwanote.tistory.com/entry/linux-cat-command-guide)
```

# 자주 쓰는 활용법
```
• 파일 내용 보기: cat 파일명 — 짧은 텍스트나 설정 파일을 바로 출력
• 여러 파일 합치기: cat a.txt b.txt > 합친파일.txt — 순서대로 이어 붙여 새 파일 생성(기존 파일명이면 덮어씀)
• 내용 덧붙이기: cat 추가.txt >> 기존.txt — 기존 파일 끝에 내용 추가
• 새 파일 만들기: cat > 새파일.txt — 내용 입력 후 Ctrl + D로 저장 
[1] (https://www.incodom.kr/Linux/%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4/cat), [2] (https://recipes4dev.tistory.com/177), [3] (https://roroppwanote.tistory.com/entry/linux-cat-command-guide)
```
# 자주 쓰는 옵션
```
• -n: 빈 줄을 포함한 모든 줄에 줄 번호 표시
• -b: 내용이 있는 줄에만 줄 번호 표시
• -s: 연속된 빈 줄을 한 줄로 축약
• -A: 탭·줄바꿈 등 숨김/제어 문자까지 함께 표시 
[1] (https://namu.wiki/w/cat(UNIX)), [2] (https://rhrhth23.tistory.com/23), [3] (https://www.incodom.kr/Linux/%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4/cat)
긴 파일은 cat 파일명 | less처럼 파이프로 넘겨 보는 편이 편해요. 
[1] (https://coding-factory.tistory.com/803), [2] (https://www.incodom.kr/Linux/%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4/cat)
원하는 목적에 맞게 더 알려드릴 수 있어요:
• 실습용 예문 (로그 합치기, 설정 파일 확인 등)
• less/head/tail과의 차이
• 오류 상황 (권한 거부, 파일 없음 등)
```
