# Windows 10.0.1 / Android 1.1.1

**Windows**에서 긴 스트리밍 재생 목록을 처리할 때 메모리 사용을 줄였습니다. 브라우저에서 확인한 제목과 길이를 재사용하고, 여러 항목을 다시 받을 때 목록을 한 번에 갱신합니다. YouTube 영상 병합이나 디스크 오류가 생겼을 때 같은 영상을 다시 받던 문제와 업데이트 실패 후 임시 파일이 재시도를 막던 문제를 고쳤습니다.

**Android**에서 여러 주소를 한꺼번에 추가하거나 다시 받을 때 대기열을 한 번만 저장합니다. 바뀐 카드만 갱신하고, 동시 요청 수를 바꾸면 목록에 바로 표시합니다. 업데이트 파일 검증 중 오류가 나면 임시 파일을 정리합니다.

## 업데이트 방법

앱에서 **앱 업데이트**를 누르세요. 자동 확인을 켠 경우 앱 시작 시 하루 한 번 확인합니다. 설치 전에는 진행 중인 저장을 마쳐 주세요.

- **Windows**에서 수동으로 적용하려면 앱을 닫고 [패치 ZIP](https://github.com/gogokohkjh1-ai/paw-downloader-updates/releases/download/v10.0.1/PawDownloader-Windows-x64-v10.0.1-update.zip) 안의 PawDownloader 폴더에서 파일 5개를 기존 설치 폴더에 덮어쓰세요. 기존 도구와 설정은 유지하세요. 처음 설치하려면 별도 전체 패키지가 필요합니다.
- **Android**에서 앱 내 업데이트가 진행되지 않으면 [ARM64 APK](https://github.com/gogokohkjh1-ai/paw-downloader-updates/releases/download/v10.0.1/PawDownloader-Android-arm64-v1.1.1.apk)를 열어 시스템 설치 화면에서 승인하세요. 설정과 목록을 유지하려면 기존 앱을 지우지 마세요. [GPL 소스 ZIP](https://github.com/gogokohkjh1-ai/paw-downloader-updates/releases/download/v10.0.1/PawDownloader-Android-v1.1.1-source.zip)에 빌드 안내를 포함했습니다.

PC는 격리한 10.0.0 복사본에서 패치 적용과 설정 보존을 확인했습니다. Android는 1.1.0의 버전 비교·파일 검사와 기존 APK 서명 일치를 확인했습니다. 실제 PC 앱 재시작과 갤럭시 S25 울트라 설치는 미시험입니다.
