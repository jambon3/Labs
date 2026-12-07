
## Windows Server 2022 installation 
Using NIST SP 800-123 Guide for Server Security as the foundation, with selected controls from NIST SP 800-53. Building a server intended to handle Controlled Unclassified Information (CUI).  

# Before installation
- Use legitimate Windows Server 2022 ISO.
- Install on UEFI/GPT hardware.
- Enable Secure Boot if supported.
- Use a dedicated server machine.
- Use a wired Ethernet connection rather than Wi-Fi for a permanent server.
- Keep the server isolated from unnecessary network access during initial setup.
- Document the server's purpose, hostname, IP address and intended roles.
# During installation
- Select Windows Server 2022 Standard Evaluation (Desktop Experience) for your GUI-based lab.
- Use a strong, unique Administrator password.
- Do not use an easily guessable administrator password.
- Install only the Windows components you actually need.
- Do not install unnecessary server roles or features.

Iso from:
https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022 


## Initial configuration and server renaming

-Rename the server using a documented naming convention.
-Configure a static IP address.
-Configure DNS appropriately.
-Set the correct time zone and time synchronization.
-Install the latest security updates.
-Enable Windows Defender Antivirus.
-Keep Windows Defender Firewall enabled.
-Disable unnecessary services and network protocols.
-Disable SMBv1.
-Restrict Remote Desktop access and require Network Level Authentication (NLA).
-Restrict administrative access to authorized users.
-Enable BitLocker where supported and appropriate.

Static IP configuration using PowerShell



Active Directory Domain Services installation



Domain controller promotion



DNS configuration



Organizational Units creation



Users and security groups



DHCP installation and configuration



Group Policy configuration



Windows client domain joining



PowerShell administration commands



Testing and validation checklist


Account and access security
- [ ] Apply the principle of least privilege.
- [ ] Use separate accounts for daily activities and administrative work.
- [ ] Avoid using the built-in Administrator account for routine work.
- [ ] Restrict membership in the Administrators group.
- [ ] Use strong authentication.
- [ ] Configure account lockout policies based on your security requirements.
- [ ] Avoid shared administrator accounts.
- [ ] Consider Windows LAPS for managing local administrator passwords.
E. Logging and monitoring
- [ ] Enable Windows Security auditing.
- [ ] Monitor successful and failed logons.
- [ ] Monitor account creation and privilege changes.
- [ ] Monitor changes to security policies.
- [ ] Configure appropriate Windows Event Log retention.
- [ ] Monitor Defender alerts.
- [ ] Configure regular backups.
- [ ] Test recovery procedures.


Screenshots and GitHub documentation guidelines
