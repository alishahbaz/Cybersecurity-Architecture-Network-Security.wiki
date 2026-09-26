# SASE

[Home](README) | [Firewalls](Firewalls) | [Segmentation](Segmentation) | [VPNs](VPNs)

## What is SASE?

SASE stands for **Secure Access Service Edge**.

SASE is a modern approach that combines networking and security functions into a single cloud-delivered service.

In simple terms:

> SASE delivers network access and security from the cloud, close to where users and applications are.

## SASE Formula

A simple way to express SASE is:

```text
SASE = SD-WAN + Network Security + Cloud Delivery + Identity Controls
```

More specifically:

```text
SASE = Secure Access + Service Edge + SD-WAN + Cloud Security
```

## Concept Diagram

```mermaid
flowchart LR
  U["Users / Branches / Remote"] --> S["SASE Cloud"]
  S --> R["Applications / Resources"]
  S --> SEC["Security: Firewall, SWG, DLP"]
  S --> NET["Networking: SD-WAN"]
  S --> ID["Identity: AuthN/AuthZ"]
```

## Venn-Style View

SASE lives at the intersection of networking, security, and cloud.

```text
+--------------------------------------------------+
|                 CLOUD DELIVERY                   |
|                                                  |
|   +------------------------------------------+   |
|   |                  SASE                    |   |
|   |                                          |   |
|   |   Network Security  ∩  SD-WAN  ∩  Cloud  |   |
|   |                                          |   |
|   +------------------------------------------+   |
|                                                  |
|  Networking + Security + Cloud = SASE            |
+--------------------------------------------------+
```

## Main Components

### 1. SD-WAN

SD-WAN, or Software-Defined WAN, provides dynamic, software-controlled wide area networking.

It helps organizations:

- Route traffic more flexibly
- Connect branches, offices, and cloud services
- Adjust network paths in real time
- Improve agility

### 2. Network Security

The network security component can include:

- Firewalling
- Secure Web Gateway, SWG
- Data Loss Prevention, DLP
- Threat protection
- Application-aware controls

### 3. Identity and Access Controls

SASE works well with identity-based access.

This includes:

- Authentication
- Authorization
- Access controls
- User and device verification

### 4. Cloud Delivery

SASE is delivered from the cloud.

Cloud delivery provides:

- Scalability
- Elasticity
- Centralized policy
- Faster updates
- Global presence

## Why SASE matters

In older architectures, each function might have been a separate appliance:

- One device for firewalling
- One device for web filtering
- One device for DLP
- One device for WAN routing
- One team for each appliance

SASE combines these into a more unified, cloud-delivered platform.

This helps with:

- Simpler operations
- Centralized policy
- Better scalability
- Faster response to threats
- Support for remote and hybrid work

## SASE and Zero Trust

SASE is closely related to zero trust.

Zero trust means:

- Never implicitly trust users, devices, networks, or applications.
- Verify every request.
- Apply least-privilege access.
- Continuously monitor and re-evaluate trust.

SASE supports zero trust by combining identity, network access, and security policy in one place.

## SASE and Micro-segmentation

Traditional segmentation divides a network into larger zones.

Micro-segmentation goes further by creating many small, tightly controlled zones.

Benefits of micro-segmentation:

- Limits lateral movement
- Protects workloads individually
- Reduces blast radius
- Works well in cloud and data center environments

SASE can work alongside micro-segmentation by providing secure access to workloads while enforcing identity and policy at the edge.

## Key Takeaways

- SASE stands for Secure Access Service Edge.
- SASE combines SD-WAN, network security, identity controls, and cloud delivery.
- SASE is a modern alternative to many separate on-premises appliances.
- SASE supports zero trust and modern distributed networks.
