# Windows Server Active Directory Lab

A virtual lab that simulates a small company network: one Windows Server domain controller and one employee PC, built on VirtualBox.

## Environment
- DC01: Windows Server 2022 (Domain Controller, DNS, DHCP, file shares)
- CLIENT01: Windows 11 Enterprise (domain-joined employee PC)
- Domain: lab.local
- Network: 192.168.10.0/24 (internal network)

## What I built
- Active Directory domain with OUs (IT, HR, Sales), users and security groups
- DHCP scope (192.168.10.100 - 192.168.10.200) and DNS for the domain
- Shared folders with NTFS permissions per department
- Group Policy: password policy and a mapped drive (H:) for the HR department
- Joined the client to the domain and tested access with a domain user
- Remote Desktop from the server to the client

## Screenshots

### Server
![Server roles](screenshots/01-server-roles.png)
![Users and OUs](screenshots/02-ad-users-ous.png)
![DHCP scope](screenshots/03-dhcp-scope.png)
![NTFS permissions](screenshots/04-ntfs-permissions.png)
![Group Policy](screenshots/05-group-policy.png)
![Password policy](screenshots/06-password-policy.png)

### Client
![IP configuration](screenshots/07-client-ipconfig.png)
![Domain user login](screenshots/09-login-whoami.png)
![Mapped HR drive](screenshots/10-mapped-drive-hr.png)
![Access denied to IT share](screenshots/11-access-denied-it.png)
![Weak password rejected](screenshots/12-password-policy-test.png)
![Remote Desktop session](screenshots/00-RDC-CLIENT.png)

## Tests
- A domain user signs in and the HR drive maps automatically
- An HR user is denied access to \\DC01\IT
- A weak password is rejected by the domain password policy

## Problems I solved
- Setup started again from the ISO after install: removed the ISO from the VM
- "Promote to domain controller" was missing: installed the AD DS role first
- Client could not resolve the domain: removed the extra NAT address from DNS
- Remote Desktop was blocked: enabled the firewall rule and Remote Desktop on the client
- Domain join failed with a wrong password: used the correct Administrator credentials
