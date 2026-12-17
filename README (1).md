# Enterprise Network Homelab

A self-managed network and systems administration lab designed to develop practical experience with enterprise-style networking, firewall administration, virtualization, secure remote access, self-hosted applications, and identity management.

The environment separates wired infrastructure from VPN-routed wireless clients and supports both virtualized and dedicated physical workloads. It is an actively maintained personal lab, not a production enterprise network.

## Network Architecture

The following logical topology represents the documented environment. Address ranges, private domain names, and workload-specific identifiers have been omitted for privacy. Connections represent logical relationships, not a verified physical port map.

```mermaid
flowchart TD
    INTERNET["Internet / ISP"] --- FW["OPNsense firewall"]
    REMOTE["Remote client"] -. "WireGuard tunnel" .-> FW
    FW -. "OpenVPN tunnel" .-> VPN["Commercial VPN provider"]
    FW --- SW["Cisco Catalyst 1200"]

    subgraph LAN["Wired infrastructure LAN"]
        direction TB
        NAS["TrueNAS SCALE"]
        PC["Personal workstation"]
        AUTO["Dedicated automation PC"]
        PVE["Proxmox VE"]
        GENERAL["Additional VM workload"]
    end

    SW --- NAS
    SW --- PC
    SW --- AUTO
    SW --- PVE
    SW --- GENERAL

    subgraph WIFI["Wireless VLAN 5"]
        AP["TP-Link EAP650 access point"]
        CLIENTS["Wireless clients"]
        AP --- CLIENTS
    end

    SW --- AP
```

The additional VM is represented as a logical LAN endpoint; its hypervisor placement is not independently confirmed.

## Technology Stack

| Technology | Role |
| --- | --- |
| OPNsense | Firewall, DHCP, routing, VPN termination and network policy |
| Cisco Catalyst 1200 | Managed switching and VLAN connectivity |
| TP-Link EAP650 | Power-over-Ethernet wireless access point |
| OpenVPN | Outbound VPN tunnel for selected wireless traffic |
| WireGuard | Remote access to private network resources |
| Proxmox VE | Virtual machine hosting and management |
| TrueNAS SCALE | Network-attached storage |
| Pi-hole | DNS filtering |
| Windows Server 2025 | Active Directory Domain Services lab |
| Windows 11 | Domain-joined lab client and dedicated automation host |
| Docker | Containerized application hosting |
| n8n | Self-hosted workflow automation |

## Network Segmentation and Routing

| Logical network | Purpose | Documented routing behavior |
| --- | --- | --- |
| Infrastructure LAN | Servers, wired clients, storage and lab services | Normal internet gateway through OPNsense |
| Wireless VLAN 5 | Wireless clients connected through the managed access point | Selected outbound traffic routed through OpenVPN |
| WireGuard tunnel network | Authenticated remote access clients | Firewall-controlled access to permitted private resources |

OPNsense serves as the network gateway, provides DHCP through dnsmasq, and enforces routing and firewall policies. The managed switch provides VLAN connectivity between the firewall and access point. VLAN-specific routing keeps the wireless VPN policy separate from normal wired internet access.

The lab includes DNS filtering through Pi-hole. DNS routing for the wireless VPN segment was configured to use the VPN path; the complete current per-client DNS configuration has not been re-audited.

### Policy-Based VPN Routing

```mermaid
flowchart LR
    WIRED["Wired LAN clients"] --> FW["OPNsense"]
    WIFI["Wireless VLAN 5 clients"] --> FW
    FW -->|"Default WAN gateway"| WAN["ISP internet"]
    FW -->|"VLAN 5 gateway policy"| TUNNEL["OpenVPN tunnel"]
    TUNNEL --> VPN["VPN provider egress"]
    VPN --> INTERNET["Internet services"]
    WAN --> INTERNET
```

- **Outbound VPN:** OPNsense applies a gateway policy to the wireless subnet so that its traffic uses a commercial OpenVPN tunnel instead of the ordinary WAN route.
- **Direct WAN:** Wired infrastructure retains the normal internet route.
- **Remote access:** WireGuard provides a separate inbound tunnel for connecting to permitted internal resources from outside the network.

An important distinction is that the outbound VPN changes the egress path for selected clients, whereas WireGuard enables remote access to the private network. VPN failure behavior, IPv6 handling, DNS leak prevention, and the complete inter-VLAN access matrix require further verification.

### Remote Access

```mermaid
flowchart LR
    LAPTOP["Authorized remote client"] -->|"Encrypted WireGuard tunnel"| FW["OPNsense"]
    FW -->|"Firewall rules"| LAN["Permitted LAN resources"]
    LAN --> HOST["Remote administration target"]
```

Remote access to an internal Windows endpoint has previously been tested using WireGuard and Remote Desktop. Public endpoint details, peer addresses, and VPN keys are intentionally omitted.

## Virtualization and Storage

