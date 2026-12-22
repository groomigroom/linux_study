# umask
```
시스템 상에 파일 및 디렉토리를 생성할 때 참조하는 값.
허가권을 지정하기 위해 사용하며 기본 허가권 - umask 결과 값을
허가권으로 지정함
```
| r | w | x |
| --- | --- | --- |
| 읽기 | 쓰기 | 실행 |

- 파일의 기본 허가권: 666 (rw-rw-rw-)
- 디렉토리의 기본 허가권: 777(rwxrwxrwx)

-------------

# -S

```
$ umask -S
```
* -S 옵션 사용 시, 부여되야할 권한을 symbolic으로 표현한다.

```
Rocky Linux 
(https://www.google.com/search?kgmid=%2Fg%2F11n06bvk58&q=rocky+linux%EC%97%90%EC%84%9C+umask+-S%EC%9D%98+%EC%9D%98%EB%AF%B8%3F+rocky+linux)
에서 umask -S는 새로 생성되는 파일이나 디렉터리에 실제로 부여될 기본 권한을 문자(Symbolic) 형태로 보여주는 명령어입니다. 
[1] (https://b1jou39.tistory.com/118), [2] (https://jjeongil.tistory.com/1630)
```
## 핵심 차이점
```
일반 umask와 -S 옵션의 출력 방식은 정반대 개념입니다. 
[1] (https://jjeongil.tistory.com/1630)
• umask (기본 출력): 기본 최대 권한(파일 666, 디렉터리 777)에서 제거(제한)할 권한을 8진수 숫자로 보여줍니다.
• umask -S (Symbolic 출력): 계산이 끝난 뒤 최종적으로 허용될 권한을 u(소유자), g(그룹), o(기타 사용자)와 rwx 기호로 직관적으로 보여줍니다. 
[1] (https://b1jou39.tistory.com/118), [2] (https://jjeongil.tistory.com/1630), [3] (https://proengineer.tistory.com/241)
```
## 계정별 출력 예시 (Rocky Linux 기본값)

```
계정 구분	umask (제거할 권한)	umask -S (부여될 권한)	새 디렉터리 권한	새 파일 권한 (실행 x 제외)
root 계정	0022	u=rwx,g=rx,o=rx	755 (rwxr-xr-x)	644 (rw-r--r--)
일반 사용자	0002	u=rwx,g=rwx,o=rx	775 (rwxrwxr-x)	664 (rw-rw-r--)
```
--------------------
--------------------
--------------------
# root 계정의 umask 값
* root 계정의 umask 값은 0022이다.
* 새 파일 생성 시, 허가권: 644(rw-r--r--)
* 새 디렉토리 생성 시, 허가권: 755(rwxr-xr-x)

```

리눅스에서 umask가 0022일 때 새 파일은 644(rw-r--r--), 
새 디렉터리는 755(rwxr-xr-x)가 되는 이유는 기본 최대 권한에서 
umask에 지정된 권한 비트를 빼서(마스크 처리해서) 결정되기 때문입니다. 
[1] (https://wikidocs.net/337918), [2] (https://b1jou39.tistory.com/118)

1. 출발점이 되는 기본 최대 권한

• 파일: 666 (rw-rw-rw-) — 보안상 기본적으로 실행(x) 권한을 주지 않습니다.
• 디렉터리: 777 (rwxrwxrwx) — 경로 탐색을 위해 실행(x) 권한이 기본 포함됩니다. 
[1] (https://wikidocs.net/337918), [2] (https://b1jou39.tistory.com/118)

2. 0022가 의미하는 것

앞의 0은 특수 권한(setuid/setgid/sticky) 자리이고, 뒤의 022가 소유자 / 그룹 / 기타 
사용자에게서 끌 권한입니다. [1] (https://wikidocs.net/337918), [2] (https://proengineer.tistory.com/241)
• 소유자(u): 0 (제거 없음)
• 그룹(g): 2 (-w-, 쓰기 권한 제거)
• 기타(o): 2 (-w-, 쓰기 권한 제거) [1] (https://whitewing4139.tistory.com/73)

3. 실제 계산 과정

• 파일: 666 - 022 = 644 (rw-r--r--) — 그룹과 기타 사용자의 쓰기 권한이 빠집니다.
• 디렉터리: 777 - 022 = 755 (rwxr-xr-x) — 역시 그룹과 기타 사용자의 쓰기 권한만 빠집니다. 
[1] (https://wikidocs.net/337918), [2] (https://whitewing4139.tistory.com/73)

4. 주의할 점(단순 뺄셈 함정)

0022처럼 겹치는 비트가 없을 때는 뺄셈 결과가 같아 보이지만, 엄밀히는 비트 연산(기본권한 & ~umask)입니다. 
예를 들어 umask가 033일 때 파일에서 666 - 033처럼 단순 뺄셈을 하면 엉뚱한 값이 나올 수 있으므로, 
"해당 비트를 끈다"는 개념으로 이해해 두는 게 안전합니다. 
[1] (https://wikidocs.net/337918), [2] (https://b1jou39.tistory.com/118), [3] (https://proengineer.tistory.com/241)
참고로 Rocky Linux UMASK 기본 허가권 정리 글에서도 root(0022)와 일반 사용자(0002)의 기본 생성 권한 차이와 
계산 시 주의점을 함께 다루고 있습니다. [1] (https://b1jou39.tistory.com/118)
원하시면 umask 0027·0077 같은 실무 값의 계산 예시나, 특수 권한 비트가 섞일 때의 동작도 이어서 정리해 드릴게요.
```

* https://b1jou39.tistory.com/118
* 일단 이거 정리하다맘
