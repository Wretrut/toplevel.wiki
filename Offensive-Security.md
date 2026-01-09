# ⚔️ Red Team & Offensive Operations

This section covers command-and-control (C2), Active Directory exploitation, and internal network lateral movement.

---

## 🕹️ Command & Control (C2) frameworks
* **[Reforging Sliver](https://fortbridge.co.uk/research/reforging-sliver-how-simple-code-edits-can-outmaneuver-edr/)** – Techniques for modifying the Sliver C2 framework to bypass modern EDR/AV detection.
* **[Sliver C2 Threat Intel](https://www.cybereason.com/blog/sliver-c2-leveraged-by-many-threat-actors#Purple-Team-Section)** – Deep dive into how threat actors use Sliver as a robust alternative to Cobalt Strike.
* **[Hunting for Sliver (Microsoft)](https://www.microsoft.com/en-us/security/blog/2022/08/24/looking-for-the-sliver-lining-hunting-for-emerging-command-and-control-frameworks/)** – Defensive insights that help Red Teamers understand what telemetry their C2 traffic generates.

---

## 🌳 Active Directory & Kerberos Attacks
* **[Certipy](https://github.com/ly4k/Certipy)** – The gold standard for enumerating and abusing Active Directory Certificate Services (AD CS).
* **[AS-REP Roasting Explained](https://zensec.org/2025/05/06/as-rep-roasting-technique-explained/)** – Detailed guide on attacking Kerberos pre-authentication to crack account passwords.
* **[SCCMHunter](https://github.com/garrettfoster13/sccmhunter)** – Tool for profiling and attacking Microsoft Configuration Manager (SCCM) assets within a domain.
* **[PetitPotam](https://github.com/topotam/PetitPotam)** – PoC for forcing Windows hosts to authenticate to a rogue server (NTLM Relay).

---

## 🛠️ Post-Exploitation Methodology
Based on successful internal network pivots, follow this "Hail Mary" escalation path when standard scans fail:

### 1. Initial Recon & "Low Hanging Fruit"
* **Responder:** Run immediately to catch LLMNR/NetBIOS traffic.
* **CrackMapExec (CME):** Use for null session enumeration (`--null`) and checking SMB message signing.
* **Nmap Scripts:** Run `smb-vuln-ms17-010` to check for unpatched EternalBlue vulnerabilities.

### 2. Credential Hunting
* **Kerbrute:** Validate username formats against the Domain Controller without locking out accounts.
* **Printer Passback:** If an admin dashboard is found, point the LDAP server settings to your Kali IP and catch credentials with Netcat.
* **Ettercap:** Use sparingly for a few seconds to identify traffic patterns if the network is "silent."

### 3. Lateral Movement & Escalation
* **Kerberoasting:** Use Impacket's `GetUserSPNs.py` to pull service account hashes.
* **LAPS Bypass:** Check if the Local Administrator Password Solution is in use. If hashes are the same across multiple boxes, LAPS is likely absent—allowing for Pass-the-Hash.
* **LSADump:** Use the `--lsa` flag in CME to pull cleartext passwords or NTLM hashes from memory.

---

## 🎓 Offensive Reference Material
* **[HackingHub](https://app.hackinghub.io/bundle/the-hackers-arsenal)** – Lab environments for testing web app and infrastructure exploits.
* **[InfoSec Black Friday](https://github.com/wwwiesel/InfoSec-Black-Friday)** – A curated list of deals on offensive security certifications and tools.
* **Hacking Exposed:** Classic reference for scanning and enumeration techniques.