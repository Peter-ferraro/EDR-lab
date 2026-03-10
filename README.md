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


