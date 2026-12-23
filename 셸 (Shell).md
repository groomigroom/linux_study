# 셸의 종류

| 셸 종류 | 설명 |
| --- | --- |
| sh | 가장 기본 쉘, 대부분의 편의 기능 X |
| ksh | 배열 지원, 함수, 자동완성, 히스토리 같은 편의 기능 제공 |
| bash | 가장 널리 사용, 대부분의 편의 기능 제공 |
| csh | 문법이 C언어와 유사, 편의 기능 X |
| tcsh | csh에 편의 기능 추가 |

------------

```
리눅스에서는 사람이 직접 명령어를 치는 대화형 셸과 시스템·자동화가 실행하는 스크립트 셸을 나누어 쓰며, 
실무에서는 대부분 bash를 기본으로 두고 sh/dash는 호환성·속도용, ksh/csh/tcsh는 레거시나 특정 환경용으로 제한적으로 사용합니다. 
[1] (https://whdrns2013.github.io/linux/20241124_003_types_of_shells/), [2] (https://privatealps.net/ko/blog/what-is-a-shell-in-linux)

셸별 실제 사용 방식

• bash: 대부분의 리눅스 배포판(예: Rocky Linux/RHEL 계열, Ubuntu/Debian 로그인 환경)에서 기본 셸로 쓰입니다.
명령어 자동완성, 히스토리, 배열, 서버 자동화 스크립트까지 한 번에 담당합니다.
• sh: 직접 타이핑하기보다는 이식성·호환성용 진입점(/bin/sh)으로 많이 쓰입니다. 배포판에 따라 실제 연결 대상이 
다를 수 있는데, Debian/Ubuntu 계열처럼 가벼운 dash가 연결된 경우도 있어 bash 전용 문법을 쓰면 오류가 날 수 있습니다.
• ksh: POSIX 계열 호환 셸로, 리눅스 신규 세팅보다는 AIX·HP-UX 같은 기업용 유닉스 환경이나 오래된 업무 스크립트를 
유지보수할 때 주로 마주칩니다.
• csh / tcsh: C 문법과 닮은 계열이라 과거 연구실이나 BSD 계열에서 쓰였지만, 리눅스에서는 스크립트 작성용으로 피하는 
편이고 기존 계정이나 레거시 도구 환경을 맞출 때만 씁니다. 
[1] (https://whdrns2013.github.io/linux/20241124_003_types_of_shells/), [2] (https://privatealps.net/ko/blog/what-is-a-shell-in-linux)

한눈에 보는 선택 기준

1. 새로 스크립트를 짤 때: #!/bin/bash를 명시하거나, 여러 유닉스/리눅스 환경에 올려야 하면 POSIX 호환 
범위만 써서 #!/bin/sh로 맞춥니다.
2. 터미널 작업 편의가 더 중요할 때: 기본 bash로 시작하되, 플러그인·테마·자동완성 취향에 따라 zsh나 
fish 같은 대안 셸을 추가로 쓰기도 합니다.
3. 계정 셸을 바꿀 때: /etc/shells에 등록된 경로인지 확인한 뒤 chsh -s /bin/bash처럼 변경합니다.
[1] (https://whdrns2013.github.io/linux/20241124_003_types_of_shells/), [2] (https://privatealps.net/ko/blog/what-is-a-shell-in-linux)
자세한 비교나 배포판별 차이는 리눅스 셸 종류 완벽 정리에서도 확인할 수 있습니다. 
[1] (https://privatealps.net/ko/blog/what-is-a-shell-in-linux)
현재 실습 중인 배포판과 목적을 알려주시면:
• 스크립트 호환성에 맞춘 셰뱅(#!) 작성 기준
• 로그인 셸 변경 시 주의할 설정 파일(.bashrc, .bash_profile 등)

```

# 셸 확인 및 변경
* 로그인 셸 확인

```
$ cat /etc/shells
/bin/sh
/bin/bash
# 셸들을 출력해보는거

$ echo $SHELL
/bin/bash

$ cat /etc/passwd
youngjin:x:1001:1001::/home/youngjin:/bin/bash
```

* 실습에서 아래꺼도 해보기
```
$ usermod -s /bin/sh youngjin
# 사용자 수정 굳이 지금 안해도 될듯 #########################################################################

$ su - youngjin
```
```
계정을 바꿔가면서 root에서 일반으로
셸 확인 3가지 해보기
```
* 셸 변경  굳이 지금 안해도 될듯 #########################################################################
```
$ chsh youngjin -s /bin/ksh
Changing shell for youngjin
Password:
Shell changed
```
-----------------
# 환경 변수와 셸 변수
* 환경 변수: 전역 변수, 모든 셸에서 사용 가능한 변수
```
$ env
USER=youngjin
HOME=/home/youngjin
SHELL=/bin/bash
PATH=/home/youngjin/.local/bin:/home/youngjin/bin:/usr/local/bin
HISTSIZE=1000
```

