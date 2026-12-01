# Week 6 Lab 03 — The Grid, For Real

**Student Name:** Chelsie Gotch

**Date Completed:** 11/30/2026

**Module:** 2 — Networking & Cloud Foundations | **Week:** 6  
**Submission Path:** `week-06/labs/lab-03-the-grid-for-real.md`

---

> ### 🔒 Cloud Heights Security Rule
> Your Bastion link and Cloud Heights password are **private access credentials**. Never paste either into a worksheet, screenshot, GitHub repository, Circle post, or chat message. When taking screenshots, crop out the browser address bar and all login information.

---

## Overview

In Week 5 you ran `ip addr`, `ip route`, `ping`, and `traceroute` in a simulator that always behaved. Today you run the same toolkit against real cloud infrastructure that does **not** always behave the way the textbook implies — and you learn to tell "broken" apart from "normal."

This is an **independent** lab. It tells you what to accomplish; you choose the commands. Expect about 40 minutes.

---

## Lab Environment / Pre-Lab Check

| Component | Details |
|---|---|
| Environment | Cloud Heights — live Ubuntu 22.04 VM, reached through Azure Bastion |
| Commands used | `ip addr`, `ip route`, `ping`, `traceroute`, `curl` |
| Known-good target | **Grid Beacon — `10.60.6.4`** |
| Prerequisite | Week 6 Labs 01–02 |

---

## Part A — Where You Actually Are

### Step 1 — Read Your Own Address

Run the command that lists your interfaces and addresses.

Command and output:

```
ip addr

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 70:a8:a5:9e:67:cc brd ff:ff:ff:ff:ff:ff
    inet 10.60.6.40/26 metric 100 brd 10.60.6.63 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::72a8:a5ff:fe9e:67cc/64 scope link 
       valid_lft forever preferred_lft forever
3: enP38129s1: <BROADCAST,MULTICAST,SLAVE,UP,LOWER_UP> mtu 1500 qdisc mq master eth0 state UP group default qlen 1000
    link/ether 70:a8:a5:9e:67:cc brd ff:ff:ff:ff:ff:ff
    altname enP38129p0s2

```

Your private IPv4 address and prefix length:

```
10.60.6.40/26
```

### Step 2 — Read Your Route

Run the command that shows the routing table.

Command and output:

```
ip route 
default via 10.60.6.1 dev eth0 proto dhcp src 10.60.6.40 metric 100 
10.60.6.0/26 dev eth0 proto kernel scope link src 10.60.6.40 metric 100 
10.60.6.1 dev eth0 proto dhcp scope link src 10.60.6.40 metric 100 
168.63.129.16 via 10.60.6.1 dev eth0 proto dhcp src 10.60.6.40 metric 100 
169.254.169.254 via 10.60.6.1 dev eth0 proto dhcp src 10.60.6.40 metric 100 

```

Your default gateway:

```
10.60.6.1 
```

### Step 3 — Compare to Week 5

Compare this live Ubuntu output to what the CLI Simulator produced in Week 5. What looks the same, what looks different, and what surprised you:

```
The terminal commands and layout looked the exact same as the Week 5 simulator, since ip addr and ip route still organize the interface lines and gateway routes the exact same way. The big difference is that I'm seeing actual live network info and real IP addresses on a real Ubuntu server.
```

---

## Part B — The Gateway That Does Not Answer

### Step 1 — Ping the Gateway

Ping the default gateway address you recorded. Let it run a few seconds, then stop it.

Command and output:

```
ping 10.60.6.1
```

### Step 2 — Interpret It Correctly

You almost certainly got **no replies**. In Azure, the platform gateway commonly does not answer ICMP. This is **expected platform behaviour** and by itself proves nothing about whether your machine or network is broken.

Explain why "the gateway did not answer ping" is weak evidence:

```
Saying "the gateway did not answer ping" is weak evidence because the router not replying to ping packets doesn't really mean the gateway or the network is broken. In cloud environments like Cloud Heights, virtual routers are often set to ignore or block ICMP ping requests for security reasons even though they are still forwarding normal traffic with no issues. Just because a device stays quiet during a ping test does not prove it is offline, so you have to test further down the line before assuming your local connection is down.
```

---

## Part C — The Known-Good Target

The **Grid Beacon** at `10.60.6.4` is a machine that is known to be up and known to answer. When your first probe fails, you test against something known-good before you conclude anything.

### Step 1 — Ping the Beacon

```
ping 10.60.6.4
```
Output:

