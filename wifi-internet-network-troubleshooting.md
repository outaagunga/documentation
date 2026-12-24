
# **1. How each tool fits into the troubleshooting process**

Think of the four tools as answering four different questions.

| Tool       | Main question it answers                              | What it checks                                            |
| ---------- | ----------------------------------------------------- | --------------------------------------------------------- |
| `ipconfig` | How is my computer configured?                        | IP address, subnet mask, default gateway and DNS servers. |
| `ping`     | Can I reach the destination?                          | Network reachability and response time (latency).         |
| `nslookup` | Can the domain name be translated into an IP address? | DNS resolution.                                           |
| `tracert`  | What path does my traffic take?                       | Routers (hops) between your computer and destination.     |

**Remember the difference:**

- `ipconfig` examines your computer's network configuration.
- `ping` tests connectivity.
- `nslookup` tests name resolution.
- `tracert` investigates the network path.

# **2. Step-by-step network troubleshooting workflow**

When you experience a network connectivity problem, follow these steps in order.

## **Step 1: Check your local network configuration (**`ipconfig`**)**

**Objective:** Establish whether your computer has been properly configured to communicate with the network.

Command:

```cmd
ipconfig /all
```

What to examine:

| Item            | What it tells you                                                   |
| --------------- | ------------------------------------------------------------------- |
| IPv4 Address    | Your computer's network address.                                    |
| Subnet Mask     | Identifies the network and host portions of your IP address.        |
| Default Gateway | The router your computer uses to reach other networks.              |
| DNS Servers     | Servers responsible for translating domain names into IP addresses. |
| DHCP Enabled    | Whether your computer obtains its IP configuration automatically.   |

**Important things to look for:**

- A valid IPv4 address, e.g '192.168.1.20'. If your IP starts with '169.254.x.x' *(an APIPA address)*  or your Default Gateway *is blank*, your computer is NOT getting IP address from the router.
- A correctly configured default gateway.
- DNS server addresses.

Example:

```plaintext
IPv4 Address:       192.168.1.100
Subnet Mask:        255.255.255.0
Default Gateway:    192.168.1.1
DNS Server:         8.8.8.8
```

This tells you that your computer has an IP address and knows which router to use to reach other networks.

## **Step 2: Test network connectivity (**`ping`**)**

**Objective:** Determine whether your computer can communicate with other network devices.

The best approach is to test connectivity progressively, starting with your computer and moving outwards.

**Test A: Ping your loopback address**

```cmd
ping 127.0.0.1
```

What it checks:

- Whether your computer's TCP/IP networking stack is functioning.
- It tests internal TCP/IP communication without sending traffic to your router or the internet.

**Test B: Ping your default gateway**

```cmd
ping 192.168.1.1
```

Replace `192.168.1.1` with the gateway address obtained from `ipconfig`.

What it checks:

- Whether your computer can communicate with your local router.
- Whether the local network connection is functioning.

If this fails, investigate your Wi-Fi, Ethernet connection, local network configuration or router. However, remember that some routers block ICMP ping requests.

**Test C: Ping a public IP address**

```cmd
ping 8.8.8.8
```

What it checks:

- Whether your computer can reach an external internet destination.
- It tests connectivity without needing to resolve a domain name through DNS.

Interpretation:

- Gateway responds + public IP responds = external IP connectivity is working.
- Gateway responds + public IP fails = investigate your router's WAN connection, ISP or upstream routing.

Note that a public server may block ICMP, so a failed ping alone does not prove that internet access is unavailable.

## **Step 3: Verify DNS resolution (**`nslookup`**)**

**Objective:** Determine whether domain names can be translated into IP addresses.

Computers communicate across IP networks using IP addresses. DNS helps translate human-readable domain names into those addresses.

For example:

```plaintext
google.com → 142.250.x.x
```

Run:

```cmd
nslookup google.com
```

What happens:

1. Your computer sends a DNS query.
2. The configured DNS server receives the query.
3. The DNS server looks up the domain name.
4. It returns the corresponding IP address, if available.

Example output:

```plaintext
Server:  dns.google
Address: 8.8.8.8

Non-authoritative answer:
Name:    google.com
Address: 142.250.190.14
```

This indicates that DNS resolution was successful.

**What if DNS fails?**

If you can ping `8.8.8.8` but cannot resolve `google.com`, investigate DNS configuration and connectivity.

You can test another DNS server directly:

```cmd
nslookup google.com 8.8.8.8
```

This tells `nslookup` to use Google's DNS server rather than your computer's configured DNS server.

## **Step 4: Trace the network path (**`tracert`**)**

**Objective:** Identify the routers your traffic passes through when travelling to a destination.

Command:

```cmd
tracert 8.8.8.8
```

Alternatively:

```cmd
tracert google.com
```

What happens:

1. Your computer sends probes with progressively increasing TTL (Time To Live) values.
2. Each router along the path decreases the TTL.
3. When the TTL reaches zero, the router may return a response identifying itself.
4. Windows records the responding router and response time.
5. The process continues until the destination is reached or the maximum hop limit is reached.

Example:

```plaintext
1    3 ms    5 ms    4 ms    192.168.1.1
2    8 ms    6 ms    7 ms    10.25.0.1
3   10 ms    9 ms   11 ms    102.134.22.89
4   15 ms   13 ms   14 ms    8.8.8.8
```

**How to interpret the results:**

- Hop 1: Your local router.
- Hop 2: Possibly your ISP's internal router.
- Hop 3: Another router along the ISP or upstream network.
- Final hop: Destination reached.

What if you see:

```plaintext
4     *     *     *     Request timed out.
```

It means the router did not respond to those probes within the timeout period.

It does not necessarily mean that the router is faulty or that traffic stops there. Some routers deliberately ignore or rate-limit traceroute probes while continuing to forward normal traffic.

Use subsequent hops to determine whether the destination is still reachable.

# **3. Quick diagnostic summary**

Use this table when troubleshooting actual connectivity problems.

| Observation                         | Possible cause                       | What to investigate                     |
| ----------------------------------- | ------------------------------------ | --------------------------------------- |
| No valid IP address                 | DHCP failure                         | Network adapter, DHCP server            |
| Cannot ping loopback                | Local TCP/IP problem                 | TCP/IP stack                            |
| Cannot ping gateway                 | Local connectivity problem           | Wi-Fi, Ethernet, router                 |
| Can ping gateway but not public IP  | WAN or upstream problem              | Router, modem, ISP                      |
| Can ping public IP but DNS fails    | DNS problem                          | DNS server and configuration            |
| DNS resolves but website won't open | Other connectivity/application issue | Firewall, browser, HTTPS, routing       |
| Traceroute shows timeouts           | Routers not responding to probes     | Examine subsequent hops and destination |

# **4. Putting everything together**

Here is the complete troubleshooting sequence in one diagram.

**START: Network problem reported**

**1. ipconfig /all**

Check IP address, gateway and DNS settings.

**2. ping**

Test loopback → gateway → public IP.

**3. nslookup**

Check whether domain names resolve into IP addresses.

**4. tracert**

Investigate the route and identify where responses stop.

END
