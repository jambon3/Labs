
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
Get the iso from:
https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022 


## Initial configuration and server renaming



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



Screenshots and GitHub documentation guidelines