```
PING 10.60.6.4 (10.60.6.4) 56(84) bytes of data.
64 bytes from 10.60.6.4: icmp_seq=1 ttl=64 time=1.53 ms
64 bytes from 10.60.6.4: icmp_seq=2 ttl=64 time=1.12 ms
64 bytes from 10.60.6.4: icmp_seq=3 ttl=64 time=1.10 ms
64 bytes from 10.60.6.4: icmp_seq=4 ttl=64 time=1.15 ms
64 bytes from 10.60.6.4: icmp_seq=5 ttl=64 time=1.13 ms
64 bytes from 10.60.6.4: icmp_seq=6 ttl=64 time=1.05 ms
64 bytes from 10.60.6.4: icmp_seq=7 ttl=64 time=1.19 ms
64 bytes from 10.60.6.4: icmp_seq=8 ttl=64 time=1.20 ms
64 bytes from 10.60.6.4: icmp_seq=9 ttl=64 time=1.08 ms
64 bytes from 10.60.6.4: icmp_seq=10 ttl=64 time=1.18 ms
64 bytes from 10.60.6.4: icmp_seq=11 ttl=64 time=1.09 ms
64 bytes from 10.60.6.4: icmp_seq=12 ttl=64 time=1.17 ms
64 bytes from 10.60.6.4: icmp_seq=13 ttl=64 time=1.20 ms
^C
--- 10.60.6.4 ping statistics ---
13 packets transmitted, 13 received, 0% packet loss, time 12015ms
rtt min/avg/max/mdev = 1.053/1.166/1.525/0.113 ms

```

### Step 2 — Trace the Path

```
traceroute 10.60.6.4
```
Output:

```
traceroute to 10.60.6.4 (10.60.6.4), 30 hops max, 60 byte packets
 1  grid-beacon.internal.cloudapp.net (10.60.6.4)  1.691 ms  1.654 ms  1.636 ms
```

### Step 3 — Ask the Application

