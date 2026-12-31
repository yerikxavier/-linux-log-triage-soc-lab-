# SOC Tier 1 Escalation Report — Template

## Ticket Summary
- **Incident ID:** INC-2026-0001
- **Date / Time (UTC):** 2026-12-30 02:11 – 02:15 UTC
- **Affected Host:** `srv-web-01`
- **Severity:** High
- **Status:** Escalated to Tier 2

## Indicators of Compromise (IoCs)
- **Primary Source IP:** `198.51.100.42`
- **Secondary Source IP:** `203.0.113.19`
- **Targeted Accounts:** `root`, `admin`, `oracle`, `postgres`, `test`, `ubuntu`
- **User-Agent Observed:** `curl/8.5.0`

## Timeline of Events
1. **02:11:12 – 02:11:22 UTC:** Multiple failed SSH login attempts (`Failed password`) from `198.51.100.42`.
2. **02:11:25 UTC:** Successful SSH authentication (`Accepted password`) for user `admin` from `198.51.100.42`.
3. **02:11:30 – 02:11:36 UTC:** Web enumeration bursts (`403`, `404`, `401`) targeting `/admin`, `/.env`, `/backup.zip`, and `/api/v1/users`, followed by HTTP `500` on `/login`.

## Initial Containment & Recommended Actions
- Block `198.51.100.42` at the edge/host firewall (`ufw deny from 198.51.100.42`).
- Terminate active SSH sessions for `admin` originating from `198.51.100.42` and rotate credentials.
- Inspect shell history, crontabs, and newly created SSH keys on `srv-web-01`.
- Enforce SSH key-only authentication (`PasswordAuthentication no`) and disable direct `root` login.
