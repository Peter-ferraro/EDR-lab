# Focused EDR & Digital Forensics Lab

## Objectives

To design and deploy a functional Endpoint Detection and Response (EDR) and Digital Forensics lab environment. The primary goal was to simulate the full incident response lifecycle: from establishing a secure command-and-control server on Linux to performing live forensic triage and remote host isolation on a Windows 11 endpoint.

### Skills Learned

- EDR Deployment & Configuration: Architecting a server-client relationship using YAML-based configurations and managing persistent system services on both Linux (systemd) and Windows (Services).

- Live Forensic Triage: Executing high-speed queries to collect volatile data, including process lists (Pslist), network connections, and memory-resident artifacts.

- Advanced Threat Hunting: Utilizing VQL (Velociraptor Query Language) to detect sophisticated threats such as memory injection (VAD anomalies), unauthorized persistence (Amcache/Autoruns), and suspicious browser activity.

- Incident Containment & Remediation: Implementing Host Isolation via the Windows Filtering Platform (WFP) to surgically sever a compromised machine’s network access while maintaining a forensic management channel.

- Technical Troubleshooting: Identifying and resolving configuration mismatches, pathing issues, and network connectivity barriers between cross-platform virtual machines.

### Tools Used

- Velociraptor: Used as the primary EDR and Digital Forensics framework for hunting, collection, and response.

- Ubuntu (Linux): Served as the centralized Security-Monitor server for managing the EDR frontend.

- Windows 11: Utilized as the target "Victim" endpoint for forensic monitoring and simulated attacks.

- Windows Filtering Platform (WFP): Leveraged for remote network quarantine and host isolation.

- PowerShell & Bash: Used for automated deployment, service management, and local administration.

## Steps

### Infrastructure Deployment

- Server Initialization: Deployed the Velociraptor executable on an Ubuntu server and generated the initial server.config.yaml.<br>
<br>

<img width="3840" height="2064" alt="Screenshot 2026-03-10 151436" src="https://github.com/user-attachments/assets/38889f89-fefa-491b-85ea-7854fd450f4b" /><br>
<br>

- User Authentication: Configured administrative credentials for the web-based GUI to ensure secure access to the forensic console.

- Client Configuration: Generated a custom client.config.yaml on the Ubuntu server, embedding the server's IP address and communication certificates.

- Deployment to Windows: Transferred the configuration and the Velociraptor binary to the Windows 11 target. Installed the client as a persistent Windows service via PowerShell to ensure it would start automatically upon boot.<br>
<br>

<img width="3840" height="2160" alt="Screenshot 2026-03-10 125553" src="https://github.com/user-attachments/assets/430aa5b7-d3c2-4605-86a1-c925676c24c9" /><br>
<br>

### Live Triage & Endpoint Visibility

- System Verification: Confirmed the client "checked in" to the Ubuntu dashboard, indicated by a green status icon.

- Process Analysis: Executed the Windows.System.Pslist artifact to pull a live snapshot of all running processes.<br?
<br>

<img width="3840" height="2064" alt="Screenshot 2026-03-11 111637" src="https://github.com/user-attachments/assets/f004fe79-6a05-4a85-98ed-407752c8cf15" /><br>
<br>

- Command-Line Inspection: Analyzed the results for unusual process parent-child relationships and suspicious command-line arguments (e.g., encoded PowerShell scripts).

### Deep-Dive Forensic Investigation

- Memory Forensics: Ran the Windows.System.VAD hunt. Configured a ProtectionRegex for EXECUTE_READWRITE (RWX) memory pages to detect potential fileless malware or code injection.<br>
<br>

<img width="3840" height="2064" alt="Screenshot 2026-03-11 112103" src="https://github.com/user-attachments/assets/505e3289-473e-4792-9585-310feb0ac0a8" /><br>
<br>

- Persistence Hunting: Collected Windows.Sys.Amcache artifact to identify any programs configured to run automatically, looking for unsigned binaries in non-standard directories.<br>
<br>

<img width="3840" height="2064" alt="Screenshot 2026-03-11 112440" src="https://github.com/user-attachments/assets/6bb09911-441e-4a09-baf0-60eef74059d2" /><br>
<br>

- Historical Analysis: Conducted a Windows.Applications.Chrome.History hunt to reconstruct user activity and identify potential "Initial Access" vectors, such as malicious file downloads.<br>
<br>

<img width="3840" height="2064" alt="Screenshot 2026-03-11 111843" src="https://github.com/user-attachments/assets/48d672b5-8819-484e-928b-e8b88f4539cc" /><br>
<br>

### Incident Response & Containment

- Surgical Isolation: Deployed the Windows.Remediation.Quarantine artifact to isolate the Windows 11 host.<br>
<br>

<img width="3840" height="2064" alt="Screenshot 2026-03-10 145118" src="https://github.com/user-attachments/assets/9bff8728-29a3-4075-8998-c8def43187d2" />
<img width="3840" height="2064" alt="Screenshot 2026-03-10 145338" src="https://github.com/user-attachments/assets/5f5ac61b-c164-4d01-abd7-889b58c91873" /><br>
<br>

- Verification of Containment: Verified that the Windows host could no longer reach the internet or local network (ping/browser tests) while confirming the Velociraptor management channel remained functional.<br>
<br>

<img width="3840" height="2064" alt="Screenshot 2026-03-10 145256" src="https://github.com/user-attachments/assets/35482a0b-d8ce-4389-91fb-caebca6eeae0" /><br>
<br>

- Remediation: Once the "investigation" was complete, updated the quarantine parameters with the RemovePolicy flag to restore the host to a normal network state.

<img width="3840" height="2064" alt="Screenshot 2026-03-10 145620" src="https://github.com/user-attachments/assets/c74a3a28-2322-42a7-9660-36a15548ed2f" />
<img width="3840" height="2064" alt="Screenshot 2026-03-10 145652" src="https://github.com/user-attachments/assets/7ce3f8d0-27e1-4f68-ab35-4db352c6171d" /><br>
<br>

## Conclusion

The completion of this lab demonstrates proficiency in managing the End-to-End Incident Response Lifecycle. By successfully deploying a centralized Velociraptor server and integrating a remote Windows endpoint, I simulated the challenges of securing a distributed environment.

The core takeaway of this project was the transition from passive monitoring to active hunting. Through the analysis of VAD memory structures and process lineage, I practiced the investigative mindset required to identify "silent" threats that traditional antivirus often misses. Furthermore, executing host isolation proved the ability to take decisive action to protect organizational assets under pressure.

This environment now serves as a scalable "Forensic Sandbox," allowing for future research into ransomware behavior, custom rule development, and automated threat-hunting playbooks.


