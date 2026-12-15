# UptimeWatch

[한국어](README.md) · **English** · [Contributing](CONTRIBUTING.md) · [Change history](CHANGELOG.md) · [MIT license](LICENSE)

[![CI](https://github.com/YuLang0/uptimewatch/actions/workflows/ci.yml/badge.svg)](https://github.com/YuLang0/uptimewatch/actions/workflows/ci.yml)

UptimeWatch checks websites you manage, records response times and TLS certificate expiry, and alerts you when consecutive checks fail. You can share a status page without giving visitors access to your dashboard. The application interface is in Korean. The guide below includes the labels you will see.

[Run locally](#run-locally) · [Share your experience](https://github.com/YuLang0/uptimewatch/issues/new?template=usage.yml) · [Report a bug](https://github.com/YuLang0/uptimewatch/issues/new?template=bug.yml) · [Request a feature](https://github.com/YuLang0/uptimewatch/issues/new?template=feature.yml)

| Dashboard | One monitor | Public status page |
| --- | --- | --- |
| ![Dashboard with monitor status](docs/screenshots/dashboard-light.png) | ![Response times in dark mode](docs/screenshots/monitor-dark.png) | ![Status page with selected monitors](docs/screenshots/public-status-light.png) |

## Run locally

Install Git and Docker with Compose v2. Start Docker. From a terminal, clone the repository and pick **one** of the two setup paths below. If you already have a checkout, start in the directory that contains `docker-compose.yml`.

```sh
git clone https://github.com/YuLang0/uptimewatch.git
cd uptimewatch
docker compose version
```

### Linux, macOS or Windows with WSL2

You need Bash, curl and either Python 3 or OpenSSL. On a fresh install, the script generates the database password and app secret, builds the images and checks the API. If you already have an `.env` file, review it first. The script reuses it.

```bash
bash scripts/setup.sh
```

### Windows PowerShell

For a new installation, run this block once. It generates two independent secrets and refuses to overwrite an existing `.env`. Keep the file private. If you already have one, check both secrets before starting the containers.

```powershell
# PowerShell, in the repository root
if (Test-Path -LiteralPath .env) { throw 'An .env file already exists. Keep it and review its settings.' }
$envText = Get-Content -LiteralPath .env.example -Raw -Encoding UTF8 -ErrorAction Stop
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try {
    foreach ($key in 'POSTGRES_PASSWORD', 'SECRET_KEY') {
        $bytes = [byte[]]::new(32)
        $rng.GetBytes($bytes)
        $hex = [BitConverter]::ToString($bytes).Replace('-', '').ToLowerInvariant()
        $envText = $envText -replace "(?m)^$key=[^\r\n]*", "$key=$hex"
    }
    $data = [Text.Encoding]::UTF8.GetBytes($envText)
    $file = [IO.File]::Open((Join-Path $PWD '.env'), 'CreateNew', 'Write')
    try { $file.Write($data, 0, $data.Length) } finally { $file.Dispose() }
} finally { $rng.Dispose() }
```

Check the configuration before building. If the first command fails, resolve the error before continuing.

```powershell
docker compose config -q
docker compose up -d --build
docker compose ps
```

### Check your first website

1. Open the [API and database check](http://localhost:8080/api/health) and the [worker check](http://localhost:8080/api/health/worker). Both should return `{"status":"ok"}`. The worker may need a moment to report its first heartbeat.
2. [Create a local account](http://localhost:8080/register), then open [새 모니터 (New monitor)](http://localhost:8080/monitors/new). Enter a name and a public HTTP or HTTPS URL you own or have permission to monitor. Keep credentials and access tokens out of the URL.
3. Keep the default five-minute interval and **저장 후 바로 검사 시작** (start checking on save). Click **모니터 추가** (add monitor). Look for the last check time and result on the monitor page. You can use dashboard alerts without configuring email.
4. Tell us [where you got to](https://github.com/YuLang0/uptimewatch/issues/new?template=usage.yml). A report that the install stopped at a specific step is useful too. No site address or account details are needed.

If checks never start, run `docker compose ps -a`. The migration container should exit with code 0. If the API or worker remains unhealthy, inspect `docker compose logs --tail=50 api worker` locally. Redact identifying information before sharing any error.

## Share a status page

Open [상태 페이지 (Status pages)](http://localhost:8080/status-pages) and click **새 상태 페이지** (new status page). Enter a title and a slug such as `demo-status`. Add a monitor with **모니터 추가**. Review the public display name, which starts as the internal monitor name. Check the title and description for private details too.

Select which metrics to show, enable **공개 페이지 게시** (publish) and save. Open [the example page](http://localhost:8080/status/demo-status) in a signed-out window if you used that slug. Local installations are only accessible from the host computer by default. Turning publishing off returns a 404 for that page.

## Read the results

- The default monitor expects a 2xx response. Three consecutive failures open an incident. One successful check closes it. You can adjust both thresholds.
- Uptime is the number of successful checks divided by all successful and failed checks. Missing samples and internal checker errors are excluded. Check measurement coverage alongside uptime.
- Timing includes DNS resolution, the connection, TLS and response transfer up to the configured limit. All observations come from the worker's network.
- The dashboard shows periods of 24 hours, 7 days and 30 days. Raw checks are retained for 90 days by default. Incident history is stored separately.

## Operate the service

| Task | Command or setting |
| --- | --- |
| Stop and restart without deleting data | `docker compose stop`, then `docker compose start` |
| Configure optional email | Set `SMTP_HOST`, `SMTP_FROM` and your provider's settings in `.env` using [.env.example](.env.example) as a reference, then run `docker compose up -d api worker`. Test delivery under **알림 → 설정**. |
| Restrict new accounts | After the intended users have registered, set `ALLOW_REGISTRATION=false` in `.env` and run `docker compose up -d`. |
| Back up the database | `bash scripts/backup.sh` from the repository root |
| Apply a code update | Back up first, then run `git pull --ff-only` and `docker compose up -d --build`. |

The database volume retains its original password. Changing only `POSTGRES_PASSWORD` in `.env` on an existing install breaks the connection. Keep `CHECK_ALLOWED_CIDRS` empty in production. For a public deployment, configure HTTPS and secure cookies before inviting users. See the [HTTPS instructions](README.md#5-https-리버스-프록시) and [deployment guide](docs/deploy-oracle.md) in Korean.

## Development

React and TypeScript power the dashboard. Nginx serves it and forwards API calls to FastAPI. A separate Python worker schedules checks, processes email and writes to PostgreSQL. The API and worker share the database, so the dashboard may load even when checks have stopped.

See [Contributing](CONTRIBUTING.md) for local tests, [CI](https://github.com/YuLang0/uptimewatch/actions/workflows/ci.yml) for current results and the [Korean reference](README.md) for configuration and API routes.

## License

The [MIT license](LICENSE) covers code and documentation owned by YuLang0. Third-party dependencies and materials retain their respective licenses.
