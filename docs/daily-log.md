# TriageGuard: Daily Log

## Day 0: Dec 17, 2026: Lab foundation
- Checked host: 16 GB RAM, 8 logical cores, VT-x enabled, C: SSD (low space), D: HDD.
- Moved VirtualBox's default VM folder to D:.
- Downloaded the Wazuh 5.0.0 OVA and verified its SHA512 hash against the official checksum.
- Imported Wazuh with 4 vCPU / 8 GB RAM (down from the 16 GB default), VMSVGA graphics, and a UTC hardware clock so log timestamps stay correct.
- Built an isolated VirtualBox NAT Network (TriageGuardNet, 10.10.10.0/24) and moved Wazuh onto it.
- Changed the default Wazuh OS password on first login.
- Added localhost-only port forwards for the dashboard (8443) and SSH (2222).
- Learned: why hashes are verified before trusting a download; why UTC matters for logs.

## Day 1: Dec 18, 2026: Wazuh dashboard up
- Dashboard would not load. Checked service status over SSH: the wazuh-indexer had failed with a systemd start timeout.
- Root cause: the indexer needed more than the default 3-minute start window on slow storage. Raised TimeoutStartSec to 600 with a systemd override.
- Dashboard reachable at https://localhost:8443 (self-signed certificate: acceptable in an isolated lab, a red flag on the internet).
- Explored the dashboard: agents, findings, MITRE ATT&CK, FIM, decoders vs rules, IOCs.
- First triage: 17 "Privilege Escalation" findings were my own sudo usage; the /etc/shadow change was my password change. Verdict: benign.

## Day 2: Dec 21, 2026: Alert triage + Windows victim
- Found where alerts live in Wazuh 5.0 (Threat Hunting > Findings, wazuh-findings-v5-* indexes).
- Filtered out vulnerability-detection noise with DQL: `NOT wazuh.integration.name: wazuh-vd`
- Read a full alert in JSON: raw log, decoder chain, rule, MITRE mapping (T1548.003 Sudo and Sudo Caching), timestamps.
- Lesson: the rule said "low", but reading a credentials file with sudo would be serious if the user or context were unexpected. Context decides the verdict, not the label.
- Built the Windows 11 victim VM (UEFI, TPM 2.0, Secure Boot, TriageGuardNet).
- Problem: VM hung on a black screen, and the virtual disk stayed at 2 MB.
- Root cause analysis: VBox.log showed "Snail execution mode is active": Hyper-V (Virtual Machine Platform) held VT-x, so VirtualBox fell back to NEM. This also explained the slow Wazuh indexer.
- Fix: disabled Virtual Machine Platform, Memory Integrity (HVCI) and hypervisor launch at boot. To be re-enabled after the project.
- Second problem: the first ISO (Windows 11 LTSC eval, 2024 build) was already expired ("Notification mode"). Replaced it with Windows 11 Enterprise eval 26H2 and verified it against Microsoft's published SHA256.
- Reinstalled Windows using VirtualBox unattended install.

## Day 3: Dec 22, 2026: Clean Windows install
- First 26H2 install looped: UEFI couldn't find bootmgfw.efi on disk, so the VM fell back to the installer, which offered to "continue an upgrade".
- Root cause: phase 1 never completed, and stale UEFI boot entries remained from the earlier LTSC install.
- Fix: new virtual disk, reset UEFI NVRAM (re-enrolled Secure Boot keys), reran the unattended install without interrupting it.
- Result: Windows 11 Enterprise eval installed, 90-day license confirmed with slmgr /xpr.
- Took a clean snapshot ("clean-install") as a rollback point before Sysmon, the agent and the attacks.
