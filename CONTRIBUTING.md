# UptimeWatch에 기여하기 · Contributing

[한국어 안내](README.md) · [English guide](README.en.md) · [변경 이력](CHANGELOG.md)

한국어나 영어로 작성해 주세요. 설치를 끝내지 못했더라도 어느 단계에서 막혔는지 알려 주시면 도움이 됩니다.

Reports and pull requests are welcome in Korean or English. An incomplete installation is useful feedback too.

## 어디에 남기나요? · Choose a form

| 목적 / Goal | 도움이 되는 정보 / What helps |
| --- | --- |
| [사용 후기 / Field report](https://github.com/YuLang0/uptimewatch/issues/new?template=usage.yml) | 어디까지 진행했는지, 실제로 도움이 된 부분과 불편했던 점을 적어 주세요. Tell us how far you got and what changed for you. |
| [오류 신고 / Bug](https://github.com/YuLang0/uptimewatch/issues/new?template=bug.yml) | 버전, 재현 순서, 기대한 결과와 실제 결과를 적어 주세요. Include the revision, steps and expected vs. actual results. |
| [기능 제안 / Feature](https://github.com/YuLang0/uptimewatch/issues/new?template=feature.yml) | 어떤 작업을 하다가 무엇이 어려웠는지 알려 주세요. Describe your task and the obstacle. |

[기존 이슈](https://github.com/YuLang0/uptimewatch/issues?q=is%3Aissue)를 먼저 확인하세요. 같은 문제가 있다면 환경과 재현 여부를 댓글로 덧붙여 주세요.
공개 이슈에는 비밀번호, 토큰, 이메일, 사이트 주소, IP, 원본 로그, `.env` 또는 취약점 세부 내용을 올리지 마세요. 스크린샷은 민감한 부분을 가려 주세요.

Check existing issues first. Keep credentials, email addresses, monitored URLs, IP addresses, raw logs, environment files and vulnerability details out of public posts. Redact screenshots. For a security issue, use GitHub's private reporting option if it is available.

## 첫 사용 후기 · First run

1. [빠른 시작](README.md#3-빠른-시작-docker-compose) 또는 [English quick start](README.en.md#run-locally)를 따라 두 상태 확인 주소를 열어 보세요. Check both the API and worker.
2. 자신이 관리하거나 허가받은 사이트 하나를 추가하고 결과를 확인하세요. Add one website you have permission to monitor and look for a result.
3. 첫 검사 후 계속 사용한다면 원래 이슈에 사용 기간과 실제로 도움이 된 점을 추가해 주세요. If you keep using it, update the same issue with the time period and a concrete outcome.

## 코드와 문서 수정 · Propose a change

저장소를 포크하고 한 가지 문제를 다루는 브랜치를 만들어 주세요. 아래 명령은 본인의 포크를 복제한 폴더에서 실행합니다.
Create a branch in your fork. Keep each pull request focused on one problem.

```sh
git switch -c fix/monitor-form
```

문서만 변경했다면 링크, 화면 표시와 명령을 확인해 주세요. 기능을 고쳤다면 수정 전 문제를 재현하는 테스트와 실행 결과를 함께 남겨 주세요.
For documentation, check links, UI labels and examples. For a fix, include a regression test when practical. In the PR, describe what you tested and what you could not verify.

## 테스트 · Testing

**전용 테스트 DB만 사용하세요.** 백엔드 테스트는 스키마를 지우고 다시 만듭니다. E2E도 테스트 DB를 초기화합니다.
운영 DB나 개발 데이터가 있는 DB를 연결하지 마세요.

**Use disposable databases only.** The backend suite drops and recreates the schema. E2E resets its database too.
Use Python 3.12, Node.js 22 and PostgreSQL 16, as in [CI](.github/workflows/ci.yml). Run each block from the repository root in Bash (Linux, macOS or WSL2).

### 프론트엔드 · Frontend

```bash
cd frontend
npm ci
npx tsc -b
npm test
npx vite build
```

### 백엔드 · Backend

로컬 PostgreSQL에 테스트 전용 사용자와 해당 사용자가 소유한 빈 DB `uptimewatch_test`를 준비하세요.
Use a dedicated local role that owns an empty `uptimewatch_test` database. The connection string below matches the disposable local CI setup.

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
export DATABASE_URL=postgresql+asyncpg://uptimewatch:uptimewatch@localhost:5432/uptimewatch_test
ruff check app tests
pytest -q
```

### 브라우저 테스트 · End-to-end tests

위 두 단계의 의존성을 설치하고 별도의 빈 DB `uptimewatch_e2e`를 준비하세요. [실행 스크립트](frontend/e2e/start-backend.sh)가 로컬 DB 연결을 지정합니다.
Install both dependency sets first. The runner expects a second disposable database named `uptimewatch_e2e` on localhost port 5432, owned by the same local role. It starts a mock target, API, worker and web app automatically.

```bash
cd frontend
npx playwright install chromium
npx playwright test
```

기존 [테스트 결과](TEST_RESULTS.md)는 과거 실행 기록입니다. 이번 변경의 결과와 구분해 주세요.
When opening your PR, report the current run separately from historical results.
