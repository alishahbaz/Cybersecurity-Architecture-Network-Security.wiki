# Virtual Private Networks, VPNs

[Home](README) | [Firewalls](Firewalls) | [Segmentation](Segmentation) | [SASE](SASE)

## What a VPN is

A VPN provides a secure channel over an untrusted network.

The Internet is generally treated as untrusted because you do not control every router, cable, switch, or packet inspection point along the path. A VPN encrypts traffic so that intermediate parties cannot easily read it.

```mermaid
flowchart LR
  U["User"] -->|encrypted| T["VPN Tunnel"]
  T -->|encrypted| S["Server"]
  E["Untrusted network"] -. sees only ciphertext .-> T
```

This is often described as a “secure pipe” or “tunnel.”

## What VPNs provide

VPNs provide:

- **Confidentiality** — traffic is encrypted
- **Integrity** — many VPN technologies can detect tampering
- **Authentication** — endpoints or users can be verified
- **Remote access** — users can securely connect to private networks

## The tradeoff

Encryption is good for privacy and security, but it also limits visibility.

If traffic is encrypted, some network security tools cannot inspect the contents without the proper keys or decryption capability.

So VPNs can:

- Protect legitimate users
- Also hide malicious traffic from some network inspection systems

This is why modern security often combines encryption with application-layer inspection, identity-based access, and cloud security controls.

## VPNs and the OSI Model

VPN technologies can operate at different layers of the network stack.

```mermaid
flowchart TB
  L7["7 Application"] --> L6["6 Presentation"]
  L6 --> L5["5 Session"]
  L5 --> L4["4 Transport"]
  L4 --> L3["3 Network"]
  L3 --> L2["2 Data Link"]
  L2 --> L1["1 Physical"]
```

| Layer Area | Example Technology | What it Protects |
|---|---|---|
| Application layer | SSH, SFTP | Specific application session |
| Transport / application boundary | TLS / SSL | Encrypted application traffic, such as HTTPS |
| Network layer | IPsec | Traffic between network endpoints |
| Data link / lower layers | PPTP, L2TP | Lower-layer tunneling |

Note: Layer names are simplified here. In practice, security protocols do not always fit perfectly into one OSI layer.

## Network-based VPNs vs Application-specific VPNs

### Network-based VPNs

Examples:

- IPsec site-to-site
- Remote access VPN to an entire network
- PPTP
- L2TP

Advantages:

- Simple to reason about
- One tunnel can protect many applications
- Good for connecting whole networks or remote sites

Disadvantages:

- Less granular control
- Harder to isolate one application or user from another
- May create large encrypted environments that are harder to inspect

### Application-specific VPNs

Examples:

- SSH
- SFTP
- TLS/HTTPS
- Encrypted database traffic
- Encrypted messaging

Advantages:

- Fine-grained control
- Can secure only specific services
- Easier to shut down or audit one application at a time
- Fits well with modern zero-trust and application-centric security

Disadvantages:

- More configuration per application
- May require more management
- Security depends on each application implementing encryption properly

## Choosing the Right Approach

Use network-based VPNs when you need:

- A quick secure path between sites
- Broad remote access
- Encrypted traffic across an entire network segment

Use application-specific VPNs when you need:

- Better isolation
- Service-specific policy
- Stronger alignment with identity and application controls

## Key Takeaways

- A VPN creates a secure channel over an untrusted network.
- VPNs encrypt traffic, but encryption can limit network visibility.
- VPNs can operate at different OSI layers.
- Network-based VPNs are broad and simple.
- Application-specific VPNs are more granular and modern.
