```
리눅스에서 su(Substitute User / Switch User)는 로그아웃하지 않고 다른
사용자(기본값은 root) 계정으로 전환하는 명령어로, su -로 환경 변수와 홈 디렉터리까지 함께 불러와 전환하는 것이 일반적입니다. 
[1] (https://www.incodom.kr/Linux/%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4/su), 
[2] (https://withcoding.com/106), [3] (https://ioerror.tistory.com/entry/linux-command-su), 
[4] (https://m.blog.naver.com/seek316/222632298022)
```

# 기본 사용법
```
• su 또는 su root: root 계정으로 전환(현재 작업 디렉터리·환경 변수는 일부 유지될 수 있음)
• su - 또는 su -l: 대상 계정의 로그인 셸을 실행하며 환경 변수(PATH, HOME 등)와 작업 디렉터리까지 적용
• su - 사용자명: postgres, user01 등 특정 계정으로 전환(예: su - postgres)
• exit 또는 logout: 전환한 계정에서 빠져나와 원래 계정으로 복귀
• whoami: 현재 전환된 계정이 맞는지 확인 [1] (https://whdrns2013.github.io/linux/20241126_006_linux_su_and_sudo/), [2] (https://www.incodom.kr/Linux/%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4/su), [3] (https://withcoding.com/106), [4] (https://ioerror.tistory.com/entry/linux-command-su), [5] (https://m.blog.naver.com/seek316/222632298022)
```
# 자주 쓰는 옵션
```
• -c '명령어' (--command): 셸에 머무르지 않고 지정한 명령 1개만 실행한 뒤 복귀
• -s 셸경로 (--shell): 기본 셸 대신 지정한 셸로 전환
• -m / -p: 현재 환경 변수를 최대한 유지한 채 전환 [1] (https://www.incodom.kr/Linux/%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4/su),
[2] (https://whdrns2013.github.io/linux/20241126_006_linux_su_and_sudo/), [3] (https://ioerror.tistory.com/entry/linux-command-su)
```
# sudo와의 차이 및 주의점
```
• 비밀번호 기준: su는 전환하려는 대상 계정(예: root)의 비밀번호를 요구하고, sudo는 보통 현재 사용자 비밀번호로 권한을 빌립니다.
• 우분투 등 배포판 차이: 기본으로 root 비밀번호가 잠겨 있는 환경에서는 su 대신 sudo -i나 sudo 명령어를 쓰는 편이 수월합니다.
• 운영 환경 권장: 계정 전환 상태를 오래 유지하면 실수 위험이 커지므로, 단일 작업은 sudo나 su -c를 쓰는 쪽이 안전합니다. 
자세한 비교는 리눅스 su, sudo 명령어 사용법 정리나 리눅스 su, su- 명령어의 차이점에서도 확인할 수 있습니다. 
[1] (https://gxnzi.tistory.com/75), [2] (https://withcoding.com/106), [3] (https://m.blog.naver.com/innolifes/222073037232), 
[4] (https://ioerror.tistory.com/entry/linux-command-su), [5] (https://m.blog.naver.com/seek316/222632298022)
원하는 작업에 맞춰 더 정확히 안내해 드릴게요:
• 사용 중인 리눅스 배포판 (예: Ubuntu, CentOS/Rocky, Termux)
• 인증 실패 메시지 (예: Authentication failure, su: 권한 거부)
```
