# Active Directory Security Lab

A hands-on Active Directory security lab built with Windows Server, Windows 11, and Kali Linux in Oracle VirtualBox. The project documents domain setup, user and group management, network discovery, LDAP enumeration, BloodHound analysis, Wireshark traffic review, security checks, and password-policy improvements.

> **Important:** This repository contains the screenshot evidence available in the supplied project archive. The archive did not contain a separate Phase 1 folder, the PowerPoint, or the speaker-notes document. Add those final deliverables before submitting if your instructor expects them in GitHub.

## Project goals

- Build and test a small Active Directory domain.
- Learn how domain users, groups, computers, and service accounts are organized.
- Discover lab systems and services with Nmap.
- Review domain information through authenticated LDAP searches.
- Examine Active Directory relationships with BloodHound.
- Capture and inspect network traffic with Wireshark.
- Review password, account-lockout, and SMB security settings.
- Document what worked, what did not work, and the changes made.

## Lab environment

| Component | Role | Lab address |
|---|---|---|
| Windows Server | Active Directory domain controller and DNS | `192.168.56.2` |
| Windows 11 | Domain-joined client | `192.168.56.106` |
| Kali Linux | Scanning and enumeration workstation | `192.168.56.107` |

- Virtualization: Oracle VirtualBox
- Network: Host-only lab network
- Domain: `Majdomain.com`

Use these addresses only as a reference for recreating this isolated lab. Your own VM addresses may be different.

## Repository contents

The folders below contain the screenshots and evidence saved during the project.

| Folder | Evidence |
|---|---|
| `Phase 2 AD Configuration/` | Organizational units, users, security groups, group membership, computer account, and domain membership |
| `Phase 3 Setup/` | BloodHound startup and dashboard evidence |
| `Phase 4 Nmap/` | Network discovery, domain controller, and Windows client scans |
| `Phase 5 LDAP/` | Domain connectivity, DNS, LDAP user/group/computer enumeration, and service checks |
| `Phase 6 BloodHound/` | SharpHound collection, import, domain relationships, and reviewed privilege paths |
| `Phase 7 WireShark/` | Live capture and DNS, LDAP, and Kerberos traffic evidence |
| `Phase 8 Security Review/` | Password policy, group membership, administrator checks, and SMB settings |
| `Phase 9 Security Improvements/` | Updated password policy and final verification screenshots |
| `Phase 10 Kerberos Demo/` | Service account, SPN, LDAP verification, and Kerberos test evidence |

**Phase 1 note:** The supplied ZIP did not include a folder named Phase 1. Some initial setup evidence is present elsewhere, including the Windows client domain-membership screenshot. Add any separate Phase 1 screenshots or notes you still have before final submission.

## Main results

### Active Directory configuration

The lab domain was `Majdomain.com`. The project included organizational units for users, groups, computers, and service accounts. Three test users were created:

- Alex Morgan (`amorgan`)
- Jordan Lee (`jlee`)
- Taylor Patel (`tpatel`)

Security groups included:

- `GG_Lab_Employees`
- `GG_HR_Users`
- `GG_IT_Support`

Group membership and domain information were checked through Active Directory tools and LDAP.

### Network and directory testing

- Nmap was used to discover the domain controller and Windows client and review exposed services.
- Anonymous LDAP searches were blocked.
- Authenticated LDAP searches were successful and used to review domain objects.
- BloodHound data was collected and reviewed. No path from the test users to Domain Admins was identified in the data collected.
- Wireshark was used to capture and inspect lab network traffic, including DNS, LDAP, and Kerberos packets.

### Security review and improvements

The original domain password policy had a 7-character minimum password length and no account-lockout threshold. The policy was changed to:

| Setting | Updated value |
|---|---:|
| Minimum password length | 12 characters |
| Account lockout threshold | 5 failed attempts |
| Account lockout duration | 15 minutes |
| Lockout observation window | 15 minutes |

