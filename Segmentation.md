# Segmentation

[Home](README) | [Firewalls](Firewalls) | [VPNs](VPNs) | [SASE](SASE)

## What segmentation is

Segmentation divides a network into separate zones with controlled paths between them.

Instead of allowing all systems to talk to each other freely, segmentation creates boundaries. Traffic can only move between zones when explicitly allowed.

A simple way to think about zones is:

```mermaid
flowchart LR
  R["Red Zone — Untrusted"] -->|controlled| Y["Yellow Zone — DMZ / Semi-trusted"]
  Y -->|controlled| G["Green Zone — More Trusted"]
```

## Why segmentation matters

Segmentation helps you:

- Limit the spread of an attack
- Protect sensitive data
- Isolate public-facing services
- Reduce lateral movement
- Enforce least privilege at the network level
- Improve defense in depth

## Architecture Options

### 1. Bastion Host

A bastion host is an exposed server that sits at the network edge. It is the last line of defense for a public-facing service.

```mermaid
flowchart LR
  I["Internet"] --> B["Bastion Web Server"]
  B --> FW["Firewall"]
  FW --> IN["Internal Network"]
```

This model was used in the early Internet. It avoids exposing the internal network directly, but it is weak by modern standards.

Pros:

- Simple
- Low cost
- Easy to understand

Cons:

- Very limited isolation
- If the bastion host is compromised, attackers may be able to move inward
- Not recommended for modern networks

---

### 2. Tri-homed Firewall

A tri-homed firewall is a single firewall with multiple network interfaces, often three.

```mermaid
flowchart TB
  I["Internet"] --- NIC1["NIC 1"]
  D["DMZ"] --- NIC2["NIC 2"]
  IN["Internal"] --- NIC3["NIC 3"]
  NIC1 --- FW["Tri-Homed Firewall"]
  NIC2 --- FW
  NIC3 --- FW
```

The firewall separates:

- Internet traffic
- DMZ traffic
- Internal traffic

Pros:

- Low cost
- Simple
- Can be useful for small or home networks
- Can isolate guest or IoT devices

Cons:

- Single point of failure
- More complex than a simple home router
- Less defense in depth than using multiple firewalls

---

### 3. Basic DMZ

A basic DMZ, or demilitarized zone, uses at least two firewalls to separate the Internet, the DMZ, and the internal network.

```mermaid
flowchart LR
  I["Internet"] --> FW1["Internet Firewall"]
  FW1 --> WEB["Web Server"]
  WEB --> FW2["Internal Firewall"]
  FW2 --> APP["Internal Applications"]
  APP --> DB["Database"]
```

The DMZ holds public-facing services such as:

- Web servers
- Mail servers
- DNS servers
- Application gateways

Pros:

- Better isolation
- Defense in depth
- External users cannot directly reach internal systems
- More scalable than a simple bastion host

Cons:

- More cost
- More complexity
- Requires rule management on multiple firewalls

---

### 4. Multi-tier DMZ

A multi-tier DMZ splits the environment into even more zones. For example, the web tier, application tier, and database tier can each be separated by firewalls.

```mermaid
flowchart LR
  I["Internet"] --> FW1["Firewall 1"]
  FW1 --> WEB["Web Tier"]
  WEB --> FW2["Firewall 2"]
  FW2 --> APP["Application Tier"]
  APP --> FW3["Firewall 3"]
  FW3 --> DB["Database"]
```

This model provides strong control over which tier can talk to which other tier.

Pros:

- Strong defense in depth
- Fine-grained control
- Better protection for sensitive data
- If one firewall fails, others can still provide protection

Cons:

- More expensive
- More complex
- Requires more administration
- Rule changes can be slower and more error-prone

## Comparison

| Model | Firewalls | Strength | Weakness |
|---|---:|---|---|
| Bastion host | 1 | Simple and cheap | Weak isolation |
| Tri-homed firewall | 1 with multiple NICs | Low-cost separation | Single point of failure |
| Basic DMZ | 2 | Good balance of protection and cost | More complex |
| Multi-tier DMZ | 3 or more | Strong isolation and granularity | Higher cost and complexity |

## Defense in Depth

Defense in depth means you do not rely on one control.

For example, in a basic DMZ:

- The internet firewall blocks most traffic from reaching the internal network.
- The internal firewall independently restricts what the web server can reach.
- If one firewall fails or is misconfigured, the other can still help contain the damage.

## Key Takeaways

- Segmentation divides networks into zones.
- DMZs isolate public-facing services.
- More firewalls usually mean more protection but also more cost and complexity.
- Defense in depth is a key reason to segment networks.
