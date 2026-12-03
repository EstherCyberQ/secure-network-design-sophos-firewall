# Secure Network Design and Hardening with Sophos Firewall

**Academic case study · Network segmentation · Remote access · Firewall hardening**

I assessed the security risks in a business network scenario and designed a hardened infrastructure around Sophos Firewall. The project focused on reducing unnecessary exposure, separating systems by function, and controlling how administrators and remote users access internal resources.

## Security assessment

| Risk identified | Why it mattered | Proposed control |
| --- | --- | --- |
| Excessive local administrator privileges | Users had more access than their day-to-day tasks required. | Apply least privilege and restrict administrative access. |
| Outdated systems and unauthorized software | Unsupported or unmanaged software increased the attack surface. | Define patch management and software installation controls. |
| Exposed RDP and NAS access | Internal services could be reached from outside the network. | Review inbound access and use a VPN for authorized remote connections. |
| Weak passwords and unlocked sessions | Poor credential and session controls increased the risk of unauthorized access. | Strengthen authentication and enforce session locking. |

## Network and access design

I separated administration, user devices, servers, hypervisors, and guest systems into distinct network zones. I then defined firewall rules by source and destination zone so each group could reach the services required for its role. The design included VPN access for remote users and a dedicated zone for the Proxmox virtualization infrastructure.

## Sophos Firewall hardening

- **Management access:** Defined local service access controls to restrict where the firewall could be administered from.
- **Traffic between zones:** Designed explicit rules for required connections and a default policy for other traffic.
- **Remote access:** Designed VPN access around authentication and the internal resources each group needed.
- **Additional controls:** Reviewed intrusion prevention, web filtering, HTTPS inspection, and multifactor authentication as part of the hardening design.

## Scope

This case study documents the risks identified, the proposed architecture, and how the firewall policies address those risks. Its scope is an academic network security design.
