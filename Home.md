# Network Security

This wiki explains the network security portion of the Cybersecurity Architecture Series in a clear, page-based format.

## Page Map

| Page | What you will learn |
|---|---|
| [Firewalls](Firewalls) | Packet filtering, stateful inspection, proxies, NAT |
| [Segmentation](Segmentation) | DMZs, bastion hosts, tri-homed firewalls, multi-tier segmentation |
| [VPNs](VPNs) | Secure channels over untrusted networks, OSI layer examples |
| [SASE](SASE) | Secure Access Service Edge, SD-WAN, cloud-delivered security |
| [Not Covered](Not-Covered) | Topics mentioned but not covered in this transcript |

## Big-Picture Network Diagram

```mermaid
flowchart LR
  U["External User"] --> FW1["Internet Firewall"]
  FW1 --> WEB["DMZ Web Server"]
  WEB --> FW2["Internal Firewall"]
  FW2 --> APP["Application Tier"]
  APP --> DB["Database"]
```

## Core Principles

1. **Isolate dangerous areas.** Keep untrusted traffic away from sensitive data.
2. **Apply rules at boundaries.** Firewalls decide what can cross between zones.
3. **Use defense in depth.** Do not rely on a single firewall or control.
4. **Protect data in motion.** Use VPNs and encryption over untrusted networks.
5. **Modernize delivery.** SASE combines networking and security in the cloud.

## Suggested Reading Path

1. [Firewalls](Firewalls)
2. [Segmentation](Segmentation)
3. [VPNs](VPNs)
4. [SASE](SASE)