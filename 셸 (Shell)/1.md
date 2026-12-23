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

if [ -x /usr/bin/id ]; then
	if [ -z "$EUID" ]; then
		# ksh workaround
		EUID=`/usr/bin/id -u`
		UID=`/usr/bin/id -ru`
	fi
	USER="`/usr/bin/id -un`"
	LOGNAME=$USER
	MAIL="/var/spool/mail/$USER"
fi

# Path manipulation
if [ "$EUID" = "0" ]; then
	pathmunge /usr/sbin
	pathmunge /usr/local/sbin
else
	pathmunge /usr/local/sbin after
	pathmunge /usr/sbin after
fi

HOSTNAME=`/usr/bin/hostname 2>/dev/null`
HISTSIZE=1000
if [ "$HISTCONTROL" = "ignorespace" ]; then
	export HISTCONTROL=ignoreboth
else
	export HISTCONTROL=ignoredups
fi

export PATN USER LOGNAME MAIL HOSTNAME HISTSIZE HISTCONTROL

# By default, we want umask to get set. This sets it for login shell
# Current threshold for system reserved uid/gids is 200
# You could check uidgid reservation validity in
# /usr/share/doc/setup-*/uidgid file

if [ $UID -gt 199 ] && [ "`/usr/bin/id -gn`" = "`/usr/bin/id -un`" ]; then
	umask 002
else
	umask 022
fi

for i in /etc/profile.d/*.sh /etc/profile.d/sh.local ; do
	if [ -r "$i" ]; then
		if [ "${-#*i}" != "$-" ]; then
			. "$i"
		else
			. "$i" >/dev/null
		fi
	fi
done

unset i
unset -f pathmunge

if [ -n "${BASH_VERSION-}" ]; then
	if [ -f /etc/bashrc ]; then
		# Bash login shells run only /etc/profile
		# Bash non-login shells run only /etc/bashrc
		# Check for double sourcing is done in /etc/bashrc.
		. /etc/bashrc
	fi
fi

이렇게 rocky linux에서 cat 출력이 나왔는데, 의미를 하나하나 자세히 해석해줘
```

# 내용분석한거
# 내용분석한거
# 내용분석한거

Rocky Linux에서 실행한 `cat /etc/profile`은 **리눅스 시스템 전체에 적용되는 환경변수와 로그인 셸의 초기 설정을 확인하는 명령어**입니다.

출력된 내용을 하나씩 살펴보겠습니다.

먼저 전체적인 구조를 이해하면 각 명령어의 역할을 파악하기 쉽습니다.

# **1.&#x20;**`/etc/profile`**이란?**

```bash
$ cat /etc/profile
```

각각의 의미는 다음과 같습니다.

| 명령어       | 의미                       |
| --------- | ------------------------ |
| `cat`     | 파일의 내용을 터미널에 출력          |
| `/etc`    | 리눅스 시스템 설정 파일이 저장되는 디렉터리 |
| `profile` | 로그인 셸의 환경을 설정하는 파일       |

즉, `/etc/profile`은 **시스템에 로그인하는 사용자들의 공통 환경을 설정하는 파일**입니다.

예를 들어 다음과 같은 설정을 관리합니다.

- PATH 환경변수
- 사용자 정보
- 호스트 이름
- 명령어 히스토리 크기
- 기본 파일 생성 권한(umask)
- 추가 환경설정 파일 실행

**로그인할 때 실행되는 환경설정 구조**

**사용자 로그인**

**/etc/profile**

시스템 공통 환경설정

**/etc/profile.d/\*.sh**

추가 환경설정 스크립트

**/etc/bashrc**

Bash 셸 관련 설정

**사용자 명령어 입력 가능**

# **2. 파일 상단 주석**

```bash
# /etc/profile

# System wide environment and startup programs, for login setup
# Functions and aliases go in /etc/bashrc

# It's NOT a good idea to change this file unless you know what
# you are doing. It's much better to create a custom.sh shell script
# in /etc/profile.d/ to make custom changes to your environment
```

`#`으로 시작하는 부분은 주석입니다.

실제로 명령어로 실행되지 않으며 관리자나 사용자가 설정의 목적을 이해하도록 설명하는 내용입니다.

주요 의미는 다음과 같습니다.

- `System wide environment`: 시스템 전체 환경설정
- `startup programs`: 로그인할 때 실행되는 프로그램
- `Functions and aliases`: 함수와 별칭은 `/etc/bashrc`에 설정
- `custom.sh`: 사용자 정의 설정은 `/etc/profile`을 직접 수정하기보다 `/etc/profile.d/`에 별도 파일로 만드는 것을 권장

