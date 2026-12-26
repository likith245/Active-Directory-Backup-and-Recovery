# Active-Directory-Backup-and-Recovery
Hands-on Active Directory backup and object recovery lab using Windows Server 2025, AD Recycle Bin, System State backup and VMware Workstation.
# Active Directory Backup and Recovery

## Project Overview

This project demonstrates Active Directory backup and object recovery using Windows Server 2025 in a VMware Workstation environment. The project focuses on recovering accidentally deleted Active Directory objects and protecting critical domain controller components through System State backup.

## Technologies Used

- Windows Server 2025
- VMware Workstation
- Active Directory Domain Services (AD DS)
- Active Directory Administrative Center (ADAC)
- Active Directory Users and Computers (ADUC)
- Active Directory Recycle Bin
- Windows Server Backup
- System State Backup

## Lab Environment

| Component | Configuration |
|---|---|
| Server | DC01 |
| Domain | likith.lab |
| Operating System | Windows Server 2025 |
| Server Roles | AD DS and DNS |
| Virtualisation | VMware Workstation |
| Backup Storage | 100 GB dedicated disk |

## Project Implementation

- Created organisational units, users and security groups.
- Enabled Active Directory Recycle Bin.
- Simulated accidental deletion of Active Directory objects.
- Troubleshot accidental deletion protection.
- Recovered deleted organisational units and user accounts.
- Configured and verified System State backup using Windows Server Backup.

## Troubleshooting

Encountered an insufficient access rights error while performing Active Directory operations. Investigated administrative permissions and accidental deletion protection to facilitate controlled object deletion and recovery within the lab environment.

## Skills Demonstrated

- Active Directory Administration
- Active Directory Object Recovery
- System State Backup
- User and Group Management
- Organisational Unit Management
- Backup and Disaster Recovery
- Infrastructure Troubleshooting
- Technical Documentation

## Project Documentation

[View Complete Project Documentation (PDF)](./Active-Directory-Backup-and-Recovery.pdf)

The documentation includes lab architecture, configuration procedures, implementation screenshots, troubleshooting and recovery verification.

## Conclusion

This project demonstrates practical experience in Active Directory administration, object recovery and backup management. It highlights the importance of reliable backups, accidental deletion protection and recovery mechanisms in maintaining directory service availability and data integrity.

## Author

**Likith Umesh**

[LinkedIn](https://www.linkedin.com/in/likithu) | [GitHub](https://github.com/likith245)

---

*This project was conducted in an isolated virtual lab environment for educational and professional development purposes.*
