```
Rocky Linux에서 usermod는 User Modify(사용자 수정)의 약자로,
기존에 생성된 사용자 계정의 속성(그룹, 홈 디렉토리, 기본 셸, 계정 잠금 등)을 변경할 때
사용하는 관리자 명령어입니다. 
[1] (https://dololak.tistory.com/270), [2] (https://ioerror.tistory.com/entry/linux-command-usermod)
Rocky Linux 공식 문서에 따르면, 이 명령어는 계정을 새로 만들거나 지우는 것이 아니라 
/etc/passwd, /etc/shadow, /etc/group 등 시스템 계정 설정 파일의 내용을 수정합니다. 
[1] (https://docs.rockylinux.org/8/ko/books/admin_guide/06-users/), [2] (https://monkeybusiness.tistory.com/638), [3] (https://ioerror.tistory.com/entry/linux-command-usermod)
```

# 기본 사용법
```
시스템 보안을 위해 반드시 root 권한이나 sudo를 붙여 실행해야 합니다. 
[1] (https://ioerror.tistory.com/entry/linux-command-usermod)
```
```bash
sudo usermod [옵션] 사용자명
```

# 자주 쓰는 주요 옵션

```
옵션	설명	사용 예시
-aG	기존 그룹을 유지한 채 보조 그룹을 추가합니다 (-a 없이 -G만 쓰면 기존 그룹이 덮어써짐).	sudo usermod -aG wheel user1 (sudo 권한 부여)
-g	사용자의 기본 그룹(Primary Group)을 변경합니다.	sudo usermod -g dev user1
-d / -m	홈 디렉토리 경로를 변경하며, -m을 함께 쓰면 기존 디렉토리의 파일도 새 경로로 이동합니다.	sudo usermod -d /new/home -m user1
-s	로그인 시 사용할 기본 셸(Shell)을 변경합니다.	sudo usermod -s /bin/zsh user1
-l	사용자의 로그인 계정명(ID)을 변경합니다.	sudo usermod -l newname oldname
-L / -U	계정을 일시적으로 잠그거나(-L) 잠금을 해제(-U)합니다.	sudo usermod -L user1
-e	계정의 만료 날짜(YYYY-MM-DD)를 지정합니다.	sudo usermod -e 2026-12-31 user1
```

# 주의사항
```
• 로그아웃 상태 권장. 수정하려는 대상 사용자가 현재 로그인되어 있거나 백그라운드 프로세스를 실행 중이면 일부 
옵션(계정명, UID, 홈 디렉토리 변경 등)이 적용되지 않고 오류가 발생할 수 있습니다.
• -a 옵션 필수 확인. Rocky Linux에서 일반 사용자에게 sudo 권한을 주기 위해 wheel 그룹에 추가할 
때 usermod -G wheel 사용자명처럼 -a를 빼먹으면 기존에 속해 있던 다른 보조 그룹들이 모두 해제되므로 
반드시 -aG를 함께 사용해야 합니다. 
[1] (https://docs.rockylinux.org/8/ko/books/admin_guide/06-users/)
특정 작업(예: sudo 권한 부여, 홈 디렉토리 이동, 계정 잠금 등)을 위해 usermod를 사용하려는 상황이시라면 알려주세요. 
상황에 맞는 정확한 명령어와 확인 방법을 안내해 드릴 수 있습니다.
```
