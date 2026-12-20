```
리눅스에서 echo는 문자열이나 변수 값을 터미널(표준 출력)에 찍어 보는 가장 기본적인 명령어예요. 기본 문법은 echo [옵션] 문자열입니다. 
[1] (https://wikidocs.net/389006), [2] (https://labex.io/ko/tutorials/linux-linux-text-display-271273)
```
# 기본 사용법

```bash
echo "Hello, Linux!"
echo $PATH $USER          # 환경변수/변수 값 확인
echo "오늘: $(date)"       # 명령 실행 결과 끼워 넣기
```
```
• 큰따옴표("...") 안에서는 $변수나 $(명령)이 치환되고, 작은따옴표('...') 안에서는 글자 그대로 출력돼요. [1] (https://www.youtube.com/watch?v=RWOiRB5KdpA), [2] (https://learnix.kr/command/echo)
```

# 자주 쓰는 옵션
```
• -n: 마지막 줄바꿈을 빼고 출력해요 (echo -n "입력: ")
• -e: \n, \t, \r, \e 같은 이스케이프 문자를 해석해요
• -E: 이스케이프 문자를 해석하지 않아요(Bash 기본값) [1] (https://m.blog.naver.com/hanajava/222936233690), [2] (https://wikidocs.net/389006), [3] (https://learnix.kr/command/echo)
```
```bash
echo -e "1줄\n2줄\t탭"
echo -n "진행중..."; echo " 완료"
```

# 실전 활용

```
• 파일 저장/추가: >는 덮어쓰기(없으면 생성), >>는 끝에 이어 붙이기예요.
```
```bash
echo "server=localhost" > app.conf
echo "port=8080" >> app.conf
```
```
• 직전 명령 종료 코드 확인: echo $? (0이면 정상 종료)
• 설정 파일에 $PATH 그대로 남기기: echo 'export PATH=/usr/local/bin:$PATH' >> ~/.bashrc처럼 작은따옴표나 \$를 써야 변수 전개가 안 돼요. 
[1] (https://www.youtube.com/watch?v=RWOiRB5KdpA), [2] (https://velog.io/@dldldl1022/%EB%A6%AC%EB%88%85%EC%8A%A4-echo-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%A0%95%EB%A6%AC),
[3] (https://skstp35.tistory.com/435), [4] (https://hanke-r.tistory.com/entry/Linux-echo-%EB%AA%85%EB%A0%81%EC%96%B4-%ED%84%B0%EB%AF%B8%EB%84%90%EC%97%90-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EB%98%90%EB%8A%94-%EB%B3%80%EC%88%98-%EA%B0%92%EC%9D%84-%EC%B6%9C%EB%A0%A5), [5] (https://roroppwanote.tistory.com/entry/linux-echo-command-guide)
```

# 주의할 점
```
• 셸이나 환경(dash, BusyBox 등)에 따라 -e나 옵션 동작이 조금 다를 수 있어요. 포맷을 엄격하게 맞춰야 하면 printf를 쓰는 편이 안전합니다.
• 추가 옵션 예시는 리눅스 echo 명령어 사용법, 변수·스크립트 활용은 리눅스 echo 명령어 정리에서 더 볼 수 있어요. 
[1] (https://velog.io/@dldldl1022/%EB%A6%AC%EB%88%85%EC%8A%A4-echo-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%A0%95%EB%A6%AC), 
[2] (https://leevisual.tistory.com/67), [3] (https://roroppwanote.tistory.com/entry/linux-echo-command-guide), [4] (https://m.blog.naver.com/kkh0977/224228129362)
어떤 목적(예: 셸 스크립트 로그, 설정 파일 생성, 컬러 출력, 변수 치환 디버깅)으로 쓰려는지 알려주시면 그 상황에 맞는 정확한 예제와 주의점을 바로 정리해 드릴게요.
```
