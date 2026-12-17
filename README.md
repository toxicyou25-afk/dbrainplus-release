# 디브레인 플러스 Classic

Classic Windows 설치 파일과 업데이트 파일을 배포하는 저장소입니다.

**최신 Stable: 1.2.7** · [설치 파일 다운로드](https://github.com/toxicyou25-afk/dbrainplus-release/releases/download/v1.2.7/DBrainPlusClassic_Setup_1.2.7.exe) · [릴리스 안내](https://github.com/toxicyou25-afk/dbrainplus-release/releases/tag/v1.2.7)

## 설치 또는 Classic 1.1에서 업그레이드

1. Releases 페이지에서 `DBrainPlusClassic_Setup_<버전>.exe`를 다운로드합니다. 처음 설치하거나 Classic 1.1에서 업그레이드할 때는 **Setup EXE**를 사용하세요. Patch ZIP은 설치된 Classic의 앱 내 업데이트용입니다.
2. 실행 중인 Classic을 종료합니다.
3. Setup을 현재 직원 Windows 계정에서 실행하고, UAC가 나오면 같은 계정으로 승인합니다. 다른 계정으로 “다른 사용자로 실행”하면 해당 직원 프로필에 설치되지 않습니다. 현재 계정으로 설치 권한을 받을 수 없다면 IT에 문의하세요.
4. Setup에는 WebView2와 .NET 10 Desktop Runtime 오프라인 설치 파일이 포함되어 있습니다. 필요한 구성 요소는 설치기가 확인하므로 미리 따로 내려받을 필요가 없습니다.
5. 재부팅 안내가 표시되면 재부팅한 뒤 같은 Setup을 다시 실행합니다. 설치 후 앱이 자동으로 열리지 않으면 시작 메뉴 또는 바탕화면에서 Classic을 실행해 버전을 확인하세요.

## 기존 자료

- Classic 1.1 자료는 `%LOCALAPPDATA%\DBrainPlus`에 보존됩니다.
- Classic 1.2 자료는 `%LOCALAPPDATA%\DBrainPlusClassic`을 사용합니다.
- 1.1 자료는 새 Classic 경로로 자동 이전되지 않습니다. 기존 폴더를 삭제하지 마세요. 이전 자료를 새 설치에서 사용해야 하면 IT에 문의해 승인된 이전 방법을 확인하세요.

## 업데이트

- Classic 1.1 사용자는 먼저 이 페이지의 Setup EXE로 Classic 1.2를 수동 설치해야 합니다.
- Classic 1.2 이상을 정상 사용 중이라면 다시 설치할 필요가 없습니다. 앱 실행 시 업데이트 안내가 표시되면 ‘지금 업데이트’를 선택하세요. 처음 설치하거나 이전 설치에 실패한 경우에는 위의 Setup EXE를 사용하세요.
- 다음 버전이 설치되면 앱에서 현재 버전을 확인하세요. 업데이트는 사용자 승인 후 적용됩니다.

## 다운로드 확인과 Windows 경고

- 각 Release에 함께 게시된 `.sha256` 파일의 값과 다운로드한 Setup 또는 Patch 파일의 SHA-256을 비교할 수 있습니다.
- Setup EXE는 Authenticode 서명되지 않았습니다. Windows SmartScreen 경고가 나타날 수 있습니다. SHA-256이 릴리스의 값과 일치하는지 확인하고, 조직 보안 정책이 실행을 막으면 임의로 우회하지 말고 IT에 문의하세요.
