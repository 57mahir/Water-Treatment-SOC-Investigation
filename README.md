# Water Treatment Plant OT/IT Incident Investigation

**A simulated SOC investigation covering risk assessment, attack path modelling, log-based incident reconstruction, and MITRE ATT&CK mapping across a converged IT/OT water treatment network.**

> **Note on scope:** This was a university coursework exercise built around a simulated network representing a water treatment facility, with both enterprise (IT) and operational technology (OT/ICS) assets. All IPs, hostnames, and the "attacker" activity were part of the lab scenario. This is not a real company or a real incident, it is included here to demonstrate the investigation and analysis process.

## My role

This was an individual piece of coursework split into two stages. Before any incident happened, I carried out an asset risk assessment and modelled realistic attack paths against the plant. I then took on the role of a SOC analyst working through a set of logs, IDS alerts, and packet captures from a simulated compromise, wrote up the investigation as a series of interim memos, produced an executive summary with recommendations, and mapped the whole attack chain against MITRE ATT&CK for Enterprise and ICS.

## Methodology

**Risk assessment first.** Before looking at any attack data, I built a CARVER matrix across the plant's OT assets (PLCs, HMI, engineering workstations, the SCADA historian) and its enterprise assets (CRM, web server, mail server, VPN, domain controller). Each asset was scored on criticality, accessibility, recuperability, vulnerability, effect, and recognisability, which gave me a ranked view of what an attacker would actually want to go after and how hard each asset would be to reach.

**Attack path modelling.** I used that risk assessment to build an attack graph for the highest value target, the sluice gate, working out every realistic path an attacker could use to reach it and which nodes were actually feasible versus theoretically possible but impractical (physical break-in, bribing an operator, and so on). This gave me a working hypothesis for the most likely route in before I ever looked at a single log line, which turned out to line up closely with what actually happened.

**Log-based investigation.** For the second stage I was given raw evidence, Suricata IDS alerts, Windows Security and audit logs, sshd/syslog entries, and Wireshark packet captures, and had to reconstruct the incident chronologically. I wrote a short memo for each stage of the attack (24 in total) covering what happened, the evidence for it, and the impact, then rolled all of it up into a single executive summary aimed at a non-technical audience.

## Key findings

Reconstructing the logs showed a single external attacker moving from initial reconnaissance on the DMZ all the way through to physically disrupting the treatment process, over roughly 20 minutes of actual attack time (12:33 to 12:50):

- **Reconnaissance (12:33)** – Port scans and an Nmap scripting engine run against the DMZ (web server, mail server, CRM/Finance, VPN) to identify live hosts and open services.
- **Initial access (12:35)** – A successful SSH brute force against the CRM/Finance server using a weak, guessable account (`bitnami`).
- **Persistence (12:36–12:37)** – Several new local accounts created on a Finance subnet workstation, one of which was granted `SeImpersonatePrivilege`, giving the attacker a foothold that would survive the original account being disabled.
- **Lateral movement (12:40–12:41)** – SSH pivoting from the Finance subnet into the Operations subnet, brute forcing the same `bitnami` username on the Inventory server.
- **Privilege escalation (12:42)** – A root session opened on the Inventory server, followed by reconnaissance commands (`netstat -ano`) to map out what else was reachable.
- **Further lateral movement (12:43–12:47)** – SSH pivoting from Inventory into the Engineering Workstation, more accounts created there, and pings sent out to PLCs and the HMI on the ICS subnet to identify live control devices.
- **Command and control (12:45)** – The compromised Engineering Workstation opened an outbound SSH connection to an external IP address geolocated to Hong Kong, most likely for remote command and control.
- **Impact (12:49)** – A Modbus "Write Multiple Registers" command sent directly to a PLC, altering a holding register so the SCADA system no longer registered a dangerously high flow reading, suppressing the alarm that should have triggered a shutdown.
- **Anti-forensics (12:50)** – Windows Security and audit logs cleared on the Engineering Workstation in an attempt to cover the attacker's tracks.

The overall pattern was a fairly standard IT to OT pivot: weak credentials on an internet-facing enterprise server were used to move laterally, subnet by subnet, until the attacker reached a device that could directly manipulate the physical process.

## Evidence

Each stage below is backed by a screenshot pulled directly from the logs, IDS alerts, or packet captures I worked through during the investigation. This is the same evidence chain the executive summary and MITRE mapping are built from.

**1. Reconnaissance** – Suricata alerts showing the attacker IP (5.1.83.4) port scanning multiple DMZ hosts (VPN, web server, CRM/Finance, mail server) within the same second, consistent with an automated scan.

![Suricata alerts showing port scans against DMZ hosts](images/01-reconnaissance-dmz-scan.jpg)

**2. Initial access** – successful SSH brute force against the CRM/Finance server using the weak `bitnami` account, the first real foothold in the attack chain.

![sshd log showing a successful brute force login for user bitnami](images/02-initial-access-brute-force.jpg)

**3. Persistence** – Windows Security log showing new, non-standard service accounts (`sshd_7128`, `sshd_8564`, etc.) logging into Finance Lead WS for the first time, created so the attacker could get back in if the original account was disabled.

![Windows Security log showing new accounts logging in for the first time on Finance Lead WS](images/03-persistence-account-creation.jpg)

**4. Lateral movement** – Wireshark capture of the SSH handshake from the compromised CRM/Finance server (192.168.121.152) out to Finance Lead WS (192.168.125.120), the pivot from the DMZ into the Finance subnet.

