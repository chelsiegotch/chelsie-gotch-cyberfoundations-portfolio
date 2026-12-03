# Week 6 Notes — Cloud Heights: Cloud VMs, SSH, VNets & Layers

**Student Name:** Chelsie Gotch

**Date Completed:** 12/02/2026

Summarize this week's key concepts in your own words — not copy-pasted definitions. This week moved from the simulated Grid into a real cloud environment, so focus on what you personally observed as well as what each term means.

> **Cloud Heights Security Rule:** Your Bastion shareable link and Cloud Heights password are private access credentials. Never paste either into this file, a screenshot, your GitHub repository, Circle, or a chat message.

## Key Concepts This Week

- **Cloud** — other people's computers, professionally operated and reached over a network
- **Datacenter** — the physical facility where cloud computing equipment lives
- **Region** — a geographic area where a cloud provider operates datacenters
- **Virtual machine (VM)** — a computer created in software; in Cloud Heights, your VM runs on hardware in a real datacenter
- **IaaS / PaaS / SaaS** — different levels of cloud service: rent the room, rent the workshop, or rent the finished service
- **Shared responsibility model** — the cloud provider secures the building and underlying platform; the customer is still responsible for what belongs to them
- **Provisioning** — creating and preparing a resource so it is ready to use
- **Golden image / snapshot** — a known starting point that can be used to create consistent machines
- **Snapshot vs backup** — a snapshot is a point-in-time copy used for recovery or cloning; a backup is a separate recovery copy with a different purpose
- **Azure Bastion** — the guarded front desk that gives you browser-based SSH access without giving your VM a public IP
- **Bastion shareable link** — sensitive access information that must never be committed to GitHub or exposed in screenshots
- **SSH (Secure Shell)** — remote command-line access to another machine
- **SSH client and server** — the client starts the connection; the server listens and answers
- **Port 22** — the standard numbered door used by SSH
- **Host / fingerprint verification** — the verify-before-approve habit when connecting to a host for the first time
- **Authentication** — proving that you are the account you claim to be
- **Remote session / remote shell** — the live command-line session running on another machine
- **Getting TO vs getting INTO a machine** — network reachability and authentication are different problems
- **`hostname`** — asks which machine you are on
- **`whoami`** — asks which account you are using
- **`pwd`** — asks where you are in the filesystem
- **Private IP address** — an address used inside a private network rather than directly on the public internet
- **Virtual network (VNet)** — the private cloud neighborhood where resources communicate
- **Subnet** — a smaller address range inside a VNet; a floor inside the larger building
- **NAT / outbound translation** — lets a privately addressed machine communicate outward without giving the machine its own public IP
- **Network Security Group (NSG)** — the network guard post that controls what traffic is allowed; you take control of these rules in Week 7
- **Known-good reference point** — a target whose expected behavior gives you something reliable to compare against
- **Grid Beacon** — the known-good Cloud Heights host at `10.60.6.4`
- **The silent Azure gateway** — Azure's default gateway may not answer ICMP ping even when the network is healthy
- **OSI model** — the seven-layer vocabulary used to organize network and application behavior
- **TCP/IP model** — the more compact layer model commonly used by practitioners
- **Layers** — a way to separate different jobs in a communication path so troubleshooting can be systematic
- **Encapsulation** — information travelling inside other information, like a letter inside an envelope inside a mailbag
- **The Ladder Rule in the real cloud** — work outward, prove what works, use the route and a known-good target, and never let one silent tool response choose the culprit by itself

## My Cloud Heights Command Table

You used these commands on a real Ubuntu machine this week. Instead of memorizing syntax, write down the **question each command answers** or the job it performs.