**실무 팁**

예를 들어 Java 환경변수를 설정한다고 가정하겠습니다.

`/etc/profile`을 직접 수정하는 대신 다음과 같이 별도 파일을 만들 수 있습니다.

```bash
sudo vi /etc/profile.d/java.sh
```

내용:

```bash
export JAVA_HOME=/usr/lib/jvm/java-21
export PATH=$JAVA_HOME/bin:$PATH
```

저장한 다음 다시 로그인하거나 다음 명령어를 실행하면 적용됩니다.

```bash
source /etc/profile.d/java.sh
```

이렇게 하면 시스템 기본 설정과 사용자 정의 설정을 분리할 수 있습니다.

# **3. pathmunge() 함수**

```bash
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

이 부분은 `/etc/profile`에서 중요한 내용 중 하나입니다.

**PATH 환경변수에 특정 디렉터리를 추가하는 함수**입니다.

먼저 PATH가 무엇인지 알아보겠습니다.

### **① PATH 환경변수란?**

리눅스에서 다음과 같은 명령어를 입력한다고 가정하겠습니다.

```bash
ls
```

리눅스는 `ls`라는 프로그램이 어디에 있는지 찾아야 합니다.

이때 검색할 디렉터리 목록이 PATH입니다.

현재 PATH를 확인하려면 다음 명령어를 사용합니다.

```bash
echo $PATH
```

예시:

```plaintext
/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin
```

콜론(`:`)으로 각 디렉터리를 구분합니다.

### **② pathmunge 함수 분석**

```bash
pathmunge () {
```

- `pathmunge`라는 이름의 함수를 정의합니다.
- `$1`, `$2`는 함수에 전달되는 인자입니다.

예를 들어 다음과 같이 호출하면:

```bash
pathmunge /usr/local/bin after
```

- `$1` = `/usr/local/bin`
- `$2` = `after`

입니다.

### **③ case 문**

```bash
case ":${PATH}:" in
    *:"$1":*)
        ;;
```

현재 PATH에 추가하려는 디렉터리가 이미 존재하는지 검사합니다.

예를 들어 PATH가 다음과 같다고 가정하겠습니다.

```plaintext
/usr/bin:/usr/local/bin:/bin
```

여기에 `/usr/bin`을 추가하려고 하면 이미 존재하므로 추가하지 않습니다.

여기서 앞뒤에 콜론을 붙이는 이유는 디렉터리 경계를 정확하게 구분하기 위해서입니다.

`;;`는 해당 조건의 처리를 종료하고 case 문을 빠져나간다는 의미입니다.

### **④ PATH에 추가하는 부분**

```bash
*)
    if [ "$2" = "after" ] ; then
        PATH=$PATH:$1
    else
        PATH=$1:$PATH
    fi
```

이미 존재하지 않는 디렉터리라면 PATH에 추가합니다.

두 가지 방식이 있습니다.

| 조건           | 실행 결과           | 의미         |
| ------------ | --------------- | ---------- |
| `$2 = after` | `PATH=$PATH:$1` | PATH 뒤에 추가 |
| 그 외          | `PATH=$1:$PATH` | PATH 앞에 추가 |

PATH의 앞쪽에 추가하면 해당 디렉터리의 명령어를 우선적으로 검색하게 됩니다.

# **4. 사용자 정보 설정**

```bash
if [ -x /usr/bin/id ]; then
    if [ -z "$EUID" ]; then
        # ksh workaround
        EUID=`/usr/bin/id -u`
        UID=`/usr/bin/id -ru`
    fi

    USER="`/usr/bin/id -un`"
    LOGNAME=$USER
    MAIL="/var/spool/mail/$USER"