```
curl http://10.60.6.4
```
Output:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GRID BEACON | CVI CyberFoundations</title>
    <style>
        body {
            background: #071426;
            color: #d9f7ef;
            font-family: monospace;
            max-width: 850px;
            margin: 80px auto;
            padding: 30px;
        }
        .beacon {
            border: 1px solid #31d6a6;
            padding: 35px;
        }
        h1 { color: #31d6a6; }
        .label { color: #8ca8ff; }
        .status { color: #31d6a6; }
        .classified {
            margin-top: 30px;
            border-top: 1px solid #31445e;
            padding-top: 20px;
        }
    </style>
</head>
<body>
<div class="beacon">

    <h1>GRID BEACON</h1>

    <p><span class="label">NODE:</span> grid-beacon</p>
    <p><span class="label">NETWORK:</span> CVI Training Grid</p>
    <p><span class="label">STATUS:</span>
       <span class="status">ONLINE</span></p>

    <p>
        Network beacon established.<br>
        If you reached this node, your route is operational.
    </p>

    <div class="classified">
        <p>INVESTIGATION CHECKPOINT</p>

        <p>
            Observe the path that brought you here.
            The destination is only part of the story.
        </p>

        <p>TRACE ID: CF-NET-0604</p>
    </div>

</div>
</body>
</html>
```

> ### ⚠️ Grid Beacon not responding?
> The Grid Beacon is shared course infrastructure and should normally be available. First, confirm your Cloud Heights VM shows **Running** and that you completed the preceding network checks. Then retry the command once after a minute or two.
>
> If the Grid Beacon still does not respond, **stop this part of the lab and contact your instructor.** Record that the shared service was unavailable; do not treat the result as evidence that your VM or your work is incorrect.
>
> Do not change networking, NSGs, firewall rules, routes, DNS, or any Azure settings to try to reach the beacon.
>
> *Instructor note: a confirmed Grid Beacon outage is an environment issue, not a student error. Affected students may complete this portion of Lab 03 after the service is restored, with no penalty.*

### Step 4 — Record the Application Evidence

The beacon returns a banner and a trace ID. Record exactly what you received:

```
TRACE ID: CF-NET-0604

Network beacon established.
If you reached this node, your route is operational. 

```

Explain the difference between what the `ping` proved and what the `curl` proved:

```
The ping test only proved if the local router would actually answer ICMP echo requests, which isn't good enough evidence due to cloud gateways usually blocking pings even when they are working correctly. The curl command proved full end to end connectivity all the way to a real web server, confirming that the gateway was actually routing outbound traffic, DNS was resolving names properly, and HTTP/HTTPS web requests could leave the VM and get a real response back.
```

### Step 5 — Capture Your Evidence

Two screenshots, both cropped to the terminal only:

**Required filename:** `vm-toolkit-live.png` — your `ip addr` and `ip route` output

![Live VM toolkit — ip addr and ip route](https://raw.githubusercontent.com/chelsiegotch/chelsie-gotch-cyberfoundations-portfolio/refs/heads/main/assets/screenshots/week-06/vm-toolkit-live.png)

**Required filename:** `beacon-reply.png` — your beacon ping/traceroute/curl evidence

![Grid Beacon reply](https://raw.githubusercontent.com/chelsiegotch/chelsie-gotch-cyberfoundations-portfolio/refs/heads/main/assets/screenshots/week-06/beacon-reply.png)

---

## Part D — Rewrite the Ladder Rule

Week 5 taught the Ladder Rule: test the near thing before the far thing. Real infrastructure adds a wrinkle — a silent rung is not automatically a broken rung.

Rewrite the Ladder Rule in your own words so that it survives real cloud infrastructure. Your version must include both **route/path evidence** and **a known-good target**:

```
The updated Ladder Rule still starts by checking your own IP address with ip addr and your default gateway with ip route first, so you know your local settings are right before looking elsewhere. In real cloud networks a silent ping doesn't automatically mean your local connection is broken. Instead of stopping at a silent router, you should do more and check your path with traceroute to see if packets are moving past the first hop, and then test against a known-good external target using a full service check like curl or an outside beacon. If that known-good target answers back, it proves the route through your gateway is working fine even if the router itself blocks pings.
```

---

## Analysis Questions

**Analysis Question 1.** Your ping to the gateway failed and your ping to the beacon succeeded. What does that pair of results, taken together, prove about your machine's networking? *(Minimum 3 sentences.)*

```
Taken together, those two results prove that my network adapter, IP settings, and outbound routing through the gateway are all working correctly. Even though the gateway itself did not answer my ping, the fact that my ping to the outside beacon worked proves the gateway is still passing traffic out to the wider network just fine. This confirms that my local connection is healthy and that the gateway is simply set up to ignore ICMP ping requests rather than being offline or broken.
```

**Analysis Question 2.** Why is `traceroute` useful even when `ping` already answered? What extra thing does it show you? *(Minimum 2 sentences.)*

```
Traceroute is useful even when ping already answered because ping only tells you if the final destination is alive, while traceroute maps out every single router hop your traffic takes along the way. It shows you the exact path your packets travel and how long each hop takes, which helps you spot slow links or weird routing detours even when a connection works.
```

**Analysis Question 3.** A service is unreachable and ping to it succeeds. Where would you look next, and why is "the network is fine" an incomplete answer? *(Minimum 3 sentences.)*

```
If ping works to a service that is unreachable, I would look next at the application or service layer on that machine, specifically checking if the service is actually running, listening on the right port, or being blocked by a local firewall. Saying "the network is fine" is an incomplete answer because ping only tests basic IP reachability, not if the specific program or port you need is open and taking connections. Even if packets can reach the server's front door, the user still cannot use the service if that specific port is closed or the program crashed.
```

**Analysis Question 4.** Something already controls what is allowed to reach your machine in Cloud Heights. If you could decide those rules, what would you want to allow, what would you want to block, and who in an organization should get to make that decision? *(Minimum 3 sentences.)*

```
If I could decide the firewall rules for my Cloud Heights machine, I would only allow inbound traffic on the specific ports I actually need to use, like port 22 for SSH from trusted IP addresses, while blocking all other random inbound connections by default. Locking down unused ports shrinks the machine's attack surface so outside scanners cannot poke around or take advantage of background services. In a real company, this decision should be made by the security team or network admins following company security policies rather than leaving individual users to open ports on their own.
```

---

## Submission Checklist

- [x] `ip addr` output recorded and own private IP/prefix identified (Part A)

- [x] `ip route` output recorded and default gateway identified (Part A)

- [x] Live output compared to the Week 5 simulator (Part A, Step 3)

- [x] Gateway pinged and the silent result interpreted correctly (Part B)

- [x] Beacon `ping`, `traceroute`, and `curl` all run and recorded (Part C)

- [x] Beacon banner and TRACE ID recorded (Part C, Step 4)

- [x] `vm-toolkit-live.png` and `beacon-reply.png` captured, cropped, uploaded to `assets/screenshots/week-06/` (Part C, Step 5)

- [x] Ladder Rule rewritten with route evidence + known-good target (Part D)

- [x] All four Analysis Questions answered (minimum sentence counts met)

- [x] This file is committed to your portfolio repo at `week-06/labs/lab-03-the-grid-for-real.md`

---

## GitHub Commit Subsection

1. Open **Week 6 → Lab 03: The Grid, For Real** in the Lab Portal.
2. Fill in the worksheet fields and upload both screenshots to `assets/screenshots/week-06/`.
3. Click **Submit to GitHub** — the Portal commits to `week-06/labs/lab-03-the-grid-for-real.md`.

---

*CyberVisionaries Institute · Cyber Foundations · Tier I*
