```
리눅스에서 info는 GNU 프로젝트에서 제공하는 하이퍼텍스트 기반 상세 매뉴얼 뷰어로, 
man보다 긴 설명이나 노드(node) 간 이동이 필요한 문서를 볼 때 씁니다. 
[1] (https://wikidocs.net/212001), [2] (https://kurukurucoding.tistory.com/91), [3] (https://www.youtube.com/watch?v=gp_Tn5by7JA)
```

# 기본 실행

```bash
info              # 전체 문서 디렉터리(목차) 열기
info ls           # ls 명령어의 info 문서 열기
info coreutils    # coreutils 패키지 메뉴 열기
```

# 주요 옵션
```
• -f 파일명 / --file=파일명: 특정 info 파일 지정
• -n 노드명 / --node=노드명: 지정한 노드부터 열기
• -o 파일명 / --output=파일명: 화면 대신 파일로 출력 저장
• --vi-keys: vi 스타일 키 바인딩 사용 [1] (https://itwiki.kr/w/%EB%A6%AC%EB%88%85%EC%8A%A4_info)
```
# 화면 안에서의 조작 키
```
• 이동/스크롤: Space / PgDn (다음 페이지), Backspace / PgUp (이전 페이지), 방향키
• 링크 따라가기: Tab으로 이동 후 Enter (* 표시가 하이퍼링크)
• 노드 이동: n (다음 노드), p (이전 노드), u (상위 노드), [ / ] (전·후 노드)
• 검색/도움말/종료: / (검색), ? 또는 h (도움말/튜토리얼), q (종료) [1] (https://wikidocs.net/212001), 
[2] (https://www.youtube.com/watch?v=gp_Tn5by7JA)
자세한 구조와 예시는 리눅스 명령어 info 정리나 리눅스 커맨드라인 info 문서에서 함께 확인할 수 있고, 
배포판에 따라 기본 설치가 안 된 경우도 있습니다. [1] (https://wikidocs.net/212001), 
[2] (https://kurukurucoding.tistory.com/91), [3] (https://www.youtube.com/watch?v=gp_Tn5by7JA)
특정 명령어(tar, gcc, coreutils 등)의 문서 위치 찾기나 파일로 추출하는 방법이 필요하면 알려주세요. 바로 쓸 수 있는 명령어로 정리해 드릴게요.
```