fi
```

이 부분은 현재 로그인한 사용자의 정보를 설정하는 부분입니다.

### **① if 조건문**

```bash
if [ -x /usr/bin/id ]; then
```

`/usr/bin/id` 파일이 실행 가능한지 확인합니다.

- `-x`: 파일이 실행 가능한 상태인지 검사
- `then`: 조건이 참이면 다음 명령 실행

`id` 명령어는 현재 사용자의 UID, GID 등을 확인하는 명령어입니다.

### **② EUID 확인**

```bash
if [ -z "$EUID" ]; then
```

`-z`는 문자열의 길이가 0인지 확인하는 조건입니다.

즉, EUID 값이 비어 있다면 다음 명령어를 실행합니다.

```bash
EUID=`/usr/bin/id -u`
UID=`/usr/bin/id -ru`
```

각 명령어의 의미는 다음과 같습니다.

| 명령어      | 의미                       |
| -------- | ------------------------ |
| `id -u`  | 현재 프로세스의 유효 사용자 ID(EUID) |
| `id -ru` | 현재 사용자의 실제 사용자 ID(UID)   |

참고로 백틱(\`)은 명령어를 실행하고 그 결과를 변수에 저장하는 명령어 치환 방식입니다.

요즘 Bash에서는 `$()` 형태를 더 많이 사용합니다.

```bash
EUID=$(/usr/bin/id -u)
```

### **③ USER 변수**

```bash
USER="`/usr/bin/id -un`"
```

현재 로그인한 사용자의 이름을 가져옵니다.

예를 들어 로그인 계정이 `rocky`라면:

```bash
USER=rocky
```

### **④ LOGNAME 변수**

```bash
LOGNAME=$USER
```

로그인한 사용자 이름을 LOGNAME에 저장합니다.

### **⑤ MAIL 변수**

```bash
MAIL="/var/spool/mail/$USER"
```

해당 사용자의 시스템 메일이 저장되는 기본 경로를 설정합니다.

예를 들어 사용자 이름이 rocky라면:

```plaintext
/var/spool/mail/rocky
```

이 경로를 사용합니다.

# **5. PATH 설정**

```bash
# Path manipulation

if [ "$EUID" = "0" ]; then
    pathmunge /usr/sbin
    pathmunge /usr/local/sbin
else
    pathmunge /usr/local/sbin after
    pathmunge /usr/sbin after
fi
```

이 부분은 앞에서 배운 `pathmunge()` 함수를 실제로 사용하는 부분입니다.

핵심은 **root 사용자와 일반 사용자의 PATH 설정을 다르게 한다는 것**입니다.

### **① root 사용자 확인**

```bash
if [ "$EUID" = "0" ]; then
```

EUID가 0인지 확인합니다.

리눅스에서 UID 0은 root 관리자 계정을 의미합니다.

### **② root 사용자일 경우**

```bash
pathmunge /usr/sbin
pathmunge /usr/local/sbin
```

`after`라는 인자를 전달하지 않았기 때문에 PATH의 앞쪽에 추가합니다.

따라서 관리자용 명령어 디렉터리를 우선적으로 검색합니다.

대표적인 디렉터리는 다음과 같습니다.

| 디렉터리              | 역할                     |
| ----------------- | ---------------------- |
| `/usr/sbin`       | 시스템 관리 명령어             |
| `/usr/local/sbin` | 관리자가 직접 설치한 시스템 관리 명령어 |

### **③ 일반 사용자일 경우**

```bash
pathmunge /usr/local/sbin after
pathmunge /usr/sbin after
```

`after`를 전달했기 때문에 PATH 뒤쪽에 추가합니다.

즉, 일반적인 명령어 경로를 우선 검색하고 시스템 관리 명령어는 뒤쪽에서 검색합니다.

**왜 이렇게 구분할까요?**

root 사용자는 시스템 관리 명령어를 자주 사용하기 때문에 관리자용 경로를 앞쪽에 배치하고, 일반 사용자는 일반 명령어 경로를 우선하도록 구성한 것입니다.

# **6. HOSTNAME 설정**

```bash
HOSTNAME=`/usr/bin/hostname 2>/dev/null`
```

현재 리눅스 서버의 호스트 이름을 가져와 HOSTNAME 변수에 저장합니다.

예를 들어 서버 이름이 `rocky-server`라면:

```bash
HOSTNAME=rocky-server
```

여기서 중요한 문법이 있습니다.

```bash
2>/dev/null
```

리눅스의 표준 입출력 리다이렉션입니다.

| 표현          | 의미                 |
| ----------- | ------------------ |
| `0`         | 표준 입력(stdin)       |
| `1`         | 표준 출력(stdout)      |
| `2`         | 표준 오류(stderr)      |
| `/dev/null` | 입력한 데이터를 버리는 특수 장치 |

따라서 다음 명령어는 오류 메시지를 화면에 표시하지 않습니다.

```bash
/usr/bin/hostname 2>/dev/null
```

즉, hostname 명령어에서 오류가 발생하더라도 오류 메시지를 숨기겠다는 의미입니다.

# **7. HISTSIZE 설정**

```bash
HISTSIZE=1000
```

사용자가 입력한 명령어의 히스토리를 최대 1,000개까지 저장하도록 설정합니다.

예를 들어 다음과 같은 명령어를 실행했다면:

```bash
ls
pwd
cd /etc
cat profile
```

이러한 명령어들이 히스토리에 저장됩니다.

히스토리는 다음 명령어로 확인할 수 있습니다.

```bash
history
```

히스토리 크기를 확인하려면:

```bash
echo $HISTSIZE
```

결과:

```plaintext
1000
```

# **8. HISTCONTROL 설정**

```bash
if [ "$HISTCONTROL" = "ignorespace" ]; then
    export HISTCONTROL=ignoreboth
