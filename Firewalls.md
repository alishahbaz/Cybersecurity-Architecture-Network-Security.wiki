# Firewalls

[Home](README) | [Segmentation](Segmentation) | [VPNs](VPNs) | [SASE](SASE)

## What a firewall is

A firewall is a controlled boundary between networks. Its purpose is to allow needed traffic and block unnecessary or dangerous traffic.

The idea comes from a physical firewall: it does not always stop a fire completely, but it slows the spread and gives responders time to act. In networks, firewalls create isolation and reduce the chance that one compromised system can quickly affect everything else.

## Basic Network Example

```mermaid
flowchart LR
  U["External User"] --> FW1["Internet Firewall"]
  FW1 --> WEB["Web Server"]
  WEB --> FW2["Internal Firewall"]
  FW2 --> DB["Database"]
```

In this example:

- The external user reaches the web server through an internet-facing firewall.
- The web server reaches the database through an internal firewall.
- External traffic is not allowed to bypass the web server and go directly to the database.

## Packet Filtering

Packet filtering is the basic firewall capability.

The firewall looks at packet header information, such as:

| Field | Meaning |
|---|---|
| Source IP address | Where the packet started |
| Destination IP address | Where the packet is going |
| Port number | What kind of service or application traffic is being used |
| Protocol | For example, TCP or UDP |

Think of a packet like an envelope:

| Envelope Part | Network Equivalent |
|---|---|
| Return address | Source IP address |
| Delivery address | Destination IP address |
| Maybe some routing info | Port and protocol |

A simple packet-filtering firewall checks the outside of the envelope. It does not open the envelope to inspect the message inside.

## Example Firewall Rules

A common rule set might look like this:

| Firewall | Source | Destination | Port / Service | Action | Reason |
|---|---|---|---|---|---|
| Internet firewall | Public Internet address range | Web server IP only | TCP 80 / 443 | Allow | Normal web traffic |
| Internet firewall | Source appears to be internal IP | Web server IP | TCP 80 / 443 | Block | Possible spoofing from outside |
| Internet firewall | Any source | Database IP | Any | Block | Internet should not reach database directly |
| Internal firewall | Web server IP only | Database IP | Database port | Allow | Only web tier should query database |
| Internal firewall | Other internal sources | Database IP | Database port | Block unless required | Reduce lateral movement |

## Stateful Packet Inspection

Stateful packet inspection is more advanced than simple packet filtering.

Instead of judging each packet in isolation, the firewall tracks the state of connections. It can understand that packets belong to an active connection.

For example, in a normal TCP connection:

1. Client sends SYN.
2. Server responds with SYN/ACK.
3. Client sends ACK.
4. Data flows.
5. Connection closes.

If the firewall sees an unexpected packet that does not belong to a known valid connection, it can block it.

```mermaid
flowchart LR
  P1["Valid Packet"] --> S["Connection State Table"]
  P2["Valid Packet"] --> S
  P3["Unexpected Packet"] --> S
  S --> A1["Allow"]
  S --> A2["Allow"]
  S --> A3["Block"]
```

Advanced firewalls, application firewalls, and proxies can also inspect payload content more deeply.

## Proxies

A proxy acts on behalf of another system.

In a direct connection, the client and server communicate directly. When a proxy is inserted, the connection is split into two separate sessions.

```mermaid
flowchart LR
  C["Client"] -->|Session 1| P["Proxy Firewall"]
  P -->|Session 2| S["Web Server"]
  P -. policy / inspection .-> C
  P -. policy / inspection .-> S
```

A proxy is sometimes described as a “good man-in-the-middle.”

Benefits:

- The proxy can inspect traffic.
- It can enforce security policy.
- It can scan for malware.
- It can provide privacy by hiding the true client address from the server.

## Network Address Translation, NAT

NAT, or Network Address Translation, translates private internal IP addresses into public routable IP addresses.

Many home and office networks use private IP addresses such as:

- `10.x.x.x`
- `172.16.x.x` through `172.31.x.x`
- `192.168.x.x`

These addresses are not routable across the public Internet by default. A NAT device, such as a home router or firewall, maintains a translation table.

```mermaid
flowchart LR
  subgraph LAN["Internal Network"]
    PC["Workstation 192.168.1.10"]
  end
  subgraph NAT["NAT Router / Firewall"]
    T["Translation Table"]
  end
  I["Internet"]
  PC -->|private address| T
  T -->|public address| I
  I -->|reply to public address| T
  T -->|private address| PC
```

### Why NAT helps security

If a workstation has the private address `192.168.1.10`, an external attacker cannot directly send traffic to that address across the Internet. The address is not publicly routable.

NAT also conserves public IP addresses. Many internal devices can appear to the outside world as one public address.

Important note:

- NAT provides some protection, but it is not a complete firewall.
- NAT is usually combined with firewall rules, stateful inspection, and other controls.

## Key Takeaways

- Firewalls create controlled network boundaries.
- Packet filtering inspects packet headers.
- Stateful inspection tracks connection context.
- Proxies break sessions and can deeply inspect traffic.
- NAT hides private internal addresses and helps with IP conservation.
