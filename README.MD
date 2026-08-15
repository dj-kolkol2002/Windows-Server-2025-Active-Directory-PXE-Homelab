# Windows Server 2025 Active Directory & PXE Homelab 🚀

![VMware](https://img.shields.io/badge/VMware-Workstation_Pro-607078?style=flat-square&logo=vmware)
![Windows Server](https://img.shields.io/badge/Windows_Server-2025-0078D4?style=flat-square&logo=windows)
![Windows 11](https://img.shields.io/badge/Windows-11_Pro-0078D4?style=flat-square&logo=windows11)
![Active Directory](https://img.shields.io/badge/Active_Directory-AD_DS-0052CC?style=flat-square)
![PowerShell](https://img.shields.io/badge/PowerShell-Automation-5391FE?style=flat-square&logo=powershell)
![IIS](https://img.shields.io/badge/IIS-Intranet-5C2D91?style=flat-square)
![WDS](https://img.shields.io/badge/WDS-PXE_Deployment-0A66C2?style=flat-square)

**Complete Windows Server homelab focused on Active Directory administration, Group Policy, DHCP, file services, IIS and Windows 11 deployment over PXE.**

This project recreates a small company IT environment inside **VMware Workstation Pro**. It was built as a practical Helpdesk / IT Support lab covering day-to-day administration tasks such as domain joins, user and group management, GPO deployment, SMB permissions, DHCP troubleshooting, internal web hosting and network-based Windows deployment.

The lab is intentionally isolated on a **VMware Host-only network** and does not require Internet access for normal operation.

## 🛠️ Technologies

* **VMware Workstation Pro** — desktop hypervisor and isolated virtual networking.
* **Windows Server 2025** — domain controller and member server platform.
* **Windows 11 Pro** — domain-joined workstation and PXE deployment target.
* **Active Directory Domain Services** — users, groups, OUs and domain authentication.
* **DNS Server** — internal name resolution for `company.local`.
* **DHCP Server** — dynamic IPv4 configuration for domain clients and PXE machines.
* **Group Policy** — workstation policies, restrictions, drive mapping and intranet shortcut deployment.
* **SMB / NTFS** — departmental file shares with group-based permissions.
* **IIS** — internal company intranet hosted on `intranet.company.local`.
* **Windows Deployment Services** — PXE boot service for custom WinPE images.
* **Windows ADK + WinPE Add-on** — custom Windows PE creation and deployment tooling.
* **PowerShell / DISM** — diagnostics, image servicing and deployment administration.

## ✨ Features

* **Active Directory domain:** `company.local` with a dedicated OU structure for users, computers, servers and security groups.
* **Role separation:** `DC01` provides AD DS and DNS, while `SRV01` hosts DHCP, IIS, file services and WDS.
* **Departmental access model:** IT, HR, Sales and Management users are separated using Global and Domain Local security groups.
* **AGDLP permissions:** user accounts are assigned to Global Groups, Global Groups to Domain Local resource groups, and permissions are granted to the Domain Local groups.
* **Automatic DHCP:** Windows clients receive addresses from the `10.10.10.100-200` scope and use `DC01` as DNS.
* **Group Policy:** centralized workstation and user configuration, including drive mapping and an intranet desktop shortcut.
* **Department file shares:** users only receive access to the resources required by their group membership.
* **Internal intranet:** a custom IIS dashboard available as `http://intranet.company.local`.
* **PXE deployment:** a clean VMware VM can boot custom WinPE from WDS and launch Windows 11 Setup from an SMB deployment share.
* **Windows 11 TPM validation:** custom WinPE includes the required WMI and SecureStartup components so the VMware vTPM 2.0 device is detected correctly.

## 🏗️ Lab Architecture

```mermaid
flowchart TB
    HOST[VMware Workstation Pro]
    NET[VMnet2 Host-only\n10.10.10.0/24]

    HOST --> NET

    NET --> DC01[DC01\n10.10.10.10\nAD DS + DNS]
    NET --> SRV01[SRV01\n10.10.10.20\nDHCP + File Server + IIS + WDS]
    NET --> C1[CLIENT01\nWindows 11 Pro\nDomain Workstation]
    NET --> C2[CLIENT02 / CLIENT03-PXE\nWindows 11 Deployment Target]

    DC01 --> DOMAIN[company.local]
    SRV01 --> DHCP[DHCP Scope\n10.10.10.100-200]
    SRV01 --> SHARES[SMB Department Shares]
    SRV01 --> IIS[intranet.company.local]
    SRV01 --> PXE[WDS + Custom WinPE]

    PXE --> C2
    SHARES --> C1
    DOMAIN --> C1
    DOMAIN --> C2
```

## 🌐 Network Configuration

| Device | Role | IPv4 | Addressing | DNS |
|---|---|---:|---|---:|
| `DC01` | Domain Controller + DNS | `10.10.10.10/24` | Static | `10.10.10.10` |
| `SRV01` | DHCP + File + IIS + WDS | `10.10.10.20/24` | Static | `10.10.10.10` |
| `CLIENT01` | Windows 11 workstation | `10.10.10.100+` | DHCP | `10.10.10.10` |
| `CLIENT02 / CLIENT03-PXE` | PXE deployment target | `10.10.10.100+` | DHCP | `10.10.10.10` |

**VMware network:** `VMnet2` — Host-only, `10.10.10.0/24`, VMware DHCP disabled.

The lab does not use a default gateway because the environment is intentionally isolated from the Internet.

## 🗂️ Active Directory Structure

```text
company.local
└── Company
    ├── Users
    │   ├── IT
    │   ├── HR
    │   ├── Sales
    │   └── Management
    ├── Computers
    │   ├── Workstations
    │   └── Laptops
    ├── Servers
    └── Groups
```

### Example users

| Department | User |
|---|---|
| IT | Jacob Helpdesk |
| IT | John Smith |
| HR | Mike Epstein |
| Sales | Matthew Trump |
| Management | Peter Manager |

### Global security groups

```text
GG_EMPLOYEES
GG_HELPDESK
GG_IT
GG_HR
GG_SALES
GG_MANAGEMENT
```

### Resource groups

```text
DL_FS_PUBLIC_RW
DL_FS_IT_RW
DL_FS_HR_RW
DL_FS_SALES_RW
DL_FS_MANAGEMENT_RW
```

## 🔐 AGDLP Permission Model

The file server uses the **AGDLP** model instead of assigning NTFS permissions directly to users.

```text
John Smith
    ↓
GG_IT
    ↓
DL_FS_IT_RW
    ↓
\\SRV01\IT
```

Department mapping:

| Global Group | Domain Local Group | Resource | Permission |
|---|---|---|---|
| `GG_EMPLOYEES` | `DL_FS_PUBLIC_RW` | `\\SRV01\Public` | Modify |
| `GG_IT` | `DL_FS_IT_RW` | `\\SRV01\IT` | Modify |
| `GG_HR` | `DL_FS_HR_RW` | `\\SRV01\HR` | Modify |
| `GG_SALES` | `DL_FS_SALES_RW` | `\\SRV01\Sales` | Modify |
| `GG_MANAGEMENT` | `DL_FS_MANAGEMENT_RW` | `\\SRV01\Management` | Modify |

The SMB share layer allows authenticated access, while the **NTFS ACL is the restrictive layer** that determines which department can actually open the data.

## 📁 File Server

Department shares are stored on `SRV01`:

```text
C:\Shares
├── Public
├── IT
├── HR
├── Sales
└── Management
```

Example NTFS configuration for `C:\Shares\IT`:

```text
SYSTEM                  Full Control
Administrators          Full Control
COMPANY\DL_FS_IT_RW    Modify
```

Users from another department do not receive access to the folder even when they know the UNC path.

## 🧩 Group Policy Objects

The following GPOs were created and linked to the appropriate OUs:

| GPO | Purpose |
|---|---|
| `GPO_Workstations` | Workstation-level configuration and inactivity lock policy. |
| `GPO_All_Users` | Common settings for all company users. |
| `GPO_Sales_Restrictions` | Additional user restrictions for the Sales OU. |
| `GPO_Drive_Mapping` | Automatically maps Public and departmental SMB drives. |
| `GPO_Company_Intranet` | Creates a desktop shortcut to the internal IIS intranet. |

### Drive mapping

| Drive | UNC Path | Target |
|---|---|---|
| `P:` | `\\SRV01\Public` | All employees |
| `I:` | `\\SRV01\IT` | `GG_IT` |
| `H:` | `\\SRV01\HR` | `GG_HR` |
| `S:` | `\\SRV01\Sales` | `GG_SALES` |
| `M:` | `\\SRV01\Management` | `GG_MANAGEMENT` |

Group Policy Preferences use **Item-level targeting** so users only receive the drive mappings appropriate to their security group.

## 🌐 IIS Company Intranet

`SRV01` hosts an internal IIS website:

```text
http://intranet.company.local
```

The corresponding DNS A record resolves:

```text
intranet.company.local → 10.10.10.20
```

The portal contains quick links to company shares, internal infrastructure information, announcements and Helpdesk contact information. It is built without external CDN dependencies so it works inside the isolated lab.

## 🚀 PXE / Windows 11 Network Deployment

The deployment process uses **WDS only as the PXE transport for a custom WinPE image**. Windows 11 Setup itself is started from an SMB deployment share.

### Deployment flow

```text
Clean VMware VM without installation ISO
        ↓
UEFI Network Boot
        ↓
SRV01 DHCP
        ↓
SRV01 WDS
        ↓
Custom COMPANY WinPE x64
        ↓
\\SRV01\Deployment
        ↓
Win11\setup.exe
        ↓
Windows 11 Pro installation
```

### Deployment share

```text
C:\Deployment
└── Win11
    ├── boot
    ├── efi
    ├── sources
    ├── support
    └── setup.exe
```

Shared as:

```text
\\SRV01\Deployment
```

### Custom WinPE components

The custom WinPE image was created with Windows ADK and the WinPE Add-on and includes:

```text
WinPE-WMI
WinPE-SecureStartup
WinPE-NetFX
WinPE-Scripting
WinPE-PowerShell
```

`WinPE-WMI` and `WinPE-SecureStartup` were required to correctly expose the VMware virtual TPM to Windows Setup.

TPM validation from WinPE confirmed:

```text
SpecVersion              : 2.0
IsEnabled_InitialValue   : True
IsActivated_InitialValue : True
```

### WDS and DHCP coexistence

Because DHCP and WDS are hosted on the same server, WDS was configured not to bind directly to the DHCP port:

```cmd
wdsutil /Set-Server /UseDhcpPorts:No /DhcpOption60:Yes
```

## ⚙️ The Process

1. **Virtual Network:** Created an isolated VMware `VMnet2` Host-only network using `10.10.10.0/24`.
2. **Domain Controller:** Configured `DC01` with a static IP, installed AD DS and DNS, and created the `company.local` forest.
3. **Directory Structure:** Created departmental OUs, users and Global security groups.
4. **Member Server:** Joined `SRV01` to the domain and moved it into the dedicated Servers OU.
5. **Domain Workstation:** Joined Windows 11 to the domain and validated domain authentication using `whoami`.
6. **DHCP:** Installed and authorized DHCP on `SRV01`, then created a `10.10.10.100-200` client scope.
7. **Group Policy:** Created and linked workstation/user GPOs, including restrictions and automatic drive mappings.
8. **File Services:** Built department shares and implemented SMB + NTFS permissions using AGDLP.
9. **IIS:** Hosted an internal company intranet and created the DNS record `intranet.company.local`.
10. **WDS / WinPE:** Installed WDS, ADK and the WinPE Add-on, then built a custom x64 WinPE boot image.
11. **PXE:** Booted a clean VMware VM through UEFI network boot and downloaded `boot.wim` from WDS.
12. **Windows Deployment:** Connected WinPE to `\\SRV01\Deployment` and launched Windows 11 Setup over SMB.
13. **Post-deployment:** Installed Windows 11, joined the new workstation to the domain and applied the same GPO environment.

## 📊 Proof of Concept / Testing

### VMware Virtual Network

![VMware Virtual Network](img/01-vmware-network.png)

**Action:** The VMware Virtual Network Editor shows the isolated `VMnet2` network used by all servers and clients. VMware DHCP is disabled because address assignment is handled by the DHCP role on `SRV01`.

### Active Directory OU Structure

![Active Directory Structure](img/02-active-directory-structure.png)

**Action:** The `Company` OU separates users, computers, servers and security groups, providing a clean structure for administration and targeted Group Policy application.

### Department Users

![AD Users](img/03-ad-users-ou.png)

**Action:** Domain users are organized into departmental OUs such as IT, HR, Sales and Management. This allows user-based GPOs to be linked to the correct organizational units.

### Active Directory Security Groups

![AD Security Groups](img/04-ad-security-groups.png)

**Action:** Global security groups represent departments and roles, including `GG_IT`, `GG_HR`, `GG_SALES`, `GG_MANAGEMENT`, `GG_HELPDESK` and `GG_EMPLOYEES`. These groups are later nested into Domain Local resource groups for AGDLP-based access control.

### DHCP Lease Assignment

![DHCP Leases](img/05-dhcp-leases.png)

**Action:** `SRV01` successfully assigns dynamic addresses from the configured DHCP scope. Domain clients receive `DC01` (`10.10.10.10`) as their DNS server so Active Directory name resolution continues to work correctly.

### Group Policy Management

![Group Policy Management](img/06-gpo-management.png)

**Action:** Central GPOs are created and linked to the appropriate OUs for workstation settings, user restrictions, mapped drives and deployment of the internal intranet shortcut.

### Group Policy Result

![GPResult](img/07-gpo-result.png)

**Action:** `gpresult` confirms that the expected user and computer policies are being applied successfully on the Windows 11 domain workstation.

### File Server Shares

![File Server Shares](img/08-file-server-shares2.png)

**Action:** `SRV01` hosts separate Public, IT, HR, Sales and Management resources. Access is controlled by NTFS permissions assigned to Domain Local security groups rather than directly to individual users.

### Automatically Mapped Network Drives

![Mapped Network Drives](img/9-network-drives.png)

**Action:** Group Policy Preferences automatically map only the drives relevant to the signed-in user. An IT user receives the Public and IT shares without manual configuration.

### Internal IIS Intranet

![Company Intranet](img/10-intranet.png)

**Action:** The internal portal is available at `http://intranet.company.local`, confirming that IIS, internal DNS and workstation connectivity are working together correctly.

### PXE Network Boot

![PXE Boot](img/11-pxe-boot.png)

**Action:** A clean VMware virtual machine contacts `SRV01` over PXE and begins downloading the custom `boot.wim` image from WDS without using a locally attached Windows installation ISO.

### Custom WinPE Environment

![Custom WinPE](img/12-winpe.png)

**Action:** The PXE client successfully enters the custom WinPE environment. This image contains the components required for network deployment and Windows 11 hardware validation, including WMI, SecureStartup and PowerShell support.

### Windows 11 Deployed over PXE

![Windows 11 Deployed](img/13-windows11-deployed.png)

**Action:** Windows 11 is successfully installed on the previously empty deployment VM after booting from WDS and launching Windows Setup from the SMB deployment share on `SRV01`.

### Windows 11 Disk Selection during Network Deployment

![Windows 11 Disk Selection](img/14-windows11-disk-selection.png)

**Action:** Windows Setup runs from the network deployment source and detects the local VMware NVMe disk, allowing a normal clean installation to continue even though the VM was started without an installation ISO.

## 🧪 Validation Commands

Useful commands used during testing and troubleshooting:

```powershell
# Verify domain membership
Get-CimInstance Win32_ComputerSystem | Select Name,Domain,PartOfDomain

# Verify applied security identity
whoami
whoami /groups

# DNS / Active Directory service discovery
nslookup company.local
nslookup -type=SRV _ldap._tcp.dc._msdcs.company.local

# DHCP verification
ipconfig /all

# Group Policy
GPUpdate /force
GPResult /r

# SMB mappings
net use

# NTFS permissions
icacls C:\Shares\IT

# WDS / DHCP services
Get-Service WDSServer,DHCPServer

# WinPE image servicing
Dism /Get-MountedImageInfo
Dism /Image:C:\WinPE_amd64\mount /Get-Packages /Format:Table
```

## 🧯 Troubleshooting Highlights

This project also included several real troubleshooting scenarios:

* **Incorrect subnet mask on DC01:** a `/32` mask prevented communication with `SRV01`; correcting it to `/24` restored local routing.
* **Windows Firewall:** ICMP and DNS communication initially failed even though VMware networking and ARP resolution were working.
* **Incorrect domain join:** `COMPANY.LOCAL` was accidentally entered as a Workgroup name instead of joining the Active Directory domain.
* **SMB access denied:** NTFS permissions were corrected after `Authenticated Users` had been granted excessive Full Control.
* **Empty resource groups:** mapped drives existed, but access failed until `GG_*` groups were correctly nested inside the corresponding `DL_FS_*` groups.
* **Stale WDS image:** Windows 11 Setup initially reported missing TPM 2.0 because WDS was serving an older WinPE image.
* **WinPE servicing:** the custom image was rebuilt and verified with `WinPE-WMI` and `WinPE-SecureStartup`, allowing the VMware vTPM 2.0 device to be detected correctly.

## 💡 What I Learned

* Designing a clean Active Directory OU and group structure for a small company environment.
* Understanding the difference between local users, domain users, computer accounts and domain membership.
* Configuring DNS correctly for Active Directory and troubleshooting SRV records.
* Deploying DHCP in an Active Directory domain and validating dynamic leases.
* Creating and troubleshooting Group Policy Objects and Group Policy Preferences.
* Implementing AGDLP instead of assigning file permissions directly to individual users.
* Understanding the relationship between SMB share permissions and NTFS permissions.
* Hosting and resolving an internal IIS website through Windows DNS.
* Building and servicing custom WinPE images with Windows ADK and DISM.
* Deploying Windows 11 to an empty virtual machine through PXE, WDS and a network deployment share.
* Troubleshooting Windows Firewall, IP addressing, domain joins, security tokens, WDS images and TPM detection.

## 🚀 What Can Be Improved

* Create a dedicated low-privilege `svc_deployment` account instead of using a domain administrator for deployment share access.
* Add an unattended `unattend.xml` file to automate Windows 11 installation and OOBE.
* Automatically map the deployment share and launch Windows Setup from `Startnet.cmd`.
* Automatically rename and join newly deployed computers to the domain.
* Add WSUS or another patch-management solution for centralized update management.
* Add Windows Server Backup and scheduled backup testing for Active Directory and file shares.
* Deploy a second Domain Controller for redundancy and DNS failover.
* Add certificate services and HTTPS to the internal IIS portal.
* Introduce a routed/NAT lab network for controlled Internet access while keeping the internal domain isolated.

## 💻 How to Run the Project

1. Start `DC01` and verify AD DS and DNS are operational.
2. Start `SRV01` and verify DHCP, file services, IIS and WDS are running.
3. Ensure all VMs use the VMware `VMnet2` Host-only network.
4. Start a domain workstation and confirm it receives an address from the `10.10.10.100-200` DHCP scope.
5. Log in with a domain user and validate Group Policy using:

```cmd
whoami
gpupdate /force
gpresult /r
```

6. Verify the mapped drives appropriate to that user's department.
7. Open the internal portal:

```text
http://intranet.company.local
```

8. For PXE deployment, start a clean UEFI VM with no installation ISO and select **EFI Network Boot**.
9. The VM should obtain a DHCP lease, contact WDS and boot `COMPANY WinPE x64`.
10. From WinPE, connect to the deployment share and launch Windows 11 Setup:

```cmd
net use Z: \\SRV01\Deployment /user:COMPANY\Administrator *
Z:\Win11\setup.exe
```

> [!NOTE]
> This environment was created for educational and portfolio purposes. The `company.local` namespace, simplified trust model and deployment credentials are suitable for an isolated homelab, not a production Active Directory design.

## 📂 Repository Structure

```text
.
├── README.MD
└── img
    ├── 01-vmware-network.png
    ├── 02-active-directory-structure.png
    ├── 03-ad-users-ou.png
    ├── 04-ad-security-groups.png
    ├── 05-domain-computers.png
    ├── 06-dhcp-leases.png
    ├── 07-gpo-management.png
    ├── 08-gpo-result.png
    ├── 09-file-server-shares.png
    ├── 10-network-drives.png
    ├── 11-intranet.png
    ├── 12-wds-boot-image.png
    ├── 13-pxe-boot.png
    ├── 14-winpe.png
    ├── 15-winpe-tpm.png
    ├── 16-windows11-deployed.png
    └── 17-file-permissions.png
```