else
    export HISTCONTROL=ignoredups
fi
```

이 부분은 명령어 히스토리를 저장하는 방식에 관한 설정입니다.

### **① ignorespace**

```bash
if [ "$HISTCONTROL" = "ignorespace" ]; then
```

기존 HISTCONTROL 값이 `ignorespace`인지 확인합니다.

`ignorespace`는 명령어 앞에 공백을 입력하면 해당 명령어를 히스토리에 저장하지 않는 설정입니다.

예를 들어:

```bash
 ls
```

앞에 공백이 있는 명령어는 히스토리에 저장되지 않습니다.

### **② ignoreboth**

```bash
export HISTCONTROL=ignoreboth
```

`ignoreboth`는 다음 두 가지 기능을 함께 적용합니다.

- `ignorespace`: 앞에 공백이 있는 명령어는 저장하지 않음
- `ignoredups`: 바로 이전 명령어와 동일하면 중복 저장하지 않음

### **③ ignoredups**

```bash
export HISTCONTROL=ignoredups
```

기존 HISTCONTROL 값이 `ignorespace`가 아니라면 중복 명령어만 제거하도록 설정합니다.

예를 들어 다음과 같이 입력하면:

```bash
ls
pwd
pwd
```

연속해서 입력한 두 번째 `pwd`는 히스토리에 저장되지 않습니다.

# **9. export 명령어**

```bash
export PATN USER LOGNAME MAIL HOSTNAME HISTSIZE HISTCONTROL
```

이 부분은 앞에서 설정한 변수들을 환경변수로 내보내는 역할을 합니다.

여기서 반드시 짚고 넘어갈 부분이 있습니다.

\<badge color="warning">오타 확인 필요\</badge>

출력된 내용에는 다음과 같이 되어 있습니다.

```bash
export PATN USER LOGNAME MAIL HOSTNAME HISTSIZE HISTCONTROL
```

그런데 앞에서 PATH를 설정했지, PATN이라는 변수는 설정하지 않았습니다.

따라서 일반적으로는 다음과 같이 작성하는 것이 맞습니다.

```bash
export PATH USER LOGNAME MAIL HOSTNAME HISTSIZE HISTCONTROL
```

`PATN`은 `PATH`의 오타로 보입니다.

다만 실제 파일을 수정하기 전에 Rocky Linux의 원본 파일인지, 별도로 수정된 파일인지 확인하는 것이 좋습니다.

### **export가 중요한 이유**

일반 변수는 현재 셸 내부에서만 사용할 수 있습니다.

반면 export로 선언하면 해당 셸에서 실행되는 자식 프로세스에도 환경변수로 전달됩니다.

예를 들어:

```bash
NAME=rocky
export NAME
```

이제 자식 프로세스에서도 `NAME`을 사용할 수 있습니다.

# **10. umask 설정**

```bash
# By default, we want umask to get set.
# This sets it for login shell

if [ $UID -gt 199 ] && [ "`/usr/bin/id -gn`" = "`/usr/bin/id -un`" ]; then
    umask 002
else
    umask 022
