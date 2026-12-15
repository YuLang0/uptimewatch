# 변경 이력 · Change history

[한국어 안내](README.md) · [English guide](README.en.md) · [전체 커밋](https://github.com/YuLang0/uptimewatch/commits/main/)

날짜는 한국 시간 기준입니다. 아래 기록은 저장소의 변경 내역이며, 별도로 배포한 버전만 버전 번호를 붙입니다.

## 미출시 · Unreleased

- YuLang0이 권리를 가진 코드와 문서에 [MIT 라이선스](LICENSE)를 추가했습니다.
- [영문 안내](README.en.md)와 Windows PowerShell 설치 절차를 추가했습니다. 처음 설치할 때 비밀값 두 개를 따로 만들고 기존 설정 파일은 보존합니다.
- [기여 안내](CONTRIBUTING.md), 오류 신고·기능 제안·사용 후기 양식과 풀 리퀘스트 양식을 추가했습니다.

## 2026-10-29

- 외부 모니터링 도구가 `HEAD` 요청으로도 서버 상태를 확인할 수 있습니다. 검사 작업자 확인용 `/api/health/worker`를 추가했습니다. [`c7e6582`](https://github.com/YuLang0/uptimewatch/commit/c7e6582c82f97897f852448c8473287ee07e41fa)
- Oracle Cloud 배포 안내에 서버 사양 선택과 사용량 확인 방법을 보완했습니다. [`ae4cbab`](https://github.com/YuLang0/uptimewatch/commit/ae4cbab6e9b69ecbea6426adb8f0b170bec9ed12)

## 2026-10-28

- 도메인을 지정해 HTTPS로 배포하는 옵션과 서버 초기 설정 스크립트를 추가했습니다. [`ffcc88b`](https://github.com/YuLang0/uptimewatch/commit/ffcc88ba7a692048e18f78e792d7cbcb55260914)
- Windows에서 받은 셸 스크립트도 LF 줄바꿈을 유지하도록 설정했습니다. [`61a47b0`](https://github.com/YuLang0/uptimewatch/commit/61a47b0654453579e34d5d7af67f46c3d4a2d92e)
- GitHub Actions에서 백엔드, 프론트엔드, 브라우저 테스트와 Docker 빌드를 실행하도록 구성했습니다. [`503e366`](https://github.com/YuLang0/uptimewatch/commit/503e3669d52d10e39272096c9e4925cc01513d2c)
- HTTP 및 HTTPS 검사, 장애·복구 알림, 가동률 통계, 공개 상태 페이지를 포함한 첫 코드를 등록했습니다. [`4b77258`](https://github.com/YuLang0/uptimewatch/commit/4b77258bbeef42d08a1a436a2759f4ac329a1916)
