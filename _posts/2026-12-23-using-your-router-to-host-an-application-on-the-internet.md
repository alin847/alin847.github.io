---
title: "Using Your Router to Host an Application on the Internet"
math: false
---

Typically, when you want to host an application on the internet, you can use free/paid services from providers like Oracle, Cloudflare, Render, Vercel, AWS, etc. However, it turns out that you might actually be able to host your application on the internet using your existing home infrastructure (e.g., computer, router, and internet service provider (ISP)).

The outline of the blog is (1) how to set it up and (2) deep dive into what happens in the router that makes it work.

Rather than walking through the exact steps I took, I will explain the general idea to set this up as the specific steps may vary depending on your router, ISP, and operating system.

1. **Reserve a private IP address for your computer hosting the application on your router’s admin page.** Specifically, I assigned an unused private IP address (e.g., 192.168.1.100) to the MAC address of my computer’s ethernet adapter.

2. **Setup dynamic DNS using No-IP from your router’s admin page.** This gives you a domain name for the router’s public IP. We use dynamic DNS because our router’s public IP address assigned by your internet service provider (ISP) can rotate.

3. **Add a firewall rule to allow incoming TCP connections to your private IP address and internal port (e.g., 192.168.1.100:443).** Without this firewall rule, your computer will drop packets even if it was received from the router.

4. **Setup port forwarding on your router to forward external port 443 (the standard IANA‑assigned port for HTTPS) to your private IP address and internal port (e.g., 192.168.1.100:443).** This allows for incoming traffic to port 443 to be redirected to your computer. The private IP address must match the one you reserved on step 1, but the internal portal number can be arbitrary as long as it is unused.

5. **Launch your application to listen on port 443 (or any arbitrary port you picked).**

With these steps completed, here is how someone might be able to access your application on the internet (Fig. 1).

![Figure 1]({{ '/assets/images/router-hosting-figure-1.png' | relative_url }})

*Figure 1. Accessing a home-hosted application through DNS, port forwarding, and a firewall.*
{: .figure-caption}

1. User request for www.personal-website.com results in a DNS lookup query for that domain name.

2. DNS returns the public IP address for www.personal-website.com.

3. The packet routes to public IP 105.90.1.2 which is our router.

4. The router uses the port forwarding rule to forward the packet to private IP 192.168.1.100:443.

5. The firewall checks that the packet is permissible, and allows the packet to reach our computer hosting the application.

Now you can host your own personal website, minecraft server, or whatever you desire without relying on paid providers!

For the technically curious, the following sections dive deeper into the networking technology that makes this possible.

## Understanding NAT/NAPT

In short, Network Address Translation (NAT) is a way for routers to translate between public IP addresses and private IP addresses. For now, we can simply view it as the following mapping

```text
(private IP) <-> (public IP)
```

There are a couple of reasons why the internet uses NAT. For one, the number of publicly available IP addresses (IPv4 specifically) has been exhausted in 2011. And secondly, NAT offers some form of privacy protection from the outside internet. Before we dive deeper into what NAT is, we have been using the terms private and public IP quite frequently. Let’s first go over the concept of private and public IP.

### Public vs Private IP Address

A **public IP address** is publicly routable across the whole internet, meaning someone from across the world can communicate with it (e.g., sending a packet to the address). However, a **private IP address** is not publicly routable across the whole internet. It is only routable on the same local area network (LAN), meaning your classmate on the same campus network (i.e., a local network) can communicate with it.

It turns out that private IP addresses are quite useful. Because private IP addresses are only routable on the same LAN, private IP addresses do not need to be distinct between LAN to LAN (e.g., a device at MIT and another at Harvard can share the same private IP address 192.168.0.1). What makes this possible is that IPv4 reserves some IP address range to private IP addresses (i.e., these addresses are not publicly routable). Below is a table of the reservation bands.

| Address Range | Typical Use |
| --- | --- |
| 10.0.0.0/8 | Large enterprise |
| 172.16.0.0/12 | Medium-sized networks |
| 192.168.0.0/16 | Small networks |

This means a network administrator has the freedom to assign private IP addresses to devices without worrying about whether an IP address has been taken or not. This allows for easy management of devices on the local network. Another benefit is enhanced protection because devices outside the LAN are unable to reach devices inside the LAN\*. Finally, it conserves public IP addresses because not every device needs to have a permanent public IP address attached to it.

\*Devices outside the LAN can reach devices inside the LAN if port forwarding is set up.

