# Week 6 Lab 05 — Layer Detective

**Student Name:** Chelsie Gotch

**Date Completed:** 12/02/2026

**Module:** 2 — Networking & Cloud Foundations | **Week:** 6  
**Submission Path:** `week-06/labs/lab-05-layer-detective.md`

---

## Overview

**This is a SHORT lab — 20 to 30 minutes — and it needs no VM.** No Cloud Heights session, no simulator, no screenshot. This is a thinking lab: you take the evidence you have already collected in Weeks 5 and 6 and sort it into layers.

This is an **independent** lab.

---

## Lab Environment / Pre-Lab Check

| Component | Details |
|---|---|
| Environment | This worksheet only — nothing to start, nothing to connect to |
| Prerequisite | Week 5 labs and Week 6 Labs 01–04 |
| Screenshot | None required |

---

## Part A — The Seven-Row Table

Fill in every row. For the last column, name one **real thing you personally saw** in Weeks 5–6 that belongs at that layer.

| # | Layer name | One-line job | Real thing from Weeks 5–6 |
| --- | --- | --- | --- |
| 7 | Application Layer | Interacts directly with user applications and programs requesting or sending network data. | Running dig to look up foundry-archive.grid.local |
| 6 | Presentation Layer | Gets data ready for use through formatting, encryption, and compression so both sides can read it safely. | The TLS Client Hello handshake in Packet 10 |
| 5 | Session Layer | Creates, manages, and closes the active communication session between two devices. | Opening an SSH session through Azure Bastion into my Cloud Heights Ubuntu VM |
| 4 | Transport Layer | Decides how data gets transported between computers, such as using reliable TCP or fast UDP, and directs it to the right port. | The three step TCP handshake |
| 3 | Network Layer | Focuses on the source and destination IP addresses to route data packets across different networks to the right machine. | Checking my private IPv4 address with ip addr |
| 2 | Data Layer | Focuses on network cards and unique MAC addresses to move data frames directly between devices on the same local network. | Link/ether MAC address on my eth0 network interface inside the ip addr output. |
| 1 | Physical Layer | Transmits raw physical bits of data as electrical signals over ethernet cables, light pulses over fiber optic cables, or radio waves over wireless links. | Physical network interface link state on eth0 in ip addr |

---

## Part B — Case Files

For each case, name the layer where the problem lives, and name the evidence proving the layers **below** it were already working.

### Case File 1 — The Name That Went Nowhere

A hostname lookup fails, but pinging the machine's IP address directly succeeds.

Layer:

```
7
```

Evidence that the layers below were working:

```
Pinging the machine's IP address directly worked, which proves Layer 1 (Physical), Layer 2 (Data Link), and Layer 3 (Network) are all fine because packets can leave the network card, cross the local link, and reach the target IP address without any trouble. Only the DNS hostname lookup at Layer 7 failed.
```

### Case File 2 — Permission Denied

`ssh` to a host returns `Permission denied` after a password prompt.

Layer:

```
7
```

Evidence that the layers below were working:

```
Getting all the way to the SSH password prompt proves that every layer underneath is already working fine including Layer 1 (Physical), Layer 2 (Data Link), Layer 3 (Network IP routing), and Layer 4 (Transport TCP handshake on port 22). The network got the connection all the way to the SSH service, and it only stopped when the password got rejected.
```

### Case File 3 — The Cable Story

A machine reports no link on its interface and has no address at all.

Layer:

```
1
```

Evidence and reasoning:

```
Seeing "no link" on the network interface means there is no physical signal or active connection at Layer 1, like an unplugged cable or disabled adapter. Since Layer 1 is the very bottom base of the whole stack, none of the upper layers can even start working yet, which is why the machine has no IP address at Layer 3.
```

### Case File 4 — Ping Works, The Page Does Not

`ping` to a server succeeds, but `curl http://<that server>` returns nothing useful.

Layer:

```
4 or 7
```

Evidence that the layers below were working:

