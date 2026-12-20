```
useradd는 sudo useradd [옵션] 사용자명 형태로 새 리눅스 사용자 계정을 생성하는 명령어이며,
생성 직후에는 비밀번호가 없으므로 sudo passwd 사용자명으로 암호를 지정해야 합니다.
자세한 옵션과 예시는 useradd 명령어 사용법에서 확인할 수 있습니다. 
[1] (https://learnix.kr/command/useradd), [2] (https://www.youtube.com/watch?v=raw_rHnRskY&t=4), [3] (https://withcoding.com/101)
```

# 기본 사용 흐름

```bash
sudo useradd -m -s /bin/bash devuser   # 홈 디렉터리(/etc/skel 복사)와 셸을 지정해 생성
sudo passwd devuser                    # 로그인용 비밀번호 설정
id devuser                             # UID, GID, 소속 그룹 확인
```

# 자주 쓰는 옵션
```
• -m: 홈 디렉터리를 생성하고 /etc/skel 기본 설정 파일을 복사합니다.
• -M: 홈 디렉터리를 만들지 않습니다.
• -d 경로: 홈 디렉터리 경로를 직접 지정합니다.
• -s 셸: 로그인 셸을 지정합니다. 접속을 막을 때는 /sbin/nologin을 자주 씁니다.
• -g 그룹: 기본(주) 그룹을 지정합니다(미리 존재해야 함).
• -G 그룹1,그룹2: 추가(보조) 그룹을 쉼표로 구분해 지정합니다.
• -u UID: 사용자 ID를 직접 지정합니다.
• -c 설명: 계정 설명(GECOS)을 적습니다.
• -r: 시스템 계정을 만듭니다(기본적으로 홈 디렉터리 미생성).
• -D: /etc/default/useradd에 정의된 기본값을 조회하거나 변경합니다. 
[1] (https://tragramming.tistory.com/85), [2] (https://blog.naver.com/kdi0373/220536349858), 
[3] (https://insoobaik.tistory.com/60), [4] (https://velog.io/@wjdwl002/Linux-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%B0%8F-%EA%B7%B8%EB%A3%B9-%EA%B4%80%EB%A6%ACuseradd-su), 
[5] (https://www.youtube.com/watch?v=uS8aEZ7fUf8&vl=ko), [6] (https://learnix.kr/command/useradd)
```

# 실무·배포판별 체크포인트
```
• 배포판 차이: 우분투/데비안 계열에서는 대화형으로 홈·암호·정보를 한 번에 묻는 adduser 래퍼를 쓰는 경우도 많고, useradd는 스크립트나 세밀한 옵션 제어에 유리합니다.
• 생성 후 확인: 계정 정보는 /etc/passwd, 그룹은 /etc/group, 암호 정책/만료는 /etc/shadow나 chage로 관리합니다.
• 수정·삭제: 기존 계정 속성은 usermod, 계정 삭제는 userdel(홈 디렉터리까지 지우려면 userdel -r)을 사용합니다. 
[1] (https://learnix.kr/command/useradd), [2] (https://www.youtube.com/watch?v=raw_rHnRskY&t=4), 
[3] (https://withcoding.com/101), [4] (https://dololak.tistory.com/275), [5] (https://velog.io/@wjdwl002/Linux-%EC%82%AC%EC%9A%A9%EC%9E%90-%EB%B0%8F-%EA%B7%B8%EB%A3%B9-%EA%B4%80%EB%A6%ACuseradd-su), [6] (https://note.com/minato_kame/n/ne879fac8a444?hl=ko)
원하시는 설정에 맞춰 복붙용 명령어를 만들어 드릴 수 있으니 아래 중 알려주세요:
• 사용 중인 배포판 (Ubuntu/Debian, Rocky/RHEL 등)
• 계정 목적 (일반 로그인, sudo 권한 부여, 서비스/데몬 전용)
• 필요한 그룹이나 홈 디렉터리 경로
```
* 예시
```
user@webterm:~$
sudo useradd -m -s /home/user groomi
```
