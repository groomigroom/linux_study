```
리눅스에서 passwd는 사용자 계정의 비밀번호를 설정하거나 변경하고,
잠금·만료·상태를 관리하는 명령어입니다 (passwd [옵션] [사용자]). 
자세한 옵션 예시는 passwd 명령어 사용법 가이드에서도 확인할 수 있습니다. 
[1] (https://blog.naver.com/PostView.naver?blogId=seek316&logNo=222639488171), 
[2] (https://itwiki.kr/w/%EB%A6%AC%EB%88%85%EC%8A%A4_passwd(%EB%AA%85%EB%A0%B9%EC%96%B4)), 
[3] (https://www.lainyzine.com/ko/article/linux-passwd-commnd-change-user-password/)
```

# 기본 사용법
```
• 내 비밀번호 변경: passwd (일반 사용자는 현재 비밀번호 → 새 비밀번호 → 재입력 순으로 입력)
• 다른 사용자 비밀번호 변경: sudo passwd <사용자명> (관리자 권한 필요)
• root 비밀번호 설정/변경: sudo passwd root [1] (https://wikidocs.net/288511), 
[2] (https://bookfriend.tistory.com/entry/%EB%A6%AC%EB%88%85%EC%8A%A4Linux-passwd-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%9A%A9%EB%B2%95%EA%B8%B0%EB%B3%B8-%EC%98%B5%EC%85%98%EB%A7%8C), 
[3] (http://pchero21.com/?p=16), [4] (https://www.lainyzine.com/ko/article/linux-passwd-commnd-change-user-password/)
```

# 자주 쓰는 옵션
```
• -S (상태 확인): 계정 비밀번호 상태 출력 — sudo passwd -S <사용자명>
• -S -a (전체 상태 확인): 모든 계정 상태 출력(배포판에 따라 -Sa 대신 분리 입력 필요)
• -l / -u (잠금 / 해제): 비밀번호 잠금(!) 및 해제 — sudo passwd -l <사용자명>, sudo passwd -u <사용자명>
• -e (즉시 만료): 다음 로그인 시 비밀번호 변경 강제 — sudo passwd -e <사용자명>
• -d (비밀번호 삭제): 비밀번호를 비워 빈 암호 상태로 만듦(보안상 주의) — sudo passwd -d <사용자명>
• -n / -x / -w / -i (기간 설정): 최소 변경 일수, 최대 유효기간, 만료 경고 일수, 만료 후 비활성화 유예 일수 
[1] (https://learnix.kr/command/passwd), [2] (https://www.lainyzine.com/ko/article/linux-passwd-commnd-change-user-password/), 
[3] (https://www.devin.kr/board/dictionary/linux/view/322)
```

# 참고 사항
```
• 실제 암호화 해시와 만료 정보는 /etc/shadow에 저장되고, 계정 기본 정보는 /etc/passwd에 있습니다.
• --stdin 옵션은 RHEL 계열 등 일부 환경에서만 지원되며, 스크립트 일괄 변경에는 chpasswd나 chage를 함께 쓰는 경우가 많습니다. 
[1] (https://learnix.kr/command/passwd), [2] (https://wikidocs.net/288511), [3] (https://www.lainyzine.com/ko/article/linux-passwd-commnd-change-user-password/)
어떤 환경에서 쓰시는지 알려주시면 더 정확히 맞춰드릴게요:
• 배포판 (Ubuntu, RHEL/Rocky 등)
• 목적 (계정 잠금, 만료 정책, 스크립트 자동화 등)
```