```
Since ping to the server worked, we know Layer 1 (Physical), Layer 2 (Data Link), and Layer 3 (Network) are all working fine and packets can reach the server's IP address and come back. The problem happens higher up at Layer 4 or Layer 7, where either port 80 is not accepting connections or the web server app itself is not sending the webpage back.
```

### Case File 5 — Wrong Neighbourhood

A machine has an address, but its default route points somewhere that cannot forward its traffic.

Layer:

```
3
```

Evidence and reasoning:

```
The machine already has a working physical link at Layer 1 and local delivery at Layer 2, which is how it has an active interface and local address. However, routing traffic to other subnets and sending packets through a default gateway are Layer 3 jobs, so having a default route pointing somewhere that cannot forward traffic stops packets right at the Network layer whenever they try to leave the local subnet.
```

---

## Part C — The Silent Gateway Case

In Lab 03 the Azure default gateway did not answer your ping. However, your VM had a valid default route configured, and your local communication with the Grid Beacon — the ping replies, the HTTP banner, and `TRACE ID: CF-NET-0604` — succeeded.

A failed gateway ping is one piece of evidence — not automatically proof of a gateway or network failure. But the evidence you weigh against it has to be the right kind of evidence.

The Grid Beacon at `10.60.6.4` sits on the same local subnet as your VM (`10.60.6.0/26`). Reaching it proves **local-subnet connectivity** — that traffic never crosses the default gateway, so beacon success alone cannot prove the gateway forwarded anything. Your `ip route` output proves a **default route is configured** — your VM knows where it intends to send non-local traffic — but it does not prove the gateway forwarded that traffic. The evidence that demonstrates the **default path is functioning** is successful communication with a destination outside `10.60.6.0/26`, such as the outbound internet access through NAT that you examined in Lab 04.

### Step 1 — Rule on the Case

Is the failed gateway ping enough evidence to declare a network-layer failure? Explain your answer using the other evidence you collected. In your response, distinguish between:

- evidence that proves **local-subnet connectivity**
- evidence that proves a **default route is configured**
- evidence that supports **successful off-subnet connectivity**

```
No, a failed gateway ping is not enough to say the whole network layer is broken since Azure gateways are usually set up to ignore pings anyway. Getting replies and the HTTP banner from the Grid Beacon at 10.60.6.4 only proves my local subnet connection works, and checking ip route just shows my VM has a default route configured rather than proving traffic actually gets forwarded. What actually proves off-subnet connectivity is working is reaching things outside 10.60.6.0/26, like getting out to the internet through NAT in Lab 04.
```

### Step 2 — Name the Correct Conclusion

For each of these four results, state what it actually proves: the Grid Beacon at `10.60.6.4` answering, the default route shown by `ip route`, a successful connection to a destination outside your local subnet, and the gateway's failed ping. Then state the rule you would give a junior colleague about the difference between an observation ("the gateway did not answer my ICMP probe") and a diagnosis ("the gateway is broken"):

```
The Grid Beacon at 10.60.6.4 answering proves that my local network interface is working and my VM can reach other devices inside my same 10.60.6.0/26 local subnet without needing a router. The default route shown by ip route proves my VM has a routing rule configured so it knows which gateway address it is supposed to send outside traffic to, even though having the rule written down does not prove packets are actually getting forwarded. A successful connection to a destination outside my local subnet proves that my default gateway is actually working and forwarding my traffic out past my local subnet to outside networks. Finally, the gateway's failed ping only proves the gateway did not answer that specific ping probe, which is normal in Azure since cloud gateways are usually set up to ignore pings for security rather than it meaning the gateway is down.

The rule I would give a junior colleague is that just because a device does not answer a ping does not automatically mean it is broken. An observation only tells you what happened on that one single test, while a diagnosis requires checking all the other evidence to see if real traffic is still getting through.
```

---

## Part D — Two Models, One Job

The OSI model has seven layers. The practical TCP/IP model most engineers speak day to day has four or five.

### Step 1 — Map Them

Briefly show how the seven OSI layers collapse into the practical model:

```
In the practical four-layer TCP/IP model, the top three layers of the OSI model (Application, Presentation, and Session) all collapse together into a single Application layer because everyday software handles formatting, encryption, and active sessions all at once. The Transport layer (Layer 4) and the Network or Internet layer (Layer 3) stay as their own separate layers because ports and IP routing still do the exact same jobs. Finally, the bottom two layers of the OSI model (Data Link and Physical) combine into one single Network Access or Link layer, or stay split into Data Link and Physical if you are using the five-layer version.
```

### Step 2 — When Each Is Useful

Explain when the seven-layer vocabulary helps and when the practical model is the better tool:

```
The seven-layer OSI vocabulary is super helpful when you are troubleshooting a broken connection step by step and need to pinpoint the exact layer where things are failing, like separating a physical cable issue from a MAC address problem or an encryption handshake failure. On the other hand, the practical four or five-layer TCP/IP model is the better tool for everyday conversations on the job because it matches how modern internet protocols actually work without getting bogged down in separate Session or Presentation layers that rarely fail on their own. Most engineers use the practical model to talk quickly about apps, ports, and IP routing day to day, while pulling out the full seven-layer OSI model when they need to dig deep into a tricky network bug.
```

---

## Analysis Questions

**Analysis Question 1.** Explain the Ladder Rule using layer language. What does "test the near thing first" mean when the rungs are layers? *(Minimum 3 sentences.)*

```
The Ladder Rule means starting at the bottom of the OSI stack on your own machine and working your way upward one layer at a time before blaming anything further away. When the rungs are layers, testing the near thing first means making sure Layer 1 physical links, Layer 2 local MAC connections, and Layer 3 local IP and gateway routing on your own computer actually work before you start checking Layer 7 apps or DNS on a remote server. Working outward from the lower local layers to the upper remote layers stops you from chasing phantom server bugs when your own network card or local router is the real problem.
```

**Analysis Question 2.** Why is "which layer is this?" a faster question than "what is broken?" when you are under pressure? *(Minimum 3 sentences.)*

```
When you are under pressure during an outage, asking "which layer is this?" is way faster than asking "what is broken?" because it immediately cuts out the parts of the network you don't need to waste time checking. Instead of randomly guessing across every cable, server, firewall, and app all at once, figuring out the layer narrows your focus right down to one specific zone, like knowing DNS at Layer 7 is broken while Layer 3 IP routing is completely fine. It gives you a clear starting point so you can hand the issue to the right team or run the exact right test right away.
```

**Analysis Question 3.** Pick one case file from Part B and describe the very next command you would run to confirm your ruling, and what result would change your mind. *(Minimum 2 sentences.)*

```
For Case File 1 (where the hostname lookup failed but pinging the IP address worked), the very next command I would run is dig on that hostname (or check /etc/resolv.conf to see which DNS server my machine is using) to confirm whether the DNS server is failing to answer or returning an NXDOMAIN error. If dig actually came back with a valid NOERROR status and the right IP address while ping by name still failed, that result would change my mind and tell me the issue is probably a local hosts file mismatch or a broken application setting rather than the DNS server itself.
```

---

## Submission Checklist

- [x] All seven rows of the OSI table completed with a real Week 5–6 anchor each (Part A)

- [x] All five case files given a layer and supporting evidence (Part B)

- [x] Silent gateway case ruled on correctly (Part C)

- [x] OSI vs. practical TCP/IP model compared (Part D)

- [x] All three Analysis Questions answered (minimum sentence counts met)

- [x] No screenshot required for this lab

- [x] This file is committed to your portfolio repo at `week-06/labs/lab-05-layer-detective.md`

---

## GitHub Commit Subsection

1. Open **Week 6 → Lab 05: Layer Detective** in the Lab Portal.
2. Fill in the worksheet fields.
3. Click **Submit to GitHub** — the Portal commits to `week-06/labs/lab-05-layer-detective.md`.

---

*CyberVisionaries Institute · Cyber Foundations · Tier I*
