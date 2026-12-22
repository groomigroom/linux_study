```
chown은 리눅스에서 파일이나 디렉터리의 소유자(사용자)와 소유 그룹을 바꾸는 명령어예요. 
보통 sudo나 root 권한으로 실행합니다. 
[1] (https://www.reddit.com/r/commandline/comments/m9s3kg/chown_command_in_linux_how_to_change_file/?tl=ko), 
[2] (https://rhrhth23.tistory.com/47), [3] (https://m.blog.naver.com/seek316/222407819590), [4] (https://bookfriend.tistory.com/entry/%EB%A6%AC%EB%88%85%EC%8A%A4Linux-chown-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%9A%A9%EB%B2%95%EA%B8%B0%EB%B3%B8-%EC%98%B5%EC%85%98%EB%A7%8C), [5] (https://monkeybusiness.tistory.com/603)

```bash
chown [옵션] [소유자][:소유그룹] 대상경로
```

# 기본 사용법
```
• 소유자만 변경: sudo chown user1 file.txt (그룹은 그대로 유지)
• 소유자 + 그룹 함께 변경: sudo chown user1:group1 file.txt
• 그룹만 변경: sudo chown :group1 file.txt
• 소유자 + 그 사용자의 기본 그룹으로 변경: sudo chown user1: file.txt 
[1] (https://itworld.gmax8.com/24), [2] (https://rhrhth23.tistory.com/47), [3] (https://m.blog.naver.com/seek316/222407819590), [4] (https://bookfriend.tistory.com/entry/%EB%A6%AC%EB%88%85%EC%8A%A4Linux-chown-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%9A%A9%EB%B2%95%EA%B8%B0%EB%B3%B8-%EC%98%B5%EC%85%98%EB%A7%8C), [5] (https://monkeybusiness.tistory.com/603)
```
# 자주 쓰는 옵션
```
• -R (--recursive): 디렉터리 안의 하위 폴더와 파일까지 한꺼번에 변경
• -v (--verbose): 처리된 파일·디렉터리마다 결과 출력
• -c (--changes): 실제로 바뀐 항목만 출력
• -h (--no-dereference): 심볼릭 링크가 가리키는 원본 대신 링크 자체의 소유권 변경
• --reference=기준파일: 다른 파일과 똑같은 소유자·그룹으로 맞춤
• --from=현재소유자:현재그룹: 현재 소유권이 일치하는 대상만 변경 
[1] (https://rhrhth23.tistory.com/47), [2] (https://m.blog.naver.com/seek316/222407819590), [3] (https://monkeybusiness.tistory.com/603), [4] (https://itworld.gmax8.com/24), [5] (https://learnix.kr/command/chown)
```
# 확인 및 주의할 점
```
• 바뀐 결과는 ls -l 대상경로에서 3번째(소유자), 4번째(그룹) 열로 확인할 수 있어요.
• -R을 / 같은 최상위 경로에 쓰면 시스템이 망가질 수 있으니 주의하고, 안전하게 쓰려면 --preserve-root를 함께 붙이는 습관을 들이는 게 좋아요.
• 옵션이나 예시를 더 자세히 보고 싶다면 chown 명령어 사용법 가이드나 chown 옵션 총정리 글을 참고해 보세요. [1] (https://rhrhth23.tistory.com/47), [2] (https://learnix.kr/command/chown)
원하는 작업 대상 (단일 파일, 프로젝트 폴더, 웹 루트 등)이나 겪고 있는 권한 오류 메시지를 알려주시면, 딱 맞는 명령어와 주의점을 바로 정리해 드릴게요.
```