SMB settings were also reviewed. SMB1 was disabled, SMB2 was enabled, and SMB security signing was required.

### Service account and Kerberos test

A lab service account named `svc_lab` was created in the Service Accounts organizational unit. An SPN was added and verified on Windows Server, then found through LDAP from Kali Linux. The account belonged to Domain Users.

A Kerberos service-ticket request was attempted but returned an error. **A service ticket was not successfully extracted, and no password was cracked.** The completed work was creating and reviewing the service account and verifying its SPN.

## Quickstart: reviewing this repository

1. Download or clone this repository.
2. Open the phase folder you want to review.
3. Open the PNG screenshots to see the evidence for that phase.
4. Read the results and limitations in this README.
5. Use the screenshots alongside the final presentation and technical report.

### Clone with Git

```bash
git clone https://github.com/YOUR-USERNAME/Active-Directory-Security-Lab.git
cd Active-Directory-Security-Lab
```

Replace `YOUR-USERNAME` with your GitHub username after creating the repository.

## Recreating the lab workspace

1. Install Oracle VirtualBox.
2. Create an isolated host-only network.
3. Prepare a Windows Server VM, a Windows 11 VM, and a Kali Linux VM.
4. Configure Windows Server with Active Directory Domain Services and DNS.
5. Create the `Majdomain.com` domain.
6. Join the Windows 11 client to the domain.
7. Configure Kali Linux so it can communicate with the lab systems.
8. Take snapshots before testing and keep the lab isolated from production networks.

Do not expose a practice domain controller or intentionally vulnerable test environment to the public internet.

## Tools used

- Oracle VirtualBox
- Windows Server / Active Directory Domain Services
- Windows 11
- Kali Linux
- Nmap
- LDAP utilities
- BloodHound / SharpHound
- Wireshark
- PowerShell

## Troubleshooting notes

- **VMs cannot communicate:** Confirm that all lab VMs are attached to the same host-only network and check their IP addresses.
- **Domain join or DNS problems:** Confirm that the Windows client uses the domain controller for DNS and can resolve `Majdomain.com`.
- **LDAP anonymous search fails:** This was expected in the lab. Use an authorized lab account for authenticated LDAP queries.
- **BloodHound does not start or connect:** Check that its required database service is running, confirm the local connection settings, and review available memory.
- **Kerberos ticket request returns an error:** Check DNS resolution, time synchronization, SPN spelling, account status, and the exact error. In this project the request was unsuccessful, so no ticket extraction or password cracking is claimed.

## FAQ

**Was a Kerberos service ticket successfully extracted?**  
No. The request returned an error. The service account and SPN were still created and verified.

**Did BloodHound show a path from the test users to Domain Admins?**  
No such path was identified in the data collected for this lab.

**Was anonymous LDAP access available?**  
No. Anonymous searches were blocked; authenticated searches worked.

**What security improvement was made?**  
The minimum password length was raised to 12 characters, and account lockout was configured for 5 failed attempts and 15 minutes.

**Is this a production network?**  
No. This was an isolated educational lab in VirtualBox.

## Suggested final submission checklist

- [ ] Add the final PowerPoint presentation.
- [ ] Add the separate speaker-notes document.
- [ ] Add the final technical report (DOCX or PDF), if required by the instructor.
- [ ] Add any missing Phase 1 evidence.
- [ ] Check that screenshots do not expose real passwords, tokens, or unrelated personal information.
- [ ] Create a public or instructor-accessible GitHub repository.
- [ ] Upload all project files and confirm the README appears on the repository home page.
- [ ] Submit the GitHub repository URL to the instructor.

## Demo

A demo recording or short walkthrough is optional but recommended by the project rubric. Add a link here if you record one:

`[Add demo video link]`

## Project context

This project was completed as an educational Active Directory security lab. All scanning, enumeration, and testing were performed against the user's own virtual machines in an isolated host-only environment. The purpose was learning and defensive security review.