```
$ export PS1 = '[\u@\h \W]\$ '
$ echo $PS1
[\u@\h \W]\$
```
* 셸 변수: 지역 변수, 현재 로그인 셸에서만 사용 가능한 변수
```
$ set
BASH=/user/bin/bash
HOME=/home/youngjin
PPID=3302
PS1='[\u@\h \W]W$ '
SHELL=/bin/bash
UID=1001
```
```
$ PS1 = '[\u@\h \W]\$ '
$ echo $PS1
[\u@\h \W]\$ 
```

* 실습
```
$ echo $PS1
[\u@\h \W]\$

$ PS1 = '[\u@\h]$ '

$ PS1 = '[\u]\$ '

#이게 프롬프트 모양을 변경하는거다?????????
```

# 환경 설정 파일

| 환경 설정 파일 |   | 설명 |
| --- | --- | --- |
| 전역 설정 파일 | /etc/profile | 모든 사용자의 셀 환경을 제어하는 전역적인 시스템 설정 파일 |
| 전역 설정 파일 | /etc/bashrc | 별칭(alias)과 bash가 수행 시 실행되는 함수를 전역적으로 제어 |
| 지역 설정 파일 | ~/.bash_profile | 개인 사용자의 셸 환경을 제어하는 지역적인 시스템 설정 파일 |
| 지역 설정 파일 | ~/.bash_history | 사용자가 명령어나 키보드로 입력한 내용들을 파일 안에 기록 |
| 지역 설정 파일 | ~/.bashrc | 별칭(alias)과 bash가 수행 시 실행되는 함수를 지역적으로 제어 |
| 지역 설정 파일 | ~/.bash_logout | 로그아웃하기 직전에 실행되는 시스템 설정 파일 |

* 실습

######################################### 이거부터 ############################################

```
$ cat /etc/profile
# 이거 입력해 보고 나오는 창 분석해 보기

$ cat /etc/bashrc
# 이거도 출력값 분석해 보기

$ ls -al
# 했을 때 .bash로 시작하는 것들은 설정 파일들이다.
```

```
$ cat /etc/profile
# /etc/profile

# System wide environment and startup programs, for login setup
# Functions and aliases go in /etc/bashrc

# It's NOT a good idea to change this file unless you know what you
# are doing. It's much better to create a custom.sh shell script in
# /etc/profile.d/ to make custom changes to your environment, as this
# will prevent the need for merging in future updates.

pathmunge () {
	case ":${PATH}:" in
		*:"$1":*)
			;;
		*)
			if [ "$2" = "after" ] ; then
				PATH=$PATH:$1
			else
				PATH=$1:$PATH
			fi
	esac
}
```



# bash shell의 주요 기능
* history 기능

| 명령어 | 설명 |
| --- | --- |
| !! | 마지막으로 실행했던 명령문 실행 |
| !n | n번째 명령어 실행 |
| !-n | 현재 명령행에서 n 개수를 뺀 행의 명령어 실행 |
| !string | 가장 최근에 'string'으로 시작하는 명령문 실행 |
| !$ 또는 !!$ | 마지막 명령의 argument |
| !* | 마지막으로 실행된 명령에 사용된 모든 argument |
| !?string? | 가장 최근에 string을 포함하고 있는 단어를 나타냄 |

* 실습

```
$ history
# 실행시켰던 명령어들을 쭉 보여준다.
# 방향키로해서 전에 실행한 명령어들을 찾아갈 수 있다?????????

$ !50
#history에 남아있는 명령어들 중에서 50번째꺼 다시 실행
```

* history 기능

| 환경 변수 | 설명 |
| --- | --- |
| HISTSIZE | 히스토리 스택의 크기 지정, 지정 시 단위는 명령어 개수 |
| HISTFILE | 히스토리 파일 위치 |
| HISTFILESIZE | 물리적인 히스토리 파일 크기 |
| HISTTIMEFORMAT | 히스토리 명령어 수행 시간 출력 형태 지정 |
| HISTCONTROL | 중복되는 명령어에 대한 기록 유무를 지정하는 변수 |

* alias 기능

| 명령어 | 설명 |
| --- | --- |
| alias | 설정되어 있는 별명들 확인 |
| alias 별명='명령어 정의' | 새로운 별명 정의 |
| unalias 별명 | 지정된 별명 해제 |
