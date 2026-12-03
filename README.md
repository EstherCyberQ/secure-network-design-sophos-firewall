# Network and Windows Server Hardening with Sophos Firewall

**Academic lab · Network segmentation · Active Directory · Proxmox · Security monitoring**

I assessed the security weaknesses of a simulated company after a ransomware incident and configured a lab to address them. The work covered network segmentation, firewall policy, remote access, Windows Server hardening, departmental file permissions, monitoring, and backup planning.

## Security assessment

The scenario included excessive local administrator access, outdated systems, unauthorized software, weak credentials, unlocked sessions, and external exposure of RDP and NAS services. I translated those findings into controls at the network, identity, and endpoint levels.

## Network architecture and firewall policy

I assigned dedicated Sophos Firewall interfaces to the LAN, WAN, servers, administration, hypervisors, and guest network. I defined a separate logical network for VPN clients so that remote access could be controlled through its own firewall rule group.

![Sophos Firewall interfaces assigned to the lab network zones](./sophos-network-zones.webp)

*The interface assignments show how the lab separated user, server, management, hypervisor, and guest traffic.*

I organized firewall rules by source zone and enabled logging on the rules I created. I placed specific blocks, such as restrictions on unauthorized DNS, above broader allow rules. Each source-zone group ended with a deny rule for traffic outside its defined policy.

![Sophos Firewall rule groups organized by source zone](./sophos-firewall-rule-groups.webp)

*The policy view shows separate rule groups for VPN, administration, LAN, servers, hypervisors, and guests, along with a WAN deny rule.*

| Control | How it was applied |
| --- | --- |
| Inter-zone access | Defined permitted traffic by source, destination, and service. |
| Guest isolation | Added explicit deny rules to separate guest traffic from internal networks. |
| Remote access | Designed VPN rules around the internal resources remote users needed. |
| Management access | Restricted access to firewall management services and separated the hypervisor network. |
| DNS and schedules | Restricted DNS to approved resolvers and applied schedules to selected communications. |

### Web filtering

I configured a Sophos web policy to block selected categories, including risky downloads and suspicious content.

![Sophos web filtering policy with block actions for risky downloads and suspicious content](./sophos-web-filtering.webp)

*The policy view shows the categories and block actions configured in the lab.*

## Windows Server and Active Directory hardening

I ran Windows Server as a virtual machine on Proxmox and configured it as a domain controller. I organized users, computers, and groups in Active Directory and created 10 lab accounts across four departments.

![Windows Server Manager open in the Proxmox virtual machine console](./proxmox-windows-server.webp)

*Windows Server running inside the Proxmox lab.*

### Group Policy

I defined Group Policy Objects for credential settings, restrictions on system changes, and endpoint security. The controls covered password requirements, USB restrictions, Windows Firewall, and event auditing.

![Windows Group Policy settings showing restrictions on Control Panel and Command Prompt access](./windows-group-policy.webp)

*This user policy restricted access to Windows Settings, Control Panel, and Command Prompt as part of the lab configuration.*

### Shared folder permissions

I used departmental Active Directory groups to manage access to shared storage.

![Windows share permissions showing departmental Active Directory groups](./windows-share-permissions.webp)

*The share-level settings show the departmental groups. The selected Herencias group has Full Control on the share.*

## Monitoring and validation

I used Sophos Firewall logs to review network activity and Windows Event Viewer to review logons, failed access attempts, and security events. The lab also included Sophos Central, endpoint protection, and Security Heartbeat to connect endpoint health with firewall policy.

I ran controlled checks with Sophos Tester to assess detection, alert generation, and firewall response. These checks covered selected security functions. The report does not include a full connectivity test matrix for every firewall rule.

## Backup and recovery design

The backup plan combined local and Sophos Central copies of the firewall configuration. For Windows Server, I documented a Proxmox backup approach covering the virtual machine, its configuration, and departmental data. I also documented the role of snapshots and proposed a weekly backup schedule as a starting point for the lab.

## What this project demonstrates

I translated risks from a ransomware scenario into specific firewall rules, Windows policies, and file access controls. I also documented how logging, controlled tests, and backups supported the hardened environment.

## Scope

This case study documents the risks identified, the proposed architecture, and how the firewall policies address those risks. Its scope is an academic network security design.