### How NAT/NAPT Works

In most cases NAT usually refers to Network Address Port Translation (NAPT). We will focus our discussion on NAPT because it is used widely across the internet.

NAPT sits on the router responsible for handling traffic between the LAN and internet. Internally, the router maintains a table of translations, which can be thought of as mappings, between private and public IP addresses and ports with some extra fields (Table 1).

| Private IP | Private Port Number | Public IP | Public Port Number | Destination IP | Destination Port Number | Protocol |
| --- | --- | --- | --- | --- | --- | --- |
| 10.0.0.1 | 100 | 72.69.54.100 | 500 | 142.251.150.4 | 443 | TCP |
| 10.0.0.2 | 200 | 72.69.54.100 | 501 | 142.251.150.4 | 443 | TCP |

*Table 1. Example NAPT translation table.*
{: .table-caption}

We will walk through NAPT through an example of setting up and closing a TCP connection from our computer to Youtube.com (Fig. 2). Our computer is connected to our LAN with private IP 192.168.1.14 and private port 100. Youtube.com lives on public IP 142.251.150.4 and public port 443.

![Figure 2]({{ '/assets/images/router-hosting-figure-2.png' | relative_url }})

*Figure 2. Outgoing and incoming packet translation through NAPT.*
{: .figure-caption}

On the sending side, a simplified packet we want to send might look like the following:

```text
192.168.1.14 (src IP) | 100 (src port) | 142.251.150.4 (dest IP) | 443 (dest port) | data
```

Once the packet reaches our router that is exposed to the internet, the router performs NAPT. It identifies a free port and temporarily assigns that port to the TCP session. In our example, our router has public IP 105.90.0.2 and port 500 free. Thus, it records the following mapping in its NAPT translation table alongside its destination IP so it knows how to translate a receiving packet:

```text
(192.168.1.14 private IP | 100 private port) <-> (105.90.0.2 public IP, 500 public port)
```

And it rewrites the packet header, replacing the private src IP and port with the public ones as the following:

```text
105.90.0.2 (src IP) | 500 (src port) | 142.251.150.4 (dest IP) | 443 (dest port) | data
```

On the receiving side, when a packet is received, the router multiplexes the packet to the correct destination by using the NAPT translation table. Suppose our incoming packet is

```text
142.251.150.4 (src IP) | 443 (src port) | 105.90.0.2 (dest IP) | 500 (dest port) | data
```

The router sees that the mapping exists in the NAPT translation table, so it rewrites the destination IP and port in the packet header to the private ones as the following:

```text
142.251.150.4 (src ip) | 443 (src port) | 192.168.1.14 (dest ip) | 100 (dest port) | data
```

Now this packet is routable within our local network because it uses a private IP. Once this TCP session terminates or timeouts, the NAPT translation entry is deleted.

### Side Effects of NAT/NAPT

**Q: How does NAT solve the limited IPv4 address pool?**

A: Rather than assigning a permanent IPv4 address to every device in the world, we only need to assign a handful of permanent IPv4 addresses to routers. The routers will then be responsible for multiplexing these IPv4 addresses to devices when it needs to connect with the internet. In other words, our devices share a public IPv4 address.

**Q: How does NAT provide privacy protection from the internet?**

A: With NAT, our private IP addresses are never exposed directly to the internet (e.g., they are overwritten in the router). Additionally, NAT provides uni-directional sessions. This means that only the source (e.g., our device in LAN) can initiate a session with the internet. It is not possible for devices outside of our LAN to initiate a session with a device inside our LAN. The router will see the incoming packet and find no matching NAT entry (e.g., never created or terminated), so the packet will get dropped.

## Port Forwarding

So far, NAT provides us with enhanced privacy because it disallows incoming traffic. However, what happens if we want incoming traffic because we are hosting a server? One way to address this is through port forwarding. Essentially, we install a permanent rule that tells the router to send traffic from a port to an application.

```text
(public IP, public port) -> (private IP, private port)
```

Now, anyone who discovers this (public IP, public port) pair can send packets to your application. Thus, your application is exposed to the whole internet, which can leave your application vulnerable to the internet (e.g., DDoS attacks).

## Reference

1. <span id="ref-rfc3022"></span>P. Srisuresh and K. Egevang, “Traditional IP Network Address Translator (Traditional NAT),” RFC 3022, January 2001. [doi:10.17487/RFC3022](https://doi.org/10.17487/RFC3022).
