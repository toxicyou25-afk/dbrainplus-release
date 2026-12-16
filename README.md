# 디브레인 플러스 Classic

Classic Windows 설치 파일과 업데이트 파일을 배포하는 저장소입니다.

**최신 Stable 다운로드:** [GitHub Releases](https://github.com/toxicyou25-afk/dbrainplus-release/releases/latest)

## 어떤 파일을 받아야 하나요?

- **처음 설치하거나 1.1을 쓰고 있다면** 위 최신 Stable 페이지 아래의 **Assets**에서 이름이 `DBrainPlusClassic_Setup_`으로 시작하고 `.exe`로 끝나는 파일 하나를 받으세요. 예: `DBrainPlusClassic_Setup_1.2.6.exe`. ZIP, JSON, SHA256 파일은 설치 파일이 아닙니다.
- **이전 안내의 1.2.0 설치가 실패했다면** 기존 설치 파일 대신 위 최신 Stable 페이지에서 Setup을 새로 받으세요. 1.2.6에는 기존 자료나 이전 설치 흔적 때문에 설치가 중단되던 문제의 수정이 포함됐습니다. 자료 폴더나 레지스트리를 직접 지우지 마세요.
- **이미 Classic 1.2가 실행된다면** 우선 앱 안의 업데이트 안내를 따르세요. 1.2.5.1 적용에 실패했다면 앱에서 더 최신 버전이 표시되는지 확인하세요.
- 다시 실패하면 사용 중인 버전, 설치 파일 이름, 오류 문구를 담당자에게 알려 주세요. 화면을 보낼 때는 개인 정보와 업무 자료를 가려 주세요.

## 설치 또는 Classic 1.1에서 업그레이드

1. 최신 Setup EXE를 다운로드합니다. 1.1은 직접 삭제하지 마세요. 설치기가 기존 1.1 설치를 확인하면 공식 제거 절차를 진행합니다.
2. 실행 중인 Classic을 종료합니다.
3. Setup을 현재 직원 Windows 계정에서 실행하고, UAC가 나오면 같은 계정으로 승인합니다. 다른 계정으로 “다른 사용자로 실행”하면 해당 직원 프로필에 설치되지 않습니다. 현재 계정으로 설치 권한을 받을 수 없다면 IT에 문의하세요.
4. 설치가 끝나면 시작 메뉴 또는 바탕화면의 Classic 바로가기를 실행하고 앱 화면의 버전을 확인합니다. 설치기는 WebView2 Runtime을 확인하고, 없으면 설치를 시도합니다.
5. 설치기가 .NET 10 Desktop Runtime이 없다고 안내하면 [Microsoft .NET 10 다운로드](https://dotnet.microsoft.com/download/dotnet/10.0)에서 Desktop Runtime을 설치한 뒤 Classic을 다시 실행하세요.

## 기존 자료

- Classic 1.1 자료는 `%LOCALAPPDATA%\DBrainPlus`에 보존됩니다.
- Classic 1.2 자료는 `%LOCALAPPDATA%\DBrainPlusClassic`을 사용합니다.
- 1.1 자료는 새 Classic 경로로 자동 이전되지 않습니다. 기존 폴더를 삭제하지 마세요. 이전 자료를 새 설치에서 사용해야 하면 IT에 문의해 승인된 이전 방법을 확인하세요.

## 업데이트

- Classic 1.1 사용자는 먼저 이 페이지의 Setup EXE로 Classic 1.2를 수동 설치해야 합니다.
- Classic 1.2는 새 버전을 자동으로 확인하고 업데이트 파일(Patch ZIP)을 내려받습니다. 안내가 나오면 지금 적용하거나 나중으로 미룰 수 있습니다.
- 다음 버전이 설치되면 앱에서 현재 버전을 확인하세요. 업데이트는 사용자 승인 후 적용됩니다.

## 다운로드 확인과 Windows 경고

- 각 Release에 함께 게시된 `.sha256` 파일의 값과 다운로드한 Setup 또는 Patch 파일의 SHA-256을 비교할 수 있습니다.
- 앱은 업데이트 안내 파일과 Patch ZIP의 서명을 검증합니다. 이 검증은 Windows에서 설치 파일의 게시자를 확인하는 절차와 별개입니다.
- Setup EXE는 Authenticode 서명되지 않았습니다. Windows SmartScreen 경고가 나타날 수 있습니다. SHA-256이 릴리스의 값과 일치하는지 확인하고, 조직 보안 정책이 실행을 막으면 임의로 우회하지 말고 IT에 문의하세요.
