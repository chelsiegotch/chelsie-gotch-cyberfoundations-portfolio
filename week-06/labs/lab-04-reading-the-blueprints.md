# Week 6 Lab 04 — Reading the Blueprints

**Student Name:** Chelsie Gotch

**Date Completed:** 11/30/2026

**Module:** 2 — Networking & Cloud Foundations | **Week:** 6  
**Submission Path:** `week-06/labs/lab-04-reading-the-blueprints.md`

---

> ### 🔒 Cloud Heights Security Rule
> Your Bastion link and Cloud Heights password are **private access credentials**. Never paste either into a worksheet, screenshot, GitHub repository, Circle post, or chat message. When taking screenshots, crop out the browser address bar and all login information.

---

## Overview

**This is a SHORT lab — 15 to 20 minutes.** It is deliberately small. You already have the commands; this lab is about matching a drawing to reality.

The **Cloud Heights Network Blueprint** is displayed at the top of this lab page in the portal. Everything you write about the network's architecture comes from that blueprint or from your own machine — never from a guess.

---

## Lab Environment / Pre-Lab Check

| Component | Details |
|---|---|
| Environment | Cloud Heights — live Ubuntu 22.04 VM, reached through Azure Bastion |
| Source of truth | The Cloud Heights Network Blueprint shown at the top of this lab page |
| Commands used | `ip addr`, `ip route` |
| Known value | Student subnet: **`10.60.6.0/26`** |

---

## Part A — Read the Drawing

### Step 1 — Record the Architecture Values

From the blueprint at the top of this page, record each value **exactly as drawn**. If a value is not shown on the blueprint, write "not shown on blueprint" — do not guess.

| Item | Value from the blueprint |
| --- | --- |
| VNet name |  vnet-cf-labs |
| VNet address space | 10.60.6.0/24 |
| Student subnet range | 10.60.6.0/26 |

---

## Part B — Verify Against Your Own Machine

### Step 1 — Confirm Your Address Lives in the Subnet

Run `ip addr` and find your private IPv4 address.

Command and output:

```
ip addr
```

Your private IP:

```
10.60.6.0/26
```

Explain how you know your address falls inside `10.60.6.0/26` — what range does that prefix actually cover:

```
I know my address falls inside the 10.60.6.0/26 network because it starts with 10.60.6, shares the exact same /26 prefix, and its last number falls between 0 and 63. Unlike a /24 subnet that uses all 256 numbers in the last octet, a /26 prefix locks 26 bits and splits that last octet into smaller blocks of 64 addresses.
```

### Step 2 — Confirm Route Behaviour

Run `ip route`.

Command and output:

```
ip route 
```

What the default route tells you about traffic that is not destined for your own subnet:

```
The default route tells my computer where to send any traffic that is not headed to a neighbor on my own local subnet. Whenever traffic is destined for an outside network, the default route directs it to exit through my default gateway so the router can forward it out toward its destination.
```

### Step 3 — Capture Your Evidence

**Required filename:** `blueprint-verified.png`

This must be **your own `ip addr` and `ip route` output** — not a re-screenshot of the blueprint. Crop out the address bar and any login information.

![Blueprint verified — my address inside the student subnet](https://raw.githubusercontent.com/chelsiegotch/chelsie-gotch-cyberfoundations-portfolio/refs/heads/main/assets/screenshots/week-06/blueprint-verified.png)

---

## Part C — How Traffic Actually Moves

### Step 1 — No Public IP

Your VM has a private address and **no public IP**. Explain what that means for who can reach it directly from the internet:

```
Because my VM only has a private IP address and no public IP, it cannot be seen or routed to from the public internet, meaning no one from the outside can reach it directly. Instead, when I connect through my browser, I am actually connecting to the Bastion jump host, which sits inside the same private cloud network and forwards my session over to the VM so the VM never has to expose itself to the open internet.
```

### Step 2 — Outbound vs. Inbound

Outbound internet traffic from your VM leaves through address **translation (NAT)**. Inbound access for you arrives through **Azure Bastion**, not through a public address on the VM.

Explain both directions in your own words:

```
Outbound traffic leaves our VM through NAT, which takes our private IP address and translates it into a public one so our requests can go out to the internet and bring responses back. Inbound access for me arrives through Azure Bastion instead of a direct public IP, which means anyone on the open internet who would normally try to reach my VM directly cannot get in because there is no public doorway exposed to them.
```

### Step 3 — The Guard Post You Do Not Touch Yet

Each student machine sits behind its own **network security group** — a per-student guard post that decides what traffic is allowed in.

**In Week 6 you do not configure it.** Week 7 is when you take control of those rules.

Write one sentence naming what the guard post does and one sentence stating what you are *not* doing with it this week:

```
The guard post acts like a virtual firewall that decides which inbound traffic is allowed to make it through to reach my VM. I will not be configuring or changing the rules for it this week since we wait until Week 7 to take control of those settings.
```

---

## Analysis Questions

**Analysis Question 1.** Why would an organization put every student machine in one small subnet instead of giving each machine a public address? *(Minimum 3 sentences.)*

```
Putting every student machine in one small private subnet instead of giving each one a public address keeps all our VMs hidden from the open internet so random people cant just reach them directly. It also saves money and stops them from wasting public IP addresses since all of us can just share one gateway or Bastion host to connect. Plus grouping everyone into one small subnet makes it way easier for the admins to manage the network and set up the same rules for everyone at once.
```

**Analysis Question 2.** Segmentation means separating a network into parts that cannot freely reach each other. Give one concrete benefit of segmentation during a security incident. *(Minimum 3 sentences.)*

```
During a security incident network segmentation stops an attacker who gets into one computer from easily jumping over to infect the rest of the company's machines. Since the network is split up into separate parts that can't freely talk to each other, the problem stays trapped inside that one small section instead of spreading to important servers. This gives the security team extra time to lock down the broken machine and fix the issue before it takes down the whole network.
```

**Analysis Question 3.** A diagram and a live machine disagree about an address range. Which do you trust, what do you do next, and why? *(Minimum 2 sentences.)*

```
I would definitely trust the live machine over the diagram because a diagram is just a picture that can easily get outdated while the live machine shows what is actually happening right now. Next I would check the machine's real settings using ip addr and ip route to see its actual address range and then go back and update the diagram so the notes match reality.
```

---

## Submission Checklist

- [x] VNet name, address space, and subnet range recorded from the blueprint (Part A)

- [x] `ip addr` run and own private IP confirmed inside `10.60.6.0/26` (Part B, Step 1)

- [x] `ip route` run and default route behaviour explained (Part B, Step 2)

- [x] `blueprint-verified.png` captured from your own terminal, cropped, uploaded to `assets/screenshots/week-06/` (Part B, Step 3)

- [x] Private address / NAT / Bastion explained (Part C, Steps 1–2)

- [x] Per-student guard post identified — and explicitly not configured this week (Part C, Step 3)

- [x] All three Analysis Questions answered (minimum sentence counts met)

- [x] This file is committed to your portfolio repo at `week-06/labs/lab-04-reading-the-blueprints.md`

---

## GitHub Commit Subsection

1. Open **Week 6 → Lab 04: Reading the Blueprints** in the Lab Portal.
2. Fill in the worksheet fields and upload `blueprint-verified.png` to `assets/screenshots/week-06/`.
3. Click **Submit to GitHub** — the Portal commits to `week-06/labs/lab-04-reading-the-blueprints.md`.

---

*CyberVisionaries Institute · Cyber Foundations · Tier I*
