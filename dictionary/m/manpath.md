```
리눅스에서 manpath는 man 명령어가 매뉴얼 페이지를 찾을 때 참조하는 검색 경로(디렉터리 목록)를 결정하고
출력하는 명령어예요. 자세한 매뉴얼은 manpath(1) 매뉴얼 페이지에서 확인할 수 있어요.
[1] (https://man.archlinux.org/man/manpath.1.ko), [2] (https://man.archlinux.org/man/manpath.5.ko), 
[3] (https://gaksu.tistory.com/entry/3%EC%9E%A5-%EB%A6%AC%EB%88%85%EC%8A%A4%EC%9D%98-%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4-1)
```

# 기본 사용법

```bash
manpath
```
실행하면 콜론(:)으로 구분된 경로 목록이 나옵니다(예: /usr/local/man:/usr/share/man). 

[1] (https://molrayo.tistory.com/entry/Linux-manpath-man%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%9C%84%EC%B9%98%EB%B0%8F-%EA%B2%BD%EB%A1%9C%EA%B2%80%EC%83%89), 

[2] (https://man.archlinux.org/man/manpath.5.ko)

# 자주 쓰는 활용
```
• 디버깅/확인용 옵션: -d(디버그 출력), -q(경고 숨김), -c(캐시/설정 관련 동작 등 환경에 따라 지원)처럼 manpath --help로 배포판별 옵션을 확인해 보세요.
• 특정 명령어의 실제 man 파일 위치 찾기: manpath는 검색 경로를 보여주고, 개별 파일 위치까지 보려면 man -w <명령어>나 whereis <명령어>를 함께 쓰는 편이 편해요.
• $MANPATH 환경 변수와 관계: $MANPATH가 설정되어 있으면 manpath는 기본 경로를 계산하기보다 그 값을 우선으로 출력/사용해요. 설정 규칙은 manpath(5) 설정 규칙에 정리되어 있습니다. 
[1] (https://man.archlinux.org/man/manpath.1.ko), [2] (https://man.archlinux.org/man/manpath.5.ko), 
[3] (https://molrayo.tistory.com/entry/Linux-manpath-man%ED%8E%98%EC%9D%B4%EC%A7%80-%EC%9C%84%EC%B9%98%EB%B0%8F-%EA%B2%BD%EB%A1%9C%EA%B2%80%EC%83%89),
[4] (https://gaksu.tistory.com/entry/3%EC%9E%A5-%EB%A6%AC%EB%88%85%EC%8A%A4%EC%9D%98-%EA%B8%B0%EB%B3%B8%EB%AA%85%EB%A0%B9%EC%96%B4-1)
```
```bash
# 기본 경로 앞에 추가
export MANPATH="/opt/custom/man:"

# 기본 경로 뒤에 추가
export MANPATH=":/opt/custom/man"

# 기본 경로 대신 덮어쓰기 (해제하려면 unset MANPATH)
export MANPATH="/opt/custom/man"
```

# 언제 쓰면 좋나
```
• 직접 빌드해 설치한 프로그램의 man 페이지가 man <이름>으로 안 뜰 때 경로에 포함됐는지 점검할 때
• 셸 초기화 파일(~/.bashrc 등)에서 MANPATH를 꼬이게 설정했는지 확인할 때
지금 겪고 있는 상황을 알려주시면 더 정확히 맞춰드릴게요:
• 안 뜨는 명령어 이름이나 설치 경로
• 배포판 (예: Ubuntu, Arch, RHEL 계열)
• 환경 변수 (echo $MANPATH, echo $PATH 출력)
```
