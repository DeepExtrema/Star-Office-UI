# Python Runtime Rebase Plan (Phase-2)

## Objective
Rebase Star-Office-UI runtime from Python 3.14 lane to 3.12/3.13 for full dependency compatibility (notably Pillow path), while preserving quarantine controls and rollback safety.

## Why
- Current host lane: Python 3.14.3
- Observed issue: `pillow==10.4.0` wheel/build incompatibility in current lane
- Impact: image/Pillow-dependent endpoints must remain disabled during quarantine

## Target
- Primary target: Python 3.12.x (fallback: 3.13.x)
- Environment: isolated runtime (`.venv-py312` or containerized py312 image)

## Plan
1. Provision runtime lane
   - Option A: install Python 3.12 locally and create `.venv-py312`
   - Option B: containerized py312 service (preferred if host package lane is constrained)
2. Reinstall dependencies in target lane
   - `pip install -r backend/requirements.txt`
   - validate Pillow import and simple open/resize test
3. Re-run security preflight and smoke tests under py312 lane
4. Re-enable Pillow endpoints only after successful verification + Sentinel gate acknowledgment
5. Keep write-auth + loopback + feature-flag controls unchanged through rebase

## Verification checklist
- `python --version` => 3.12.x or 3.13.x
- `python -c "from PIL import Image; print('ok')"` => OK
- `scripts/security_check.py` => OK
- `scripts/smoke_test.py --base-url http://127.0.0.1:18991` with write token => PASS
- Pillow endpoint probes return expected behavior (enabled only after gate pass)

## ETA
- Runtime provisioning + dependency validation: 4–6 hours
- Full re-verification + evidence bundle: additional 2 hours
- **Total ETA to ready-for-gate handoff: 6–8 hours from approval to execute rebase lane**

## Rollback
- If rebase lane fails verification:
  - keep current quarantine lane active (loopback + write-auth + Pillow-disabled)
  - preserve NO expansion posture until rebase closure
