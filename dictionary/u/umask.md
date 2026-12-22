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

```
$ umask -S
```
* -S 옵션 사용 시, 부여되야할 권한을 symbolic으로 표현한다.

Rocky Linux (https://www.google.com/search?kgmid=%2Fg%2F11n06bvk58&q=rocky+linux%EC%97%90%EC%84%9C+umask+-S%EC%9D%98+%EC%9D%98%EB%AF%B8%3F+rocky+linux)에서 umask -S는 새로 생성되는 파일이나 디렉터리에 실제로 부여될 기본 권한을 문자(Symbolic) 형태로 보여주는 명령어입니다. [1] (https://b1jou39.tistory.com/118), [2] (https://jjeongil.tistory.com/1630)

핵심 차이점

일반 umask와 -S 옵션의 출력 방식은 정반대 개념입니다. [1] (https://jjeongil.tistory.com/1630)
• umask (기본 출력): 기본 최대 권한(파일 666, 디렉터리 777)에서 제거(제한)할 권한을 8진수 숫자로 보여줍니다.
• umask -S (Symbolic 출력): 계산이 끝난 뒤 최종적으로 허용될 권한을 u(소유자), g(그룹), o(기타 사용자)와 rwx 기호로 직관적으로 보여줍니다. [1] (https://b1jou39.tistory.com/118), [2] (https://jjeongil.tistory.com/1630), [3] (https://proengineer.tistory.com/241)

계정별 출력 예시 (Rocky Linux 기본값)


계정 구분	umask (제거할 권한)	umask -S (부여될 권한)	새 디렉터리 권한	새 파일 권한 (실행 x 제외)
root 계정	0022	u=rwx,g=rx,o=rx	755 (rwxr-xr-x)	644 (rw-r--r--)
일반 사용자	0002	u=rwx,g=rwx,o=rx	775 (rwxrwxr-x)	664 (rw-rw-r--)

계정별 출력 예시 (Rocky Linux 기본값)스프레드시트로 내보내기
(※ 일반 파일은 보안을 위해 기본적으로 실행 권한(x)이 빠진 상태로 생성됩니다.) [1] (https://proengineer.tistory.com/241), [2] (https://storys-k.tistory.com/40)
혹시 특정 기본 권한 설정 변경(예: 파일 생성 시 타인 읽기 차단)이나 영구 적용 방법이 필요하시면 알려주세요. 목표에 맞는 설정값과 명령어를 안내해 드릴 수 있습니다.
