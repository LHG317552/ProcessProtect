# 웹 메일 차단 시스템 엔진 전용 프로세스 보호 드라이버(ProcessProtect)
-  해당 솔루션은 Visual Studio 2022 기반으로 구성된 솔루션입니다.

### 드라이버에서 제공하는 기본적인 기능
 - common.h 에 정의된 배열내의 파일명들 중, exe 확장자 파일의` 프로세스 종료를 방지(작업관리자로 테스트 가능)
 - common.h 에 정의된 배열내의 파일명을 가진 모든 확장자 파일을 보호
 - 드라이버 서비스 종료 및 삭제 사용자가 임의로 종료할 수 없도록 하되,
 - 관리자에게 제공되는 특정 프로그램으로만 종료되도록 하는 기능 제공 (MakeProcessProtectStoppeable 프로젝트 README.md 참조)
### 솔루션 열기 전 준비사항
- Visual Studio 2022 설치
- Visual Studio Installer -> Desktop Development with C++ 워크로드 설치 
#### 워크로드 설치시 참고
- https://learn.microsoft.com/ko-kr/cpp/build/walkthrough-creating-and-using-a-dynamic-link-library-cpp?view=msvc-170
- [개별 구성 요소] -> [Windows 10 OR 11 SDK(원하는 버전)] 설치
- WDK 설치 (참고: https://learn.microsoft.com/ko-kr/windows-hardware/drivers/other-wdk-downloads)

#### 솔루션 여는 법
- Visual Studio 2022 시작 -> 프로젝트 또는 솔루션 열기 -> 프로젝트 폴더내의 ProcessProtect.sln 열기

#### 솔루션 빌드 하는 법
- 프로젝트 -> 속성 -> 링커 -> 명령줄 -> 추가옵션칸에 "/integritycheck "입력 후 저장
- 개발자 PowerShell에 "msbuild ProcessProtect.sln /p:Configuration=Release,Platform=x64" 입력
- 이대로 했을 때 안되면 메일 부탁드립니다.(gusrldlqslek@gmail.com)

#### 빌드 종료 후 결과물 위치
- C:\Users\{사용자 이름}\source\repos\ProcessProtect\x64\Release\ProcessProtect.sys
#### 테스트 방법
윈도우 고급 시작으로 들어가서 서명안함 옵션으로 재시작
-> 관리자 커맨드창 열기
# 드라이버 설치
-> rundll32.exe setupapi,InstallHinfSection DefaultInstall 132 C:\Path\To\$ProcessProtect.inf
-> sc config start= auto
# 드라이버 실행
-> sc start ProcessProtect

# 드라이버 상태 확인
-> sc query ProcessProtect

# 드라이버 중지
-> sc stop ProcessProtect

# 드라이버 삭제
-> sc delete ProcessProtect
