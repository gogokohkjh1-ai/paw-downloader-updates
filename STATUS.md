# Paw Downloader 배포 상태

갱신일: 2026-12-09 (Asia/Seoul).

- 목적: Windows PC와 Android ARM64 앱 업데이트 배포. 최신 Release: v10.0.0 (Windows 10.0.0 / Android 1.1.0, versionCode 2).
- 설치: Release의 PC 패치는 기존 설치 폴더에 적용. Android APK는 기존 앱을 삭제하지 않고 같은 서명으로 설치. 구버전에는 이번 버전을 먼저 설치해야 이후 앱 안에서 업데이트를 확인할 수 있음.
- 최근 변경: HIG 원칙을 참고한 UI와 하루 1회 앱·엔진 업데이트 확인. 앱 설치는 승인 후 실행, Android는 시스템 확인 필요. 자동 확인은 설정에서 끌 수 있음.
- 공개 상태: 2026-12-09 사용자 승인으로 공개 배포 저장소 생성, Release를 latest로 게시. 기존 PC 소스 저장소는 별도 비공개 유지.
- 이번 직접 확인: 공개 latest manifest와 Release 첨부 9개를 인증 없이 다시 받아 크기·SHA-256 일치 확인. 실제 Windows 앱의 원격 Check/Download/Verify 코드도 통과(설치 미실행). PC 업데이트 4개 검사 재실행 통과. APK 도움말 갱신 빌드·기존 서명 인증서·DEX/네이티브 코드 동일성·16KB 정렬 확인.
- 이전 시험: UI 24개, Android 단위 20개·통합 11개 등은 2026-10-25 기록. 이번 공개 배포에서 모두 재실행한 것은 아님.
- 미확인: 실제 S25/One UI, 후속 버전의 Android 시스템 설치 및 실제 PC 앱 교체/재시작, 외부 전체 영상 저장·실제 PC 종료.
- 해시 안내: SHA256SUMS.txt는 Release 첨부 파일 기준. 이 저장소의 STATUS.md는 게시 후 검증 내용을 계속 갱신하므로 Release의 상태 스냅샷과 다를 수 있음.
- 선택적인 다음 작업: 친구 기기 설치·사이트별 피드백, 후속 버전 실제 업데이트 확인.
