# 셸의 종류

| 셸 종류 | 설명 |
| --- | --- |
| sh | 가장 기본 쉘, 대부분의 편의 기능 X |
| ksh | 배열 지원, 함수, 자동완성, 히스토리 같은 편의 기능 제공 |
| bash | 가장 널리 사용, 대부분의 편의 기능 제공 |
| csh | 문법이 C언어와 유사, 편의 기능 X |
| tcsh | csh에 편의 기능 추가 |

------------

# 셸 확인 및 변경
* 로그인 셸 확인

```
$ cat /etc/shells
/bin/sh
/bin/bash

$ echo $SHELL
/bin/bash

$ cat /etc/passwd
youngjin:x:1001:1001::/home/youngjin:/bin/bash
```

* 실습에서 아래꺼도 해보기
```
$ usermod -s /bin/sh youngjin

$ su - youngjin
```
```
계정을 바꿔가면서 root에서 일반으로
셸 확인 3가지 해보기
```
* 셸 변경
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

```
$ cat /etc/profile
# 이거 입력해 보고 나오는 창 분석해 보기

$ cat /etc/bashrc
# 이거도 출력값 분석해 보기

$ ls -al
# 했을 때 .bash로 시작하는 것들은 설정 파일들이다.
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
