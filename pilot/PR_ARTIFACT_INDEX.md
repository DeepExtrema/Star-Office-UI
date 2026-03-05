# PR Artifact Index — Quarantine / Hardening Track

## In-repo artifacts
- Quarantine gate evidence:
  - `pilot/OPS-020-gate-evidence-2026-03-05-0921.md`
- AuthZ implementation options:
  - `pilot/AUTHZ_IMPLEMENTATION_OPTIONS.md`
- Python runtime rebase plan + ETA:
  - `pilot/PYTHON_RUNTIME_REBASE_PLAN.md`
- Quarantine metrics snapshot:
  - `pilot/metrics-baseline-2026-03-05.json`
  - `pilot/metrics-phase2-2026-03-05.json`
  - `pilot/metrics-latest.json` (runtime-generated)
- Rollback proof transcript:
  - `pilot/rollback-proof-2026-03-05.txt`
- Phase-2 verification transcript (bind/auth/pillow-disable):
  - `pilot/phase2-verification-2026-03-05.txt`
- Smoke report (write-auth aware):
  - `pilot/smoke-phase2-2026-03-05.txt`
  - `pilot/dependency-fix-smoke-2026-03-05.txt`
- Dependency gate closure evidence:
  - `pilot/pip-audit-phase2-2026-03-05.txt`
  - `pilot/dependency-fix-verification-2026-03-05.txt`
  - `pilot/checkpoint-phase2-1009.txt`

## Cross-workspace artifact (Obsidian)
- C1-BUILD checkpoint (required path):
  - `/home/tekron/.openclaw/workspace-obsidian/artifacts/ops-020/gallium-build-checkpoint.md`

## Verification commands
```bash
# Quarantine status + bind check
./pilot/quarantine-control.sh status
ss -ltn | rg ':18991'

# Security preflight
set -a && source pilot/quarantine.env && set +a && .venv-pilot/bin/python scripts/security_check.py

# Write-auth negative/positive checks
curl -s -o /tmp/noauth.out -w '%{http_code}\n' -X POST http://127.0.0.1:18991/set_state -H 'content-type: application/json' -d '{"state":"idle"}'
TOKEN=$(grep '^STAR_WRITE_AUTH_TOKEN=' pilot/quarantine.env | cut -d= -f2-)
curl -s -o /tmp/auth.out -w '%{http_code}\n' -X POST http://127.0.0.1:18991/set_state -H "x-write-token: $TOKEN" -H 'content-type: application/json' -d '{"state":"idle"}'

# Pillow endpoint isolation check (expects 503)
PASS=$(grep '^ASSET_DRAWER_PASS=' pilot/quarantine.env | cut -d= -f2-)
curl -s -c /tmp/c.txt -X POST http://127.0.0.1:18991/assets/auth -H 'content-type: application/json' -d "{\"password\":\"$PASS\"}" >/dev/null
curl -s -o /tmp/pillow.out -w '%{http_code}\n' -X POST http://127.0.0.1:18991/assets/generate-rpg-background -b /tmp/c.txt -H "x-write-token: $TOKEN" -H 'content-type: application/json' -d '{}'

# Probe metrics + smoke (write-auth aware)
set -a && source pilot/quarantine.env && set +a && python3 pilot/collect_metrics.py
export SMOKE_WRITE_TOKEN="$TOKEN"
python3 scripts/smoke_test.py --base-url http://127.0.0.1:18991

# Rollback proof
./pilot/quarantine-control.sh rollback
./pilot/quarantine-control.sh status
./pilot/quarantine-control.sh enable && ./pilot/quarantine-control.sh start && ./pilot/quarantine-control.sh status
```
