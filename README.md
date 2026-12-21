# TriageGuard

**A simulated SOC lab: alert triage with measured results, plus prompt-injection testing of an AI triage assistant.**

> Status: 🚧 v1 in progress (lab build phase). Target: v1 by Dec 31, 2026.

## What this project does

1. **Builds a small SOC lab**: a Wazuh SIEM, a Windows victim machine, and a Kali attacker on an isolated network.
2. **Runs real attack techniques** mapped to MITRE ATT&CK (brute force, PowerShell abuse, persistence).
3. **Triages the resulting alerts like a SOC analyst**: verdict, reasoning, time taken, tickets, and metrics (false positive rate, time to triage).
4. **Tests an AI triage assistant** (planned for January 2027): can attacker-controlled log fields trick it into marking an attack as safe? Measured before and after adding defenses.

## Lab architecture

```
            TriageGuardNet (isolated lab network, 10.10.10.0/24)
   ┌──────────────────┬──────────────────────┬──────────────────┐
   │                  │                      │                  │
 Wazuh 5.0 SIEM     Windows 11 Enterprise    Kali Linux
 (Amazon Linux)     (victim + Sysmon)        (attacker)
 collects logs,     sends logs to Wazuh      launches attacks
 raises alerts
```

| Component | Details |
|---|---|
| Hypervisor | VirtualBox 7.2 on a 16 GB RAM laptop |
| SIEM | Wazuh 5.0 (OVA), 4 vCPU, 8 GB RAM |
| Victim | Windows 11 Enterprise (evaluation), 2 vCPU, 4 GB RAM, UEFI + TPM 2.0 + Secure Boot |
| Attacker | Kali Linux |
| Network | VirtualBox NAT Network; dashboard and SSH reachable only from localhost via port forwarding |

## Progress

- [x] Lab network and Wazuh SIEM deployed (OVA verified with SHA512)
- [x] Wazuh dashboard running; first alerts reviewed and triaged
- [x] Windows victim VM built (ISO verified with Microsoft's published SHA256)
- [ ] Sysmon and Wazuh agent on the Windows victim
- [ ] 3 attack scenarios executed
- [ ] 25+ alerts triaged with metrics
- [ ] AI triage prompt-injection testing (January)

## Repository layout

| Folder | Contents |
|---|---|
| `lab/` | How the lab was built |
| `attacks/` | Attack scenarios and how they were run |
| `triage-log/` | Triaged alerts: verdict, reasoning, time taken |
| `ai-triage/` | AI triage experiments (January) |
| `docs/` | Daily log and write-ups |
| `screenshots/` | Evidence |

## Notes

- All data is simulated in an isolated lab. No real company data is used.
- No credentials are stored in this repository.
