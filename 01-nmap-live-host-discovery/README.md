[← Learning journal](../README.md)

# Nmap Live Host Discovery

[TryHackMe room](https://tryhackme.com/room/nmap01) · December 2026 · Nmap on Linux

In my first local check, I counted every address marked `up` as another computer. Then I compared that list with the output of `ip addr`, which shows the addresses of the machine's network interfaces. **One of the addresses was my own.**

After that, I started comparing individual addresses instead of just reading the total at the bottom.

## What I tried

I used Nmap in the TryHackMe AttackBox, a Linux machine I accessed through my browser. My goal was to find out which devices responded. Whether a particular service was available was a separate question.

I compared the results of ICMP Echo (ping), TCP and UDP checks over the same address range. Some addresses appeared repeatedly. One showed up in just one check. A computer on the lab diagram was missing from all three sets of results.

## Three things I learned to keep separate

| What I saw | What it told me |
| --- | --- |
| An IP address in a list | The address was in the range I selected. It could be unused. |
| A name from reverse DNS | A DNS server had a name for the address. That record could outlast the device's connection. |
| `Host is up` during discovery | Nmap had evidence of activity at that address. I still needed to check whose address it was. |

I had expected a reverse DNS lookup to help me find the missing computer. The important detail was **who answered**. A DNS server can answer a question about a computer even when that computer is switched off.

## Why does a computer need both an IP and a MAC address?

This was the part I found hardest to picture. Imagine I move my laptop to a different network and print the same page again. The printer keeps its IP address. What changes is the destination MAC address on the first Ethernet frame, the envelope that carries the IP packet over the local link.

### When the printer is on the same network

![A laptop sends an IP packet for a local printer through a switch. Both sides of the switch show the printer as the destination MAC.](./images/local-delivery.svg)

If the laptop doesn't know the printer's MAC address, it uses the Address Resolution Protocol (ARP) to ask which device has the printer's IP. The printer replies with its MAC address. The switch forwards the frame without changing its destination MAC.

### When the printer is on another network

![The printer stays the IP destination. On the first link the frame goes to the router's local MAC. On the second it goes to the printer's MAC.](./images/routed-delivery.svg)

The laptop now needs the MAC address of its gateway, the router. The router builds a new frame for the printer's network. If it needs the printer's MAC address, it makes its own ARP request there. In this example there is no address translation, so the destination IP stays the same.

<details>
<summary>How does the reply get back to the laptop?</summary>

The printer sends the reply to its own gateway, with the laptop as the IP destination. On the final link the router addresses a new frame to the laptop's MAC. The printer never needs to know that MAC.

</details>

In the simulator, I saw ARP before the first ping. When I repeated the ping, I only saw the ping traffic. That made sense once I learned that a computer can temporarily store the IP-to-MAC mapping in its ARP cache.

## How I would use this at work

Suppose an office printer appears in yesterday's inventory but doesn't respond today. If the printer gets its address automatically, I'd check its DHCP lease history to see whether its address changed. I'd also check when the print server last completed a job on that printer.

**Example handover note**

> I received no reply from the printer's recorded IP during today's check. DNS still returns its name. I can't confirm whether the printer is offline. I'll compare the recorded address with the latest one assigned to it.

The habit I want to keep is to record the observation first and say what still needs checking.

## References

- [Nmap Reference Guide — Host Discovery](https://nmap.org/book/man-host-discovery.html)
- [RFC 826 — Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 5737 — IPv4 addresses for documentation](https://www.rfc-editor.org/rfc/rfc5737)