fi
```

이 부분은 리눅스에서 파일이나 디렉터리를 새로 생성할 때 적용되는 기본 권한을 설정합니다.

리눅스에서 매우 중요한 개념입니다.

### **① UID가 199보다 큰지 확인**

```bash
if [ $UID -gt 199 ]
```

`-gt`는 greater than의 약자로 크다는 의미입니다.

즉 다음 조건입니다.

```plaintext
UID > 199
```

일반 사용자 계정인지 구분하기 위한 조건입니다.

### **② 기본 그룹과 사용자 이름 비교**

```bash
[ "`/usr/bin/id -gn`" = "`/usr/bin/id -un`" ]
```

두 명령어의 결과를 비교합니다.

| 명령어      | 의미               |
| -------- | ---------------- |
| `id -gn` | 현재 사용자의 기본 그룹 이름 |
| `id -un` | 현재 사용자의 사용자 이름   |

예를 들어:

```plaintext
id -gn → rocky
id -un → rocky
```

두 값이 같으면 조건이 참입니다.

여기서 `&&`는 AND 연산자로 양쪽 조건이 모두 참이어야 합니다.

### **③ umask 002**

```bash
umask 002
```

일반 사용자이면서 기본 그룹 이름과 사용자 이름이 같으면 umask를 002로 설정합니다.

### **④ umask 022**

```bash
umask 022
```

위 조건을 만족하지 않으면 umask를 022로 설정합니다.

### **⑤ umask 계산 방법**

기본적으로 리눅스에서 파일과 디렉터리를 생성할 때 사용하는 권한은 다음과 같습니다.

| 구분    | 기본 권한 |
| ----- | ----- |
| 일반 파일 | 666   |
| 디렉터리  | 777   |

umask는 여기서 허용하지 않을 권한을 제거합니다.

\<box border radius="lg" padding={3} gap={3}>\
&#x20; \*\*umask 022일 경우\*\*\


| 구분   | 계산        | 최종 권한 |
| ---- | --------- | ----- |
| 파일   | 666 - 022 | 644   |
| 디렉터리 | 777 - 022 | 755   |

**umask 002일 경우**

| 구분   | 계산        | 최종 권한 |
| ---- | --------- | ----- |
| 파일   | 666 - 002 | 664   |
| 디렉터리 | 777 - 002 | 775   |

\</box>\


실제로는 권한 비트를 기준으로 umask에 해당하는 비트를 제거하는 방식입니다.

권한을 확인하려면 다음 명령어를 사용합니다.

```bash
umask
```

파일 권한은 다음과 같이 확인할 수 있습니다.

```bash
ls -l
```

# **11. /etc/profile.d 디렉터리 실행**

```bash
for i in /etc/profile.d/*.sh /etc/profile.d/sh.local ; do
    if [ -r "$i" ]; then
        if [ "${-#*i}" != "$-" ]; then
            . "$i"
        else
            . "$i" >/dev/null
        fi
    fi
done
```

이 부분은 `/etc/profile`에서 상당히 중요한 기능입니다.

**/etc/profile.d 디렉터리에 있는 추가 환경설정 스크립트를 자동으로 실행하는 부분**입니다.

### **① for 반복문**

```bash
for i in /etc/profile.d/*.sh /etc/profile.d/sh.local ; do
```

다음 파일들을 순서대로 처리합니다.

```plaintext
/etc/profile.d/*.sh
/etc/profile.d/sh.local
```

`*.sh`는 확장자가 `.sh`인 모든 파일을 의미합니다.

예를 들어 다음 파일이 존재한다면:

```plaintext
/etc/profile.d/
    colorls.sh
    lang.sh
    vim.sh
    java.sh
    sh.local
```

각 파일을 차례대로 처리합니다.

### **② 파일 읽기 권한 확인**

```bash
if [ -r "$i" ]; then
```

`-r`은 해당 파일을 읽을 수 있는지 검사하는 조건입니다.

읽기 권한이 있는 파일만 처리합니다.

### **③ 대화형 셸인지 확인**

```bash
if [ "${-#*i}" != "$-" ]; then
```

조금 어려운 문법입니다.

여기서 `$-`는 현재 셸의 옵션 정보를 담고 있습니다.

대화형 Bash에서는 일반적으로 `i`라는 문자가 포함됩니다.

예를 들어:

```bash
echo $-
```

출력 예시:

```plaintext
himBH
```

여기에 `i`가 포함되어 있다면 대화형 셸입니다.

\`$

# 내용 분석한거 끝
# 내용 분석한거 끝
# 내용 분석한거 끝


```
$ cat /etc/bashrc
# /etc/bashrc

# System wide functions and aliases
# Environment stuff goes in /etc/profile

# It's NOT a good idea to change this file unless you know what you
# are doing. It's much better to create a custom.sh shell script in
# /etc/profile.d/ to make custom changes to your environment, as this
# will prevent the need for merging in future updates
# Prevent doublesourcing
if [ -z "$BASHRCSOURCED" ]; then
	BASHRCSOURCED="Y"
	
	# are we an interactive shell?
