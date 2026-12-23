```
Rocky Linux에서 chsh는 Change Shell의 약자로, 
사용자 계정의 기본 로그인 셸(Login Shell)을 변경하는 명령어입니다. 
[1] (https://translate.google.com/translate?u=https://en.wikipedia.org/wiki/Chsh&hl=ko&sl=en&tl=ko&client=sge), [2] (https://linuxpia.tistory.com/168)
```
# 핵심 동작 원리
```
• 설정 파일 수정. 명령어를 실행하면 /etc/passwd 파일에서 해당 사용자 행의 맨 마지막 필드(기본 셸 경로)가 수정됩니다.
• 변경 가능 범위. 일반 사용자는 자신의 셸만 바꿀 수 있으며, 변경할 수 있는 셸의 종류는 /etc/shells 파일에 등록된 경로로 제한됩니다. 
(root 관리자는 다른 사용자의 셸도 변경할 수 있습니다.)
• 적용 시점. 변경된 셸은 현재 열려 있는 터미널에 즉시 반영되지 않으며, 로그아웃 후 다시 로그인해야 적용됩니다. 
[1] (https://blog.naver.com/dudwo567890/130155208811), 
[2] (https://ioerror.tistory.com/entry/chsh-%EC%82%AC%EC%9A%A9%EC%9E%90%EC%9D%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%89%98-%EB%B3%80%EA%B2%BD), 
[3] (https://translate.google.com/translate?u=https://en.wikipedia.org/wiki/Chsh&hl=ko&sl=en&tl=ko&client=sge), [4] (https://linuxpia.tistory.com/168)
```
# 자주 쓰는 사용법
```
• 대화형으로 변경. 옵션 없이 입력한 뒤 비밀번호와 새 셸 경로를 차례로 입력합니다.
```
```bash
chsh
```
```
• 한 줄로 바로 변경 (-s 옵션). 변경할 셸의 전체 경로를 지정합니다.
```
```bash
chsh -s /bin/bash
```
```
(관리자가 특정 사용자의 셸을 바꿀 때는 뒤에 사용자명을 붙입니다: sudo chsh -s /bin/bash 사용자명)
• 변경 가능한 셸 목록 확인 (-l 옵션). /etc/shells에 등록된 사용 가능한 셸 목록을 출력합니다. 
[1] (https://blog.naver.com/dudwo567890/130155208811), 
[2] (https://molrayo.tistory.com/entry/Linux-chsh-%EA%B8%B0%EB%B3%B8%EC%82%AC%EC%9A%A9%EC%89%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8%EC%89%98-%EB%B3%80%EA%B2%BD), 
[3] (https://devpouch.tistory.com/118), [4] (https://blog.naver.com/three_letter/220431836374), [5] (https://linuxpia.tistory.com/168)
```
```bash
chsh -l
```
```
특정 셸(예: zsh, csh 등)로 변경하려다 오류가 발생했거나, 현재 사용 중인 셸을 확인하고 싶다면 알려주세요. 상황에 맞는 해결 방법을 안내해 드리겠습니다.
```
