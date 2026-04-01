# System-Admin-Lab

## Objective

I have put together a series of labs I have conducted to work out what a System or Security Administrator would do in a workplace or organization creating domains and networks, setting up policies and security on Windows servers and setting up Active Directory and GPO (Group Policy Object), as well as file sharing and more. 

### Skills Learned

- Virtualization & VM Setup — Installed and configured Windows Server and Windows 11 Enterprise as virtual machines in VirtualBox, including NAT network creation and adapter configuration.
- Active Directory (AD) — Set up a domain forest, created Organizational Units (OUs) by location, and managed user accounts, groups, and permissions from a centralized server.
- Network Configuration & IP Addressing — Assigned static IPs to the server, configured DNS settings on client machines, and verified connectivity between machines using ipconfig and ping.
- Domain Join & Client Management — Configured the Windows Server as a domain controller and connected client machines to the domain, enabling centralized login and policy enforcement.
- Group Policy (GPO) Fundamentals — Learned the difference between Computer vs. User configurations and Policies vs. Preferences, and how each applies across the network.
- Security Policy Implementation — Deployed multiple GPO-based security measures including password policies, account lockout (brute force protection), USB storage blocking, and Control Panel restrictions.
- User Environment Management — Configured user-facing preferences via GPO such as mapped network drives and enforced desktop wallpapers.

### Tools and Features Used

Software & Platforms

- VirtualBox — Used to create and manage virtual machines
- Windows Server 2025/2022 — Primary server operating system
- Windows 11 Enterprise — Client machine operating system

Windows Server Tools

- Server Manager — Used to install roles and features
- Active Directory Domain Services (AD DS) — Core directory service for managing users and resources
- Group Policy Management Console (GPMC) — Used to create, edit, and manage GPOs
- System Properties — Used to configure the domain on the server

Networking Features

- NAT Network (VirtualBox) — Enabled VM-to-VM communication
- TCP/IPv4 Settings — Used to assign static IPs and DNS addresses
- Windows Firewall Advanced Settings — Used to enable file and print sharing rules
- DHCP — Enabled automatic IP assignment within the NAT network range

Command Line Tools

- Command Prompt (CMD) — Used for network diagnostics
- ipconfig — Verified IP address configuration on each machine
- ping — Tested connectivity between server and client

GPO Policies & Features

- Password Policy — Enforced password rules across the domain
- Account Lockout Policy — Protected against brute force attacks
- Drive Mapping Preference — Mapped shared network drives to users
- Wallpaper Policy — Enforced desktop background via Administrative Templates
- Control Panel Restriction — Blocked user access to PC settings
- USB/Removable Storage Block — Denied all removable storage access

## Steps
<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings" src="https://github.com/user-attachments/assets/162cca2d-1b6a-4758-ab9d-3a6bbcbe3a44" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (1)" src="https://github.com/user-attachments/assets/5488f5cf-81e7-441e-ae78-02f99ae090fc" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (2)" src="https://github.com/user-attachments/assets/f6155525-bb2a-49b1-8292-e47b0d2fd4d3" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (3)" src="https://github.com/user-attachments/assets/28896036-3dd8-4ffa-9f8e-882450d5621e" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (4)" src="https://github.com/user-attachments/assets/aed1c4b6-a245-44b8-8cbe-4a8d259e21fb" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (5)" src="https://github.com/user-attachments/assets/e90a47cf-f709-47a6-b0e4-7d5ed9ee48a9" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (6)" src="https://github.com/user-attachments/assets/c83e5a5a-9ac7-4f60-b9a0-7e7b369bab69" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (7)" src="https://github.com/user-attachments/assets/42a0ec68-4310-44fa-be8b-b406906f209a" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (8)" src="https://github.com/user-attachments/assets/5c30b05a-9e59-4348-81f5-aff3afe72566" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (9)" src="https://github.com/user-attachments/assets/7a3d7be4-30d4-4e81-bc60-5c0b24e67a55" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (10)" src="https://github.com/user-attachments/assets/c5431fb2-d315-466b-b35c-0de1df091c0c" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (11)" src="https://github.com/user-attachments/assets/2556f639-5d02-4596-822e-bb82d579398d" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (12)" src="https://github.com/user-attachments/assets/df9955b2-729f-41c3-9a82-22c8469802f9" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (13)" src="https://github.com/user-attachments/assets/d9355263-0c5c-4f19-b54c-84507b461dc3" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (14)" src="https://github.com/user-attachments/assets/af3bd9d4-a99e-428b-8944-a0d806488977" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (15)" src="https://github.com/user-attachments/assets/080dec8b-7451-48dd-8718-3cb8ec874915" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (16)" src="https://github.com/user-attachments/assets/15a0e121-6b4f-4dad-a57f-4b13a86572a9" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (17)" src="https://github.com/user-attachments/assets/2fb16d6a-7c68-4fe9-8d70-069e1871c309" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (18)" src="https://github.com/user-attachments/assets/1d93d73b-9128-431f-a0c4-68246ac14fe6" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (19)" src="https://github.com/user-attachments/assets/c49d2abc-ff65-4a1a-bc6c-9a23f8e9edde" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (20)" src="https://github.com/user-attachments/assets/f6356ad4-9152-431c-8d7f-4e899e5f2177" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (21)" src="https://github.com/user-attachments/assets/119d63b4-314a-44f6-9dde-a591066894b2" />

<img width="960" height="540" alt="Setup Virtual Network and Domain and configure Windows Server Settings (22)" src="https://github.com/user-attachments/assets/5a4949f9-d4f4-4145-a693-9329401175cd" />
