```
리눅스에서 sudo는 Substitute User Do(역사적으로는 Superuser Do)의 줄임말로, 
일반 사용자가 최고 관리자(root)나 지정된 다른 사용자의 권한으로 명령어를 한 번 실행할 때 쓰는 명령어예요. 
Windows의 '관리자 권한으로 실행'과 비슷한 역할이라고 보면 이해하기 쉽습니다. 
[1] (https://ko.wikipedia.org/wiki/Sudo), [2] (https://namu.wiki/w/sudo), 
[3] (https://80000coding.oopy.io/fdb1cc84-78d9-4ff6-8998-d9b6ea71df37)
자세한 내용은 sudo 문서(나무위키)나 위키백과 sudo 항목에서도 확인할 수 있어요. 
[1] (https://ko.wikipedia.org/wiki/Sudo), [2] (https://namu.wiki/w/sudo)
```
# 핵심 특징
```
• 내 비밀번호로 인증: root 계정 비밀번호로 로그인하지 않고, sudo 권한이 있는 현재 사용자 비밀번호로 인증합니다.
• su와의 차이: su는 셸 자체를 다른 계정으로 전환하지만, sudo는 그 명령어만 관리자 권한으로 실행하고 원래 계정으로 돌아옵니다.
• 권한 제어와 기록: /etc/sudoers에 허용된 사용자만 쓸 수 있고, 실행 이력이 남아 실수나 남용을 줄이기 좋습니다. 
설정을 바꿀 때는 문법 검사를 해주는 visudo를 쓰는 편이 안전합니다. 
[1] (https://translate.google.com/translate?u=https://en.wikipedia.org/wiki/Sudo&hl=ko&sl=en&tl=ko&client=sge), 
[2] (https://wikidocs.net/355820), [3] (https://namu.wiki/w/sudo)
```
# 자주 쓰는 예시
```
• sudo dnf install 패키지명 / sudo apt update: 시스템 패키지 설치·업데이트(배포판에 따라 dnf, apt 등 사용)
• sudo systemctl restart 서비스명: 서비스 재시작
• sudo -i: 관리자 셸로 진입 
[1] (https://translate.google.com/translate?u=https://www.quora.com/Can-you-explain-what-Sudo-is-and-provide-some-examples-of-its-usage-in-the-Linux-command-line&hl=ko&sl=en&tl=ko&client=sge), [2] (https://wikidocs.net/355820), [3] (https://80000coding.oopy.io/fdb1cc84-78d9-4ff6-8998-d9b6ea71df37)
```
# 주의할 점
```
• root 권한으로 실행되므로 sudo rm -rf / 같은 명령은 되돌리기 어려운 사고로 이어질 수 있습니다.
• /etc/sudoers를 잘못 고치면 sudo 자체가 막힐 수 있으니 visudo로 수정하세요. [1] (https://wikidocs.net/355820), [2] (https://namu.wiki/w/sudo)
지금 실습 중인 배포판(예: Rocky Linux, Ubuntu)이나 막힌 에러 메시지를 알려주시면, 그 환경에 맞는 권한 설정 방법이나 해결 순서를 바로 짚어드릴게요.
```

-----------
-----------
-----------
# sudo bash -c '...'
```
sudo bash -c '...': 따옴표 안의 명령을 관리자 권한의 새로운 셸에서 실행
```
