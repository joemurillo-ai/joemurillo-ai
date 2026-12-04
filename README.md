# Joe Murillo

**Agents should only act when identity, policy, approval and evidence say they may.**

I build governed AI agent infrastructure for commercial risk. The company is **Blockcore** (pre-commercial: no customers, no deployments, no certifications). The working code is **ARIS**, open and runnable. More at [joemurillo.com](https://www.joemurillo.com).

## How the pieces fit

| Layer | What it is | Status |
|---|---|---|
| Blockcore | The company and the problem: AI-native risk intelligence for commercial insurance and capital | Pre-commercial |
| ARIS | The engine: governed agent missions with approval, authorization, quarantine and evidence. Python 3.12 CLI | Working code, tests in CI |
| XORIS | The technology layer behind Blockcore. A governance design baseline is published (docs/xoris-governance-framework-v1.md on an ARIS branch) | Design only; implementation not verified |

## What ARIS enforces today

| Principle | What exists in the repository |
|---|---|
| Verification over trust | Every agent call is authorized at call time: mission running, approval granted where required, agent on the allowlist. A stale execution ID is rejected. |
| Human authority | Missions can require approval before they start. Denied missions cannot proceed. |
| Containment | Quarantine and release controls. Released work is never resumed automatically. |
| Evidence | Per-mission governance event history and a run ledger. |
| Fail closed | If authorization evidence cannot be written, execution is blocked. |

**Limits, stated plainly:** single machine, local filesystem. Not a hosted service, not an authentication system, not a tamper-proof audit trail. Not independently audited. No certifications.

## Selected repositories

| Repository | What it does |
|---|---|
| [aris](https://github.com/joemurillo-ai/aris) | Governed agent mission runtime: lifecycle, approvals, quarantine, authorization, event history, redaction |
| [azure-ai-security-briefing-agent](https://github.com/joemurillo-ai/azure-ai-security-briefing-agent) | Daily Azure security briefing from Defender and Azure logs. Export-first MVP |
| [pcap-triage-pipeline](https://github.com/joemurillo-ai/pcap-triage-pipeline) | Extracts DNS, TLS SNI and protocol stats from a packet capture. Learning project |

## How I work

- Controls ship with tests.
- Limits are written next to claims.
- Status labels are literal: pre-commercial means pre-commercial.

## Contact

[joemurillo.com](https://www.joemurillo.com) · [LinkedIn](https://www.linkedin.com/in/joemurillo) · info@joemurillo.com
