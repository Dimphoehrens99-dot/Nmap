# Vulnerability Scanning Lab

## Objective
The objective of this project is to demonstrate the ability to conduct a Vulnerability assessment and basic network reconnaissance in a controlled environment using an intentionally vulnerable machine.
### Skills Learned
- Identify hosts on the network
- Discover open ports and services on the target machine.
- Discover Vulnerabilities associated with exposed services
- Analyze security misconfigurations and weaknesses
- Recommend strategies to improve system security.

### Tools Used


- Virtualbox
- Kali Linux VM
- Metasploitable VM
- Nmap 

### FINDINGS DOCUMENT

- Target IP: 192.168.1.3
#### Identified Open Ports 
- 21(FTP)
- 22(SSH)
- 23(Telnet)
- 53(DNS)
- 80(HTTP)
- 445(SMB)
- 3306(MySQL)

#### Improvement Strategies

| Port | Service | Identified Issue | Recommended Solution |
|------|--------|-----------------|---------------------|
| 21 | FTP (vsftpd 2.3.4) | Outdated service, anonymous login, possible backdoor | Disable anonymous login, upgrade FTP server, or replace with SFTP |
| 22 | SSH | Old version, potential weak authentication | Update OpenSSH, enforce strong passwords or SSH keys, disable root login |
| 23 | Telnet | Insecure (plaintext credentials) | Disable Telnet completely, replace with SSH |
| 25 | SMTP | Possible open relay, weak encryption | Disable open relay, enforce authentication, enable TLS |
| 80 | HTTP (Apache 2.2.8) | Outdated web server, possible misconfigurations | Update Apache, secure configurations, disable directory listing |
| 139 / 445 | SMB (Samba) | Vulnerable version, possible anonymous access | Update Samba, disable null sessions, restrict access via firewall |
| 3306 | MySQL | Exposed database service, weak credentials | Restrict access to localhost, use strong passwords, disable remote login |
| 6667 | IRC (UnrealIRCd) | Known backdoor vulnerability | Remove or update IRC service, monitor for unauthorized access |
| 8180 | Tomcat | Default credentials, exposed admin interface | Change default credentials, restrict access, update Tomcat |
| 2049 | NFS | Unrestricted file sharing | Restrict IP access, configure secure exports, disable if unused |



## Steps
Configure Kali linux Machine and Metasploitable Machine.

Connect both Virtual Machines to the same Network (NAT Network)

Locate target IP Address in the network.
target IP: 192.168.1.3

Run a Vulnerability scan 

Analyze the results 

Document findings 


<img width="630" height="154" alt="Screenshot 2026-04-27 160135" src="https://github.com/user-attachments/assets/1c876163-5045-4dfa-b1fc-e5256a901df4" />
*Ref 1: Hosts on the network*
<img width="1240" height="649" alt="Screenshot 2026-04-27 160512" src="https://github.com/user-attachments/assets/34d82c2e-3f90-49f2-afa8-f4b3f30204f1" />
*Ref 2: Vulnerability scan*
<img width="1276" height="791" alt="Screenshot 2026-04-27 152726" src="https://github.com/user-attachments/assets/7df820ba-aeff-4c5e-a711-be5d5ddc95fd" />
*Ref 3: Vulnerability scan *
<img width="1352" height="829" alt="Screenshot 2026-04-27 152759" src="https://github.com/user-attachments/assets/fbf5da81-663f-4782-8eed-4d79f0e92879" />
*Ref 4: Vulnerability scan*
