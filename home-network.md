# Home network tips

These tips come from the same setup as my
[DIY 5G home internet guide](README.md), but they aren't specific to 5G.
They work with any internet connection.

## Contents

- [Wi-Fi routers](#wi-fi-routers)
- [Ethernet switch](#ethernet-switch)
  - [2.5 Gb Ethernet](#25-gb-ethernet)
  - [Managed switches](#managed-switches)
  - [SFP+ and DAC cables](#sfp-and-dac-cables)
- [DNS and ad blocking](#dns-and-ad-blocking)
- [Router monitoring dashboard](#router-monitoring-dashboard)
- [License](#license)

## Wi-Fi routers

I don't recommend TP-Link routers, especially its Wi-Fi 6 (AX) models.
TP-Link sold many of them in several hardware versions (V1, V2 and so on),
each with its own firmware, and in my experience it stopped updating the
older versions quickly. When you buy one, you usually can't tell which
version you'll get, either.

## Ethernet switch

Most routers have only a few fast Ethernet ports. The GL.iNet Flint 2
(GL-MT6000) has two 2.5 Gb ports, one of them the WAN port by default, plus
four 1 Gb ports. While I used it as my router, I connected a 2.5 Gb switch
with 10 Gb SFP+ ports to it to get more fast ports. SFP+ ports take a small
fiber or copper module, for example for a PC with a 10 Gb network card
(see [SFP+ and DAC cables](#sfp-and-dac-cables)).

This is less of a problem on GL.iNet's newer Wi-Fi 7 routers. The Flint 3
(GL-BE9300) and Flint 3e (GL-BE6500) each have five 2.5 Gb ports: one WAN,
one that can be WAN or LAN, and three LAN. You can still add a switch if
you need more 2.5 Gb ports.

### 2.5 Gb Ethernet

I recommend 2.5 Gb Ethernet for everything wired. Many PC motherboards
from about 2020 on already have a 2.5 Gb port. The MSI MAG B550 Tomahawk,
for example, has one with a Realtek RTL8125B network chip. Most AM5
boards, and Intel boards for 12th-gen and newer CPUs, have one too. Many
budget boards still only have 1 Gb, though, like MSI's PRO A620M-E and
most H610 boards, so check the specs before you buy. If your internet is
slower than 1 Gb, like most 5G connections, 2.5 Gb won't make it faster,
but it does speed up transfers inside your home, like between PCs or to a
network drive.

Many newer motherboards use Realtek network chips, and in my experience
their Windows drivers are less trouble. On my ASRock X570 Taichi (AM4),
which has an Intel I211AT network chip, I had strange problems with
Intel's network drivers in Windows. Installing newer Realtek drivers on
boards with Realtek chips was much easier and never crashed the computer.
That's on Windows. For firewalls based on FreeBSD, like OPNsense and
pfSense, Intel network cards are the safer choice (see
[Router firmware](README.md#router-firmware) in the main guide).

### Managed switches

**Get a managed switch, and wait for a sale.** On AliExpress, unmanaged
2.5 Gb switches with the same ports are only about $5-10 cheaper than
managed ones. A small managed one is often marked down to about $44, and
the coupons during AliExpress sale events bring it to about $35-40.

One brand to look at is Horaco. ServeTheHome reviewed its 8-port 2.5 Gb
switch with a 10 Gb SFP+ port in 2023 and found it cheap, silent and low
power, at about 1.6 W idle. That review was of the unmanaged version, but
the managed one is built on the same Realtek chips. In 2023 ServeTheHome
paid about $95 for the unmanaged one, and the managed one cost about the
same, around $85 on sale. Prices have come down a lot since then. The
managed version supports 802.1Q VLANs, QoS, spanning tree (STP/RSTP,
which stops network loops), IGMP snooping and link aggregation. It doesn't
get firmware updates as regularly as an ASUS or GL.iNet router or a
Quectel modem, but its settings and features are already good enough for
a home network.

Its QoS has up to 8 queues. You put each port in a queue and give each
queue its own priority. The switch then takes turns between the queues by
weighted round robin, so higher-priority queues get more of the bandwidth.

GL.iNet routers have QoS too, under FLOW CONTROL > QoS on firmware 4.9 and
newer. It can't run together with Network Acceleration, the setting that
lets the router's chip forward traffic in hardware instead of with its CPU,
so GL.iNet's firmware turns acceleration off when you turn QoS on. A
switch's QoS doesn't have that tradeoff, because the switch chip handles
its queues in hardware.

A managed switch lets you split your network into VLANs, which are separate
virtual networks on the same switch. For example, you can put the access
point for your guest Wi-Fi on its own VLAN, so guests can't reach the rest
of your network. You can do the same for smart TVs and other smart home
devices, so if one of them is hacked, it can't reach your computers. Your
router has to support VLANs too. OpenWrt-based firmware like X-WRT does,
and GL.iNet's own firmware has had them in its admin panel since version
4.11, under Network > LAN > Add A New Network.

The main security difference between these switches and a router like a
GL.iNet or ASUS is firmware updates. The switches rarely get them, so a
security problem found later may never be fixed. For example, one Sodola
model got a security advisory (CVE-2026-27751) in 2026 because its
admin/admin login never asks to be changed. Set your own password when you
first log in, and only open the settings page from your own network.

When you're away from home, connect to your WireGuard VPN first (see
[Remote access](README.md#remote-access) in the main guide) instead of
opening the switch to the internet. WireGuard
encrypts everything between your phone or laptop and your WireGuard
server, so the trip across the internet is protected. From the WireGuard
server to the switch, it's ordinary traffic on your home network. Be
careful changing VLAN settings over the VPN, because a mistake can cut off
your own connection until you get home.

### SFP+ and DAC cables

If the 10 Gb device is close to the switch and has an SFP+ port too, like
a PC with an Intel X520 card, use a passive DAC (direct attach copper)
cable. It's a short cable with an SFP+ plug built into each end. It costs
less than an RJ45 module for the switch, which is about $30, and it uses
far less power, about 0.1 W instead of about 2.5-3 W. That means a lot
less heat, which matters on these small fanless switches. ServeTheHome
measured the Horaco switch above going from about 1.6 W idle to 3.3 W with
one RJ45 module plugged in. Fiber modules also run much cooler than RJ45
ones. A DAC cable has slightly lower latency as well, but only by about 2
microseconds, which you won't notice. Passive DAC cables only come in short
lengths, usually 5-7 m at most, so for longer runs use fiber or an RJ45
module. I haven't tried fiber myself, since I don't know how to terminate
fiber cable (put the connectors on). You usually don't have to, though,
because fiber patch cables come ready-made with the connectors on, in many
lengths. ServeTheHome found the Horaco's SFP+ port worked with generic DAC
cables and fiber modules.

## DNS and ad blocking

GL.iNet's firmware includes two DNS tools, Unbound and AdGuard Home. I
recommend AdGuard Home. It blocks ads and trackers for every device on your
network, and you can add a lot of blocklists to it. For the DNS servers it
forwards to, pick one of the encrypted options, such as NextDNS, Cloudflare
or Control D, so your DNS lookups aren't sent across the internet in plain
text.

If you have a separate Linux computer that's always on, you can run
AdGuard Home on it instead, and set the GL.iNet router's Unbound option to
forward DNS queries to it. In my experience that's much quicker and better
than dnsmasq, the DNS server OpenWrt uses by default. Every device on your
network then depends on that computer for DNS, and if it's off, websites
stop loading, so keep it running. It doesn't need to be powerful. A small
64-bit ARM board like a Raspberry Pi or Orange Pi is enough for a home's
DNS, and it uses little power, which also helps on a UPS (see
[Power outages](README.md#power-outages) in the main guide). For the same
reason, the GL.iNet router can run AdGuard Home itself just fine, since it
has a similar ARM processor.

Use Linux on that computer. AdGuard Home also has a Windows version, but
in my experience it had a lot of strange issues. It also needs a board that
runs a full operating system. Microcontroller boards, like most STM32 or
ESP32 boards, can't run AdGuard Home at all.

If a website or app stops working after you add a blocklist, look for a
blocked domain in AdGuard Home's query log and allow it.

## Router monitoring dashboard

If you like tinkering, you can collect your router's statistics, like
traffic, connections and Wi-Fi clients, on a separate Prometheus and
Grafana server and get a dashboard of them. Prometheus collects and stores
the numbers, and Grafana draws the dashboard. Run them on another computer,
not on the router, for example the Linux computer from
[DNS and ad blocking](#dns-and-ad-blocking). On GL.iNet or X-WRT, there are
two common ways to get the numbers from the router:

- **SNMP.** Install the `snmpd` package on the router. Prometheus can't
  read SNMP by itself, so also run Prometheus's SNMP exporter on the
  server. This works for other devices that support SNMP too, but cheap
  managed switches like Horaco and Hasivo usually don't have SNMP at all.
- **prometheus-node-exporter-lua.** This OpenWrt package serves the
  router's statistics in Prometheus's own format, so Prometheus can read
  them directly. Ready-made Grafana dashboards exist for it, such as
  dashboard 11147. By default it only answers on the router itself, so set
  its listen interface to `lan`.

## License

Copyright (c) 2026 Marshall Wagner

This page is part of the DIY 5G home internet guide and is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Creative Commons
Attribution 4.0 International), like the rest of the guide. The full
license text is in the `LICENSE` file.
