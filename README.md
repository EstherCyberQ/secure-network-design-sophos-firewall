# Network and Windows Server Hardening with Sophos Firewall

**Academic lab · Network segmentation · Active Directory · Proxmox · Security monitoring**

I assessed the security weaknesses of a simulated company after a ransomware incident and configured a lab to address them. The work covered network segmentation, firewall policy, remote access, Windows Server hardening, departmental file permissions, monitoring, and backup planning.

## Security assessment

The scenario included excessive local administrator access, outdated systems, unauthorized software, weak credentials, unlocked sessions, and external exposure of RDP and NAS services. I translated those findings into controls at the network, identity, and endpoint levels.

## Network architecture and firewall policy

I separated VPN access, administration, user devices, servers, hypervisors, and guest systems into distinct network zones. Windows Server ran as a virtual machine on Proxmox.

I organized Sophos Firewall rules by source zone and enabled traffic logging on the rules I created. The rule order mattered: specific blocks, such as unauthorized DNS, were evaluated before broader allow rules. Each source-zone group ended with a deny rule so that traffic outside the defined policy was blocked.

| Control | How it was applied |
| --- | --- |
| Inter-zone access | Allowed traffic based on the source, destination, and service required for each task. |
| Guest isolation | Added explicit deny rules to separate guest traffic from internal networks. |
| Remote access | Designed VPN access around the internal resources each group needed. |
| Management access | Restricted where firewall management services could be reached and isolated the hypervisor network. |
| DNS and schedules | Restricted DNS to approved resolvers and used schedules for selected communications. |

## Windows Server and Active Directory hardening

I configured a Windows Server domain controller and organized users, computers, and groups in Active Directory. I created 10 lab accounts across four departments and assigned users to departmental security groups so that access could be managed centrally.

I defined Group Policy Objects for credential settings, restrictions on system changes, and endpoint security. The controls covered password requirements, access to system settings, USB restrictions, Windows Firewall, and event auditing.

I also configured departmental file storage and used security groups to assign permissions. This applied the same least-privilege model to shared files that I used for network access.

## Monitoring and validation

I used Sophos Firewall logs to review network activity and Windows Event Viewer to review logons, failed access attempts, and security events. The lab also included Sophos Central, endpoint protection, and Security Heartbeat to connect endpoint health with firewall policy.

I used Sophos Tester for controlled checks of threat detection, alert generation, and firewall response. These checks addressed specific security functions. The report does not include a full connectivity test matrix for every firewall rule.

## Backup and recovery design

The backup plan combined local and Sophos Central copies of the firewall configuration. For Windows Server, I documented a Proxmox backup approach covering the virtual machine, its configuration, and departmental data. I also documented the role of snapshots in the lab and proposed a weekly backup schedule as a starting point.

## What this project demonstrates

I turned security findings into concrete changes across firewall policy, Windows administration, and file access. Logging and controlled checks were part of the design so the controls could be reviewed after configuration.

## Scope

This case study documents the risks identified, the proposed architecture, and how the firewall policies address those risks. Its scope is an academic network security design.