| Command | What question does it answer / what does it do? |
| --- | --- |
| `hostname` | Gives you the name of the computer you’re currently working on. |
| `whoami` | Lets you know which user you currently are in the system. |
| `pwd` | Lets you know exactly which directory you’re in currently. |
| `ip addr` | Gives you your IPv4 and IPv6 addresses along with your local loopback info. |
| `ip route` | Gives you your default gateway info so you know where outside traffic exits. |
| `ping` | Sends a quick knock to another machine to see if it is alive and will answer back. |
| `traceroute` | Shows you every router hop data takes across the network to reach a destination. |
| `dig` | Looks up a domain name in DNS to find the actual IP address behind it. |
| `curl` | Fetches data or a webpage from a URL right inside your terminal to test if a web service is working. |
| `ssh` | Helps you sign into another computer remotely over an encrypted connection. |
| `exit` | Closes your current session and helps you exit the terminal. |

## In My Own Words

### 1. Getting TO vs Getting INTO

Explain the difference between getting **TO** a machine and getting **INTO** a machine. Use something you personally observed in Cloud Heights as evidence.

```
The difference between getting to a machine and getting into a machine is that getting to it just means network traffic can reach the device and get a reply back, while getting into it means you actually authenticate and open a live terminal session inside the system. In Cloud Heights, getting to a machine was like reaching the Grid Beacon at 10.60.6.4 and seeing it answer my ping and HTTP check, whereas getting into a machine was using Azure Bastion and SSH to actually log into my student Ubuntu VM and run commands inside it.
```

### 2. The Silent Gateway

Your Azure gateway did not answer `ping`, but your VM was still healthy. Explain how you proved the network was working and what this taught you about interpreting tool output.

```
I proved the network was working by checking other traffic instead of relying on the gateway ping, like getting a response from the local Grid Beacon at 10.60.6.4 and reaching the outside internet through NAT. Even though the Azure gateway ignored my ping, those other checks proved that my VM was healthy and my traffic was still getting routed properly. This taught me that a failed ping does not automatically mean something is broken, because cloud gateways often block pings for security while still forwarding real traffic normally.
```

### 3. Private on the Inside, Connected to the Outside

Explain how your Cloud Heights VM can reach the internet even though it has only a private IP address. Then explain how **you** reach the VM from outside its VNet.

```
My Cloud Heights VM can reach the internet even with only a private IP address because Azure uses Network Address Translation (NAT) to route outbound traffic. When my VM sends a request out, the NAT gateway swaps my private IP for a temporary public IP address so the request can travel across the internet and bring the response back. To reach my VM from outside its VNet without giving it a public IP, I connect through Azure Bastion, which sits inside the virtual network and acts as a secure middleman that bridges my browser login directly to the VM's private IP over SSH.
```

### 4. VNet vs Subnet

Explain the difference between a VNet and a subnet using the Cloud Heights building/floor analogy. Then explain why separating systems into smaller network ranges can help security.

```
A VNet is an entire private virtual network in the cloud, which acts like the whole Cloud Heights building. A subnet is a smaller, separate section carved out inside that VNet, which acts like an individual floor inside that building. Separating systems into smaller network ranges helps security by containing threats and blocking lateral movement, meaning if an attacker compromises one server on a single floor, they cannot easily jump across an open network to reach everything else in the building.
```

### 5. The Ladder Rule Has a Map Now

The Ladder Rule never used the words OSI or TCP/IP. Explain how the layer models give you a map for the same troubleshooting process you have already been using.

```
Starting on my own computer with ip addr and ip route checks the bottom foundation layers like Physical, Data Link, and Network first before blaming anything further out. Moving outward to ping the gateway, ping an outside IP, and test DNS names with dig or ping steps right up through the Network, Transport, and Application layers. Having those layer models gives me a clear map so I know which exact layer each rung is testing and can quickly narrow down where a connection is breaking instead of guessing.
```

---

## Submission Checklist

- [x] I summarized the Week 6 concepts in my own words, not copied definitions

- [x] I completed my Cloud Heights command table

- [x] I explained getting TO vs getting INTO a machine

- [x] I documented what the silent Azure gateway taught me

- [x] I explained the Cloud Heights private-network design

- [x] I connected the Ladder Rule to network layers

- [x] I checked that my Bastion shareable URL does not appear anywhere in this file

- [x] I checked that my Cloud Heights password does not appear anywhere in this file

- [x] This file is committed to my portfolio repo at `week-06/notes.md`

---

*CyberVisionaries Institute — Cyber Foundations, Tier I*
