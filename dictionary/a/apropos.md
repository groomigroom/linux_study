```
apropos는 리눅스 매뉴얼(man) 페이지의 요약 설명에서 키워드를 검색해 관련 명령어나 문서를 찾아 주는 명령어(man -k와 동일)로, 
apropos 키워드처럼 입력해 사용합니다. 더 자세한 옵션과 활용법은 리눅스 apropos 명령어 완벽 정복에서 확인할 수 있습니다. 
[1] (https://www.infracody.com/2025/06/apropos.html), [2] (https://kurukurucoding.tistory.com/88), [3] (https://103.124.100.92/programs/linux/basics/apropos.html)
```

# 기본 사용법 및 예시

```bash
apropos passwd     # 비밀번호 관련 매뉴얼 항목 검색
man -k passwd      # 위와 동일한 동작
apropos jpeg       # JPEG 압축/변환 관련 도구 찾기
```

# 자주 쓰는 옵션
```
• -a: 여러 키워드를 AND 조건으로 검색(기본은 OR)
• -e / -w: 정확히 일치하는 항목이나 단어 단위로 범위 좁히기
• -r: 정규 표현식으로 검색
• -s: 특정 man 섹션(예: 1 일반 명령, 5 설정 파일, 8 시스템 관리)으로 제한
• -l: 긴 출력 줄바꿈/잘림 방지 
[1] (https://www.youtube.com/watch?v=qag_6CesuPg), 
[2] (https://www.infracody.com/2025/06/apropos.html), [3] (https://kurukurucoding.tistory.com/88), [4] (https://103.124.100.92/programs/linux/basics/apropos.html)
```
# 비슷한 명령어와 차이
```
• apropos / man -k: 이름과 한 줄 설명에서 부분 일치 검색
• whatis: 명령어 이름이 정확히 일치하는 요약만 출력
• mandb: 결과가 비거나 오래됐을 때 man 데이터베이스 갱신(권한 필요할 수 있음)
[1] (https://www.infracody.com/2025/06/apropos.html), [2] (https://kurukurucoding.tistory.com/88), 
[3] (https://chanchan-father.tistory.com/283), [4] (https://103.124.100.92/programs/linux/basics/apropos.html), [5] (https://gregorio78.tistory.com/?page=44)
원하시는 검색 목적(예: 특정 기능의 명령어 찾기, DB 갱신 오류 해결, 웹 기반 터미널/축소 환경 대응)을 알려주시면 실행 예시나 대체 명령어까지 바로 맞춰 드릴게요.
```