```mermaid
flowchart TD
    SW["Managed switch"] --- PVE["Physical Proxmox VE host"]
    SW --- NAS["TrueNAS SCALE storage server"]

    subgraph VMS["Proxmox virtual infrastructure"]
        AD["Windows Server 2025 - AD DS"]
        LABCLIENT["Windows 11 domain-joined lab VM"]
        DNS["Pi-hole VM"]
    end

    PVE --- AD
    PVE --- LABCLIENT
    PVE --- DNS
    LABCLIENT -. "Domain authentication" .-> AD
```

The virtual infrastructure supports Windows domain administration, endpoint testing, and DNS filtering. TrueNAS provides an independent network storage layer; the diagram does not imply that every VM disk is hosted on network storage.

- Manage virtualized operating systems within Proxmox.
- Maintain an Active Directory domain and domain-joined Windows client for identity testing.
- Provide DNS filtering using a Pi-hole VM.
- Use dedicated network storage for files and backups as applicable.

## Identity and Access Management

The Windows identity lab provides a dedicated environment for Active Directory administration, domain authentication, and endpoint testing.

```mermaid
flowchart LR
    subgraph ADLAB["Windows identity lab"]
        AD["Active Directory Domain Services"]
        WIN["Domain-joined Windows client"]
        WIN -->|"Domain authentication"| AD
    end

    ENTRA["Microsoft Entra ID"] -. "Hybrid identity integration to verify" .-> AD
```

- Windows Server 2025 Active Directory domain and domain-joined Windows 11 lab VM.
- Microsoft Entra ID Connect has been attempted; sustained synchronization has not been confirmed.
- Future work includes validating hybrid identity synchronization and documenting account administration and access policies.

The dashed relationship indicates an unverified integration, not completed functionality.

## Self-Hosted Automation

A separate physical Windows host runs n8n in Docker. The automation service integrates scheduled workflows, host-side media processing services, shared file access, JavaScript transformations, and authenticated external APIs. Separating this workload from the virtualization host helps keep their roles distinct.

```mermaid
flowchart LR
    subgraph HOST["Dedicated automation host"]
        subgraph D["Docker"]
            N8N["n8n"]
        end
        SERVICE["Local processing services"]
        MEDIA["Media storage"]
        N8N -->|"HTTP requests"| SERVICE
        SERVICE --> MEDIA
        MEDIA -->|"Mounted file access"| N8N
    end
    N8N -->|"Authenticated API requests"| API["External APIs"]
```

The automation workflows are documented separately in the public n8n automation portfolio project. Channel identities, credentials, and private operational details are excluded from this network documentation.

## Security Considerations

### Implemented or previously documented

- Centralized edge firewall and routing through OPNsense.
- Wireless VLAN segmentation and policy-based VPN routing.
- WireGuard-based remote access.
- DNS filtering through Pi-hole.
- Separate dedicated and virtualized application workloads.
- Credential references and private identifiers excluded from public portfolio exports.

### Hardening and validation roadmap

- Audit inter-VLAN rules and document allowed traffic flows using least privilege.
- Validate VPN fail-closed behavior, DNS handling and IPv6 routing.
- Review administrative service exposure and enforce restricted management access.
- Verify application secrets, storage permissions, backups and restoration procedures.
- Add centralized logging and infrastructure monitoring.
- Validate Active Directory and hybrid identity configuration with test accounts.

No firewall backups, public IPs, private addressing, domain names, MAC addresses, credentials, VPN peer configurations, or work-related identifiers are published here.

## Configuration Status

Status is based on prior setup notes and reported tests, not a live network discovery or a current security audit.

| Component | Status |
| --- | --- |
| OPNsense, Cisco switch and EAP650 | Documented operational |
| Wired LAN and wireless VLAN 5 | Documented configured |
| OpenVPN policy routing | Previously configured and tested |
| WireGuard remote access | Previously tested |
| Proxmox and TrueNAS | Documented operational |
| Pi-hole VM | Documented configured |
| Active Directory and domain-joined Windows client | Documented configured |
| Dedicated n8n automation host | Documented operational |
| Additional VM | Confirmed present; hypervisor placement not verified |
| Entra ID hybrid integration | Attempted; current synchronization status unverified |
| Comprehensive firewall, DNS and VPN security tests | Pending validation |

## Skills Demonstrated

- Network design, managed switching, and VLAN segmentation
- Firewall administration, policy-based routing, and VPN configuration
- DHCP and DNS administration
- Hypervisor and virtual machine administration
- Network storage management
- Windows Server administration
- Active Directory fundamentals
- Docker deployment and application networking
- API integration and workflow automation
- Secure technical documentation and configuration sanitization

## Project Status

Active personal infrastructure lab. Documentation will evolve as the network changes and additional identity integrations and security controls are implemented and tested.

The topology and diagrams are intentionally logical and sanitized. This repository demonstrates the design and documented implementation of the environment; it is not a complete deployment guide or a claim of enterprise production readiness.