if [ "$PS1" ]; then
	if [ -z "$PROMPT_COMMAN" ]; then
		case $TERM in
		xterm*|vte*)
			if [ -e /etc/sysconfig/bash-prompt-xterm ]; then
				PROMPT_COMMAND=/etc/sysconfig/bash-prompt-xterm
			else
				PROMPT_COMMAND='printf "\033k%s@%s:%s\033\\" "${USER}" "${HOSTNAME%%.*}" "${PWD/#$HOME/\~}"'
			fi
			;;
			*)
			[ -e /etc/sysconfig/bash-prompt-default ] && PROMPT_COMMAND=/etc/sysconfig/bash-prompt-default
			;;
			esac
	fi
	# Turn on parallel history
	shopt -s histappend
	history -a
	# Turn on checkwinsize
	shopt -s checkwinsize
	[ "$PS1" = "\\s-\\v\\\$ " ] && PS1="[\u@\h \W]\\$ "
	# You might want to have e.g. tty in prompt (e.g. more virtual machines)
	# and console windows
	# If you want to do so, just add e.g.
	# if [ "$PS1" ]; then
	# 	PS1="[\u@\h:\l \W]\\$ "
	# fi
	# to your custom modification shell script in /etc/profile.d/ directory
fi
if ! shopt -q login_shell ; then # We're not a login shell
	# Need to redefine pathmunge, it gets undefined at the end of /etc/profile
	pathmunge () {
		case ":${PATH}:" in
			*:"$1":*)
		*)
			if [ "$2" = "after" ]; then
				PATH=$PATH:$1
			else
				PATH=$1:$PATH
			fi
		esac
	}

	# By default, we want umask to get set. This sets it for non-login shell.
	# Current threshold for system reserved uid/gids is 200
	# You could check uidgid reservation validity in
	# /usr/share/doc/setup-*/uidgid file
	if [ $UID -gt 199 ] && [ "`/usr/bin/id -gn`" = "`/usr/bin/id -un`" ]; then
		umask 002
	else
		umask 022
	fi

	SHELL=/bin/bash
	# Only display echoes from profile.d scripts if we are no login shell
	# and interactive - otherwise just process them to set envvars
	for i in /etc/profile.d/*.sh; do
		if [ -r "$i" ]; then
			if [ "$PS1" ]; then
				. "$i"
		else
			umask 022
		fi

		SHELL=/bin/bash
		# Only display echos from profile.d scripts if we are no login shell
		# and interactive - otherwise just process them to set envvars
		for i in /etc/profile.d/*.sh; do
			if [ -r "$i" ]; then
				if [ "$PS1" ]; then
					. "$i"
				else
					. "$i" >/dev/null
				fi
			fi
		done
		
		unset i
		unset -f pathmunge
	fi
fi
# vim:ts=4:sw=4

위 rocky linux 출력 내용들을 하나하나 자세히 해석해줘

```

# 위 내용 분석용
# 위 내용 분석용
# 위 내용 분석용
```
제시하신 출력 내용은 Rocky Linux(RHEL 계열)의 전역 Bash 셸 설정 파일인 /etc/bashrc의 전체 코드입니다. 모든 사용자가 비로그인 셸(Non-login shell)이나 대화형 셸(Interactive shell)을 실행할 때 공통으로 적용되는 프롬프트(PS1), 히스토리, 기본 권한(umask), 경로 설정 등의 규칙을 정의합니다.

1. 파일 개요 및 주의사항 (주석 영역)

bash
# /etc/bashrc
# System wide functions and aliases
# Environment stuff goes in /etc/profile
# It's NOT a good idea to change this file unless you know what you
# are doing. It's much better to create a custom.sh shell script in
# /etc/profile.d/ to make custom changes to your environment, as this
# will prevent the need for merging in future updates
코드를 사용할 때는 주의가 필요합니다.
• 역할: 시스템 전체 사용자에게 적용되는 함수(functions)와 별칭(aliases)을 정의하는 파일입니다. (환경 변수 설정은 주로 /etc/profile에 작성합니다.)
• 수정 권고: 이 파일을 직접 수정하지 말고 /etc/profile.d/ 디렉터리 아래에 custom.sh 같은 별도 스크립트 파일을 만들어 설정을 추가할 것을 권장합니다. 패키지 업데이트 시 설정 파일이 충돌하거나 덮어씌워지는 문제를 막기 위함입니다.

2. 중복 실행 방지 (Double-sourcing Prevention)

bash
# Prevent doublesourcing
if [ -z "$BASHRCSOURCED" ]; then
  BASHRCSOURCED="Y"
코드를 사용할 때는 주의가 필요합니다.
• if [ -z "$BASHRCSOURCED" ]; then: BASHRCSOURCED 변수의 문자열 길이가 0(비어 있음)인지 확인합니다.
• BASHRCSOURCED="Y": 비어 있다면 "Y" 값을 할당하여 이 파일이 이미 한 번 로드되었음을 표시합니다. 여러 설정 파일이 서로를 호출하면서 /etc/bashrc가 중복 실행되는 것을 방지합니다.

3. 대화형 셸(Interactive Shell) 전용 설정

bash
  # are we an interactive shell?
  if [ "$PS1" ]; then
코드를 사용할 때는 주의가 필요합니다.
• if [ "$PS1" ]; then: $PS1 변수(터미널 프롬프트 문자열)가 설정되어 있는지 확인합니다. 프롬프트가 있다는 것은 사용자가 직접 명령어를 입력하는 대화형 셸이라는 뜻입니다. (백그라운드 스크립트 실행 등은 비대화형 셸입니다.)

① 터미널 제목(Title) 자동 변경 (PROMPT_COMMAND)

bash
    if [ -z "$PROMPT_COMMAN" ]; then
      case $TERM in
      xterm*|vte*)
        if [ -e /etc/sysconfig/bash-prompt-xterm ]; then
            PROMPT_COMMAND=/etc/sysconfig/bash-prompt-xterm
        else
            PROMPT_COMMAND='printf "\033k%s@%s:%s\033\\" "${USER}" "${HOSTNAME%%.*}" "${PWD/#$HOME/\~}"'
        fi
        ;;
      *)
        [ -e /etc/sysconfig/bash-prompt-default ] && PROMPT_COMMAND=/etc/sysconfig/bash-prompt-default
        ;;
      esac
    fi
코드를 사용할 때는 주의가 필요합니다.
• PROMPT_COMMAND: Bash가 새로운 프롬프트($PS1)를 화면에 띄우기 직전에 매번 자동으로 실행하는 명령어를 담는 변수입니다. (참고: 출력물 상단 조건문의 $PROMPT_COMMAN은 오타가 섞여 복사되었거나 일부 버전에 존재하는 변수명 확인 구문입니다.)
• case $TERM in xterm*|vte*): 현재 터미널 종류($TERM)가 xterm이나 vte(GNOME 터미널 등) 계열인지 확인합니다.
• printf "\033k...": 별도의 설정 파일(/etc/sysconfig/bash-prompt-xterm)이 없으면 터미널 창 상단 탭 제목을 사용자명@호스트명:현재경로 형태로 실시간 업데이트합니다.
	• ${HOSTNAME%%.*}: 전체 도메인 이름에서 첫 번째 점(.) 이후를 잘라내어 짧은 호스트명만 추출합니다.
	• ${PWD/#$HOME/\~}: 현재 경로($PWD)에서 사용자 홈 디렉터리 경로($HOME)를 ~ 기호로 치환합니다.

② 명령어 히스토리 및 창 크기 동기화

bash
    # Turn on parallel history
    shopt -s histappend
    history -a
    # Turn on checkwinsize
    shopt -s checkwinsize
코드를 사용할 때는 주의가 필요합니다.
• shopt -s histappend: 터미널을 여러 개 동시에 띄워 놓고 종료할 때, 히스토리 파일(~/.bash_history)을 덮어쓰지 않고 기존 내용 뒤에 **이어서 추가(append)**하도록 설정합니다.
• history -a: 현재 세션에서 입력한 명령어 내역을 즉시 히스토리 파일에 기록합니다.
• shopt -s checkwinsize: 명령어가 끝날 때마다 터미널 창 크기를 확인하여 LINES와 COLUMNS 변수를 자동 갱신합니다. 창 크기를 조절했을 때 텍스트 줄바꿈이 깨지는 것을 방지합니다.

③ 기본 프롬프트 모양 지정 (PS1)

bash
    [ "$PS1" = "\\s-\\v\\\$ " ] && PS1="[\u@\h \W]\\$ "
코드를 사용할 때는 주의가 필요합니다.
• 프롬프트가 Bash의 날것 그대로인 기본값(bash-5.1$  형태)으로 되어 있다면, 우리가 흔히 보는 [root@rocky ~]#  또는 [user@rocky ~]$  형태로 바꿉니다.
	• \u: 현재 사용자 이름
	• \h: 호스트 이름
	• \W: 현재 작업 디렉터리의 마지막 폴더 이름 (홈 디렉터리면 ~)
	• \$: root 사용자면 #, 일반 사용자면 $ 표시

4. 비로그인 셸(Non-login Shell) 전용 설정

로그인 화면을 거치지 않고 GUI 환경에서 터미널 앱을 새로 열거나 bash 명령어로 하위 셸을 실행할 때 적용되는 구간입니다.
bash
  if ! shopt -q login_shell ; then # We're not a login shell
코드를 사용할 때는 주의가 필요합니다.
• if ! shopt -q login_shell: 현재 셸이 로그인 셸이 **아닌 경우(!)**에만 아래 블록을 실행합니다. (로그인 셸이라면 이미 /etc/profile에서 아래 작업을 처리했기 때문입니다.)

① pathmunge 함수 임시 정의

bash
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
코드를 사용할 때는 주의가 필요합니다.
• pathmunge: 환경 변수 $PATH에 새로운 실행 경로를 중복 없이 깔끔하게 추가하기 위한 도우미 함수입니다.
• 이미 $PATH에 포함된 경로(*:"$1":*)라면 아무것도 하지 않고 건너뜁니다.
• 없는 경로라면 두 번째 인자가 "after"일 때 맨 뒤에 붙이고, 그 외에는 맨 앞에 추가합니다.

② 기본 파일 생성 권한(umask) 설정

bash
    if [ $UID -gt 199 ] && [ "`/usr/bin/id -gn`" = "`/usr/bin/id -un`" ]; then
       umask 002
    else
       umask 022
    fi
코드를 사용할 때는 주의가 필요합니다.
• 새 파일이나 디렉터리를 만들 때 적용될 기본 권한 마스크(umask)를 결정합니다.
• [ $UID -gt 199 ]: 사용자 ID가 200 이상(일반 사용자 계정)이고,
• [ "/usr/bin/id -gn" = "/usr/bin/id -un" ]: 사용자의 기본 그룹 이름(id -gn)과 사용자 이름(id -un)이 같다면(User Private Group 정책),
	• umask 002: 같은 그룹 사용자에게도 쓰기 권한을 허용합니다. (파일 664, 디렉터리 775)
• 그 외의 경우(root 계정이나 시스템 계정 등):
	• umask 022: 본인만 쓰기 권한을 갖고 다른 사용자는 읽기/실행만 가능하도록 제한합니다. (파일 644, 디렉터리 755)

③ /etc/profile.d/ 내 스크립트 일괄 실행 및 정리

bash
    SHELL=/bin/bash
    # Only display echoes from profile.d scripts if we are no login shell
    # and interactive - otherwise just process them to set envvars
    for i in /etc/profile.d/*.sh; do
        if [ -r "$i" ]; then
            if [ "$PS1" ]; then
                . "$i"
            else
                . "$i" >/dev/null
            fi
        fi
    done

    unset i
    unset -f pathmunge
  fi
fi
# vim:ts=4:sw=4
코드를 사용할 때는 주의가 필요합니다.
• (참고: 질문하신 출력물 중간에 umask 022부터 if [ "$PS1" ]; then . "$i"까지 일부 줄이 터미널 복사 과정에서 중복 출력되어 있습니다.)
• for i in /etc/profile.d/*.sh; do: /etc/profile.d/ 폴더 안에 있는 모든 .sh 확장자 스크립트를 하나씩 순회합니다.
• if [ -r "$i" ]; then: 해당 파일에 읽기(-r) 권한이 있는지 확인합니다.
• if [ "$PS1" ]; then . "$i" else . "$i" >/dev/null:
	• 대화형 셸($PS1 존재)이면 . "$i" (source와 동일)로 스크립트를 실행하면서 화면 출력(echo)을 그대로 보여줍니다.
	• 비대화형 셸이면 화면 출력이 불필요하므로 >/dev/null로 버리고 환경 변수만 적용합니다.
• unset i / unset -f pathmunge: 반복문에 사용한 임시 변수 i와 임시 함수 pathmunge를 메모리에서 삭제하여 깔끔하게 마무리합니다.
• # vim:ts=4:sw=4: Vim 편집기에서 이 파일을 열 때 탭 간격(ts)과 들여쓰기 너비(sw)를 4칸으로 맞추라는 모델라인(Modeline) 주석입니다.
특정 설정(예: 프롬프트 색상/모양 변경, umask 권한 변경, 또는 /etc/profile과의 실행 순서 차이)을 직접 커스터마이징하고 싶으시다면 알려주세요. 목적에 맞는 안전한 설정 스크립트 예시를 작성해 드릴 수 있습니다.
```
# 내용 분석 끝
# 내용 분석 끝
# 내용 분석 끝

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