![Wireshark capture of an SSH handshake between CRM/Finance and Finance Lead WS](images/04-lateral-movement-ssh-pivot.jpg)

**5. Privilege escalation** – sshd log on the Inventory server showing another successful `bitnami` brute force, this time from inside the Finance subnet, giving the attacker a foothold on the Operations subnet.

![sshd log showing a successful bitnami login on the Inventory server](images/05-privilege-escalation-root.jpg)

**6. Discovery** – sudo log on the Inventory server showing the attacker running `netstat -ano` as root to map out active connections and listening ports before deciding on their next target.

![sudo log showing the netstat -ano command executed as root](images/06-discovery-netstat.jpg)

**7. Command and control** – geolocation lookup on the external IP the compromised Engineering Workstation connected out to, resolving to Hong Kong, most likely the attacker's C2 infrastructure.

![Geolocation data showing the external C2 IP resolving to Hong Kong](images/07-command-and-control-external-ip.jpg)

**8. Impact** – the Modbus "Write Multiple Registers" request sent to the PLC, altering a holding register so the SCADA system no longer registered a dangerously high flow reading.

![Wireshark capture of a Modbus Write Multiple Registers request to the PLC](images/08-impact-modbus-write.jpg)

**9. Evasion** – Windows Security and audit logs being cleared on the Engineering Workstation immediately after the Modbus write, the attacker's attempt to cover their tracks.

![Windows log showing the Security event log being cleared](images/09-evasion-log-clearing.jpg)

## MITRE ATT&CK mapping

| Stage | Tactic | Technique | Evidence |
|---|---|---|---|
| Recon | Reconnaissance | Active Scanning: Vulnerability Scanning (T1595) | Port scans and Nmap scripting engine against DMZ hosts |
| Initial access | Credential Access | Brute Force (T1110) | Successful sshd login for `bitnami` on CRM/Finance |
| Persistence | Persistence | Create Account (T1136) | Multiple `sshd_*` accounts created on Finance and Engineering workstations |
| Privilege escalation | Privilege Escalation | Access Token Manipulation (T1134) | `SeImpersonatePrivilege` assigned to newly created accounts |
| Lateral movement | Lateral Movement | Remote Services: SSH (T1021.004) | SSH pivoting from Finance to Inventory to Engineering WS to GIT |
| C2 | Command and Control | Application Layer Protocol (T1071) / Commonly Used Port (T0885, ICS) | Outbound SSH from Engineering WS to an external IP |
| Impact | Impair Process Control | Modify Parameter (T0836, ICS) | Modbus write to a PLC holding register masking a high flow reading |
| Evasion | Defense Evasion | Indicator Removal (T1070) / Indicator Removal on Host (T0872, ICS) | Windows Security and audit logs cleared post-incident |

Both the Enterprise and ICS matrices were built out in full in the ATT&CK Navigator as part of this exercise, this table is a condensed version of the techniques that map directly to the evidence above.

## Recommendations

Off the back of the investigation I put together five recommendations, ranked roughly by cost versus impact:

1. **Enforce a stronger password policy.** The attacker got their first and second footholds with the same weak, guessable username. This is close to free to fix and closes off the easiest route in.
2. **Network segmentation and least privilege between subnets.** The attacker moved freely between Finance, Operations, and the ICS subnet on the same credentials. Proper segmentation with monitored, restricted conduits between zones would have stopped the lateral movement much earlier, at the cost of some reconfiguration downtime.
3. **Default-deny outbound firewall rules.** The Engineering Workstation was able to open an unrestricted outbound connection to an external IP. Blocking outbound traffic by default and allowlisting what's actually needed would close that channel.
4. **Physics-based anomaly detection.** Because the attacker manipulated the SCADA data directly rather than the physical process itself, a system that cross-checks reported values against what is physically plausible would catch this kind of manipulation even when the data layer has been tampered with.
5. **Replace end-of-life OT systems.** Several PLCs and workstations were running outdated, vulnerable software. This is the most expensive and disruptive recommendation since these systems run continuously, but leaving them unpatched leaves the plant open to repeat attacks.

## Reflection

The main thing this exercise drove home is how differently you have to think about OT compared to IT. On the enterprise side the priority is confidentiality and getting the attacker out. Once the attack reached the ICS subnet, the priority flipped entirely to safety and physical process integrity, a single Modbus write was enough to cause a real-world consequence, no data theft required.

It also showed me how much value there is in doing the risk assessment and attack path modelling before an incident happens rather than after. The attack graph I built at the start predicted almost exactly the route the attacker ended up taking, which made the log analysis stage a lot faster because I already had a hypothesis to test against rather than starting from zero.

Finally, writing the executive summary for a non-technical audience was a useful exercise in its own right. Translating "attacker wrote to a Modbus holding register" into "this suppressed a safety alarm and forced an emergency shutdown" is a different skill from the technical analysis itself, and one that matters just as much in an actual SOC role.

---

### Tools and skills used

CARVER risk matrix · attack graph / attack tree modelling · Suricata (SELKS) alert triage · Windows Security and audit log analysis · Wireshark packet analysis · Modbus/ICS protocol analysis · MITRE ATT&CK for Enterprise and ICS · incident writeup and executive reporting

---

*This project was completed as part of a university cybersecurity module on physical/OT systems security. All network data, IPs, and the incident itself are part of a simulated coursework scenario.*
