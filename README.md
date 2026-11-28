# DIY 5G home internet

How I replaced my carrier's 5G gateway with my own modem, antenna and router,
and what I learned along the way: which parts to buy, which modem mode to use,
how to get a static IP from T-Mobile, and how to make peer-to-peer games and
remote access work.

This is written for people who are comfortable following commands step by
step but are new to 5G modems and OpenWrt. It reflects my own setup in the US
as of November 2026. Prices, plans and carrier policies change, so check them
before you buy. Where I say what I paid, that's from when I bought the
part, in some cases a few years ago. Prices marked November 2026 were
checked then.

## Contents

- [Why I built my own](#why-i-built-my-own)
  - [Before 5G](#before-5g)
  - [Compared with Starlink](#compared-with-starlink)
- [What you need](#what-you-need)
  - [Wi-Fi](#wi-fi)
  - [Ethernet switch](#ethernet-switch)
- [Cooling (optional)](#cooling-optional)
- [Router firmware](#router-firmware)
  - [Using OPNsense or pfSense as a firewall](#using-opnsense-or-pfsense-as-a-firewall)
- [QMI or ECM mode](#qmi-or-ecm-mode)
- [Choosing a carrier](#choosing-a-carrier)
  - [T-Mobile's 5G bands](#t-mobiles-5g-bands)
- [T-Mobile business internet](#t-mobile-business-internet)
- [Speeds I've seen](#speeds-ive-seen)
- [Static IP, CGNAT and gaming](#static-ip-cgnat-and-gaming)
- [Remote access with WireGuard](#remote-access-with-wireguard)
- [DNS and ad blocking](#dns-and-ad-blocking)
- [Power outages](#power-outages)
- [Troubleshooting](#troubleshooting)
  - [Quectel's Windows tools](#quectels-windows-tools)
- [License](#license)

## Why I built my own

With the gateway T-Mobile loaned me, the internet cut out at random for 5 to
20 minutes at a time, especially during long gaming sessions. I never
confirmed why, but overheating is the most likely cause. When I checked it
during one of the outages, its buttons were hot enough to burn my fingers.
The other possibility is that it lost the 5G signal, since it only had its
built-in antennas, inside the house.

A DIY setup deals with both causes. You choose a modem that copes with
heat, an antenna that suits your location, and where to put them. My own
equipment fixed the random drops. Later, a static IP fixed the problems I had
with peer-to-peer games and hosting things at home.

### Before 5G

Before 5G home internet, our options were poor. The other local internet
provider had offered the same speeds since the company was founded in 2003:
2 Mbps download and 3 Mbps upload for $50 a month, and for a long time,
anything over 8 Mbps cost more than $100 a month. At 2 Mbps, downloading a
game like GTA V or Battlefield 1 took 4-7 days. Later it went to 5 Mbps
download (about 4 Mbps upload) for $70 a month, and then 15 Mbps download
(4-7 Mbps upload) for the same $70. It never offered more than about
18-20 Mbps download, and the upload was never enough for live streaming.

AT&T's website only listed DSL for us, and every time I called to buy it,
they said it was discontinued and they weren't taking new customers. Its
fiber and other home internet were only for addresses inside the cities.
None of the carriers offered us their own 4G LTE home internet either. AT&T
only sold phone service and pay-per-use hotspot plans with about 5 GB of
data.

So from 2017 until about 2020 or 2021, a little before the carriers started
selling 5G home internet, we had 4G LTE home internet on AT&T's network
through a third-party company. It was sold as unlimited and cost $70-90 a
month, but after a few months AT&T started cutting off the service once we
had used about 200 GB in a month. The limit wasn't even fixed. One month we
used 250 GB, and the next month they cut us off at 200 GB. Downloading
Microsoft Flight Simulator 2020, a game of about 100 GB, used up almost the
whole monthly limit in 2 days. When we contacted the reseller, they said the
plan had a hidden 200-250 GB usage limit, and they couldn't do anything
about it. With no better option yet, we were stuck with it. After that, I
didn't trust AT&T for home internet.

Every option had a catch. The local provider was slow, but it was
unlimited, so at least it never cut us off. The reseller looked better on
paper because it was sold as unlimited. Plans with a monthly cap had the
same problem we ran into with the reseller. AT&T's own rural LTE service,
Fixed Wireless Internet, which it offered in some rural areas from 2017,
had a 160 GB cap when it launched. Satellite internet from HughesNet,
Viasat and Dish worked the same way back then: 8-20 Mbps download with a
monthly data limit, and once you hit it, speeds dropped to around 1 Mbps or
less, which is barely usable.

### Compared with Starlink

Starlink is the next step up from the older satellite internet companies:
HughesNet, Dish and Viasat. It's better than all of them. Its fastest home
plan, Residential Max, costs about $130-140 a month depending on your
address, which is still cheaper than Viasat at $200-400 a month. It costs
more than 5G home internet, though.

If 5G is available where you live, it's much cheaper than Starlink. I
haven't had Starlink myself, but family members and other people who tested
it showed me their results: about the same speeds I was getting from
T-Mobile's 5G home internet, roughly 240-340 Mbps download and 17-40 Mbps
upload. T-Mobile had the lowest price for the fastest speed I could get.
My T-Mobile business internet plan was $50 a month with the $5 autopay
discount, plus $3 for the static IP: about $53 a month, less than half the
price of Starlink Max. Starlink's cheaper plans, $55 a month for up to
100 Mbps and $85 for up to 200 Mbps (November 2026 list prices), are slower
than the speeds above.

The three big carriers' 5G home internet plans all cost well under
Starlink Max, even the most expensive ones. In November
2026, Verizon's top 5G home plan (5G Home Ultimate) was $85 a month without
any discounts, T-Mobile's (All-In) about $70 with autopay, and AT&T Internet
Air about $60-65 with autopay. If you also have phone service with the same
carrier, most take another $10-20 or so a month off the home internet.
Check whether that discount applies to business internet, though, because
Verizon's doesn't.

Since my download speed dropped this year (see
[Speeds I've seen](#speeds-ive-seen)), I'm less sure about the speed side
of that comparison. It's still cheaper than Starlink, and it's good enough
for everyday use.

The DIY hardware is a one-time cost. In November 2026 that was about
$185-300 for the modem, about $22-30 for the enclosure, and about $60 for
an outdoor antenna if the included ones aren't enough, plus a computer to
run the router on. You only pay it once, so even after the hardware, DIY 5G
on T-Mobile costs a lot less than Starlink in the long run. At about
$77-87 a month less than Starlink Max, the modem, enclosure and antenna pay
for themselves within about three to five months.

Starlink doesn't avoid the NAT problem either. Its residential plans use
CGNAT too, so you get the same trouble with peer-to-peer games and hosting
described in [Static IP, CGNAT and gaming](#static-ip-cgnat-and-gaming).
Starlink only offers a public IPv4 address on its Priority plans, and that
address can change, so it isn't a static IP. On T-Mobile business internet,
a static IP is an add-on that costs $3 a month.

From what I've seen, Starlink can also cut out in bad weather, like a big
storm. I watched someone live stream over Starlink, and the connection
often dropped at random. The streamer had a second internet connection as a
backup, but it took a while to take over each time, so the stream kept
going down until it did.

5G home internet usually doesn't have this problem. T-Mobile's 5G bands
(600 MHz to 2.5 GHz) are much lower frequencies than Starlink's satellite
signal (above 10 GHz), and rain barely affects them.

## What you need

| Part | What I use | Notes |
|---|---|---|
| 5G modem | Quectel RM520N-GLAA | An M.2 card. Get the **GLAA**, not the GLAP (see below). |
| USB enclosure | Waveshare 5G DONGLE Module (also listed as "USB TO M.2 B KEY") | Turns the M.2 modem into a USB device. Comes with a heatsink, thermal pad, antenna cables, a USB extension cable and basic indoor antennas. See the warning below. |
| Antenna | Quectel YEMX425J1A, a 4x4 omnidirectional outdoor antenna | Try the included indoor antennas first, and only buy one of these if you need it. |
| Router | X-WRT (OpenWrt-based) on a DIY PC | Mine is a Ryzen 5 5600X PC with Intel X520 and X540 network cards, running X-WRT as a virtual machine in Proxmox, with the modem passed through over USB. That is far more than you need, and any PC that can run OpenWrt works. |
| Wi-Fi | An old consumer router as an access point | A PC router usually has no Wi-Fi. See [Wi-Fi](#wi-fi). |
| SIM and plan | T-Mobile business internet | Needed to use your own equipment. A phone plan's SIM won't do (see [Choosing a carrier](#choosing-a-carrier)). See [T-Mobile business internet](#t-mobile-business-internet). |

### The modem: RM520N-GLAA, not GLAP

The RM520N comes in two versions. The **RM520N-GLAP** only works in PCIe
mode, so it won't work in a USB enclosure. For a USB setup like this one, get
the **RM520N-GLAA**.

The **GL** means it's Quectel's global version, made to work with most 5G
and 4G LTE bands used around the world. That includes every band in this
guide: T-Mobile's n71, n41 and n25, the n77 (C-band) 5G that AT&T and
Verizon use, and the LTE bands B2, B12, B13 and B66. It doesn't support
mmWave, the very high-frequency 5G some carriers use in parts of cities.

When I bought mine, it was much cheaper on AliExpress or Alibaba (about
$110-160) than on Amazon ($220-240). Prices have gone up since. In
November 2026, most AliExpress listings for the RM520N-GL were about
$185-300. Be careful with listings far below that, because they may be
fake, used or refurbished. AliExpress orders usually take about 2-4 weeks
to arrive. If an order arrives after its estimated delivery date,
AliExpress usually gives you a small coupon, about $1-3, for a later order.

I chose this modem, which uses Qualcomm's Snapdragon X62 chip, for its 5G
SA support and for carrier aggregation, which combines two 5G bands for more
speed or reliability. In practice I didn't notice a difference whether
carrier aggregation was active or not, and my connection is nowhere near the
modem's limits.

Newer modems based on the Snapdragon X72 or X75 can cost about the same now,
but for the same reason they probably won't be much faster on a typical 5G
home connection. Their newer 5G features also only help if your carrier's
towers support them. If you buy one, check that it works over USB (unlike
the GLAP above) and that your router firmware supports it.

**Avoid 5G RedCap modems** (for example ones based on the Snapdragon X35).
RedCap means "reduced capability". It is a cut-down 5G made for cheap,
low-power devices like smartwatches and sensors. It uses a much narrower
slice of the band, can't combine bands, has fewer antennas, and tops out at
around 220 Mbps download. It is often advertised with "low latency", but
that is compared with 4G LTE. In theory its latency is about the same as a
full 5G modem like the X62 or X65. For home internet you would give up
speed and gain nothing.

### The USB enclosure

The Waveshare 5G DONGLE Module comes as a kit: the adapter board, a heatsink
with a thermal pad, IPEX-to-SMA cables that connect the modem's small antenna
sockets to standard SMA connectors on the board, a short USB extension cable,
and a set of basic indoor antennas. The SMA connectors make it easy to swap
in a better antenna later.

I bought mine from Waveshare's official store on Taobao: about $10 for the
board, plus 74 yuan (roughly $10) for international shipping. It was the
cheapest option I found that came with everything needed to work out of the
box. Outside China, Waveshare sells it on its
[own website](https://www.waveshare.com/usb-to-m.2-b-key.htm), on
[Amazon](https://www.amazon.com/dp/B0CNT4S76J) and through resellers like
RobotShop, usually for more. On Waveshare's website, the version without a
modem was about $22 in November 2026. Make sure you buy the version without
a modem if you already have one.

It works, but it has a weak point: its USB Type-A plug is built onto the edge
of the circuit board. With steady sideways stress over a long time, the plug
can snap off the board.

- **Use the extension cable that comes with it.** It's a short USB 3.0 cable,
  under 3 feet, with one socket and two USB plugs. Plug the board into the
  socket instead of straight into the computer, so the board's plug carries
  no weight or cable strain. If you use a different cable, keep it short and
  good quality, because thin cables lose voltage, which can make the
  modem disconnect.
- **One plug is enough on a computer with stable USB power.** The second plug
  draws extra power from a second USB port, for low-powered boards like a
  Raspberry Pi.
- Use a USB 3 port, so the modem runs at full speed.
- **Get a board with four antenna (SMA) ports**, like this one. Many 4G LTE
  adapter boards, and many LTE antennas, only have two, and a two-port board
  can never use a full 4x4 MIMO antenna. A good 4x4 antenna costs about
  $40-80, so a cheaper 2x2 one isn't worth it.
- Enclosures with a USB-C socket and a separate cable avoid the problem.
  When I bought mine, the ones I found cost about twice as much. Waveshare
  now also sells a newer
  [USB 3.2 version](https://www.waveshare.com/usb-3.2-gen1-5g-dongle.htm)
  of this enclosure with a USB-C socket, an aluminum case, four SMA ports
  and a 1 m USB cable, from about $30 in November 2026. I haven't tried it,
  but it avoids the weak plug for only a few dollars more.

### The antenna

In my experience, the antenna matters more than anything else in this list.

**Start with the basic indoor antennas that come with the enclosure.** If
they give you a good signal and a stable connection, you don't need anything
else. Only buy a separate 5G antenna if they don't.

**A better antenna only helps if your signal is weak.** If you already get
a good signal, a higher-gain antenna won't make your connection faster,
because your speed is then limited by the tower and how busy it is. In the videos I
watched comparing Waveform's antennas, the higher-gain models got basically
the same speeds as the others, about 200-340 Mbps download.

Many of the indoor antennas I tried couldn't hold a stable connection in QMI
mode (see [QMI or ECM mode](#qmi-or-ecm-mode)). Indoors, the signal has to
get through walls, the roof and windows, which all weaken it. A good outdoor
antenna solved it for me, and it doesn't always have to go outside. Placed
indoors right next to the wall on the side of the house that faces the
tower, my outdoor antenna gets the same signal as it does outside.
Community maps like CellMapper can help you find where the nearest tower is.

Many indoor antennas that screw straight onto the modem or router are
omnidirectional too, but they usually have only about 1-4 dBi of gain, less
than an outdoor antenna like mine. They're also stuck wherever the device
is, so you can't move them or turn them toward the tower. An outdoor
antenna on cables can go where the signal is best, such as against the wall
that faces the tower, while the modem stays next to the computer.

Keeping the outdoor antenna inside also saves work. If you mount it
outdoors, every SMA joint that ends up outside, where one cable screws onto
another, has to be sealed against water and rust, for example with
self-fusing tape or a weatherproof boot. Mine stays inside next to the
wall, so those joints don't need any protection. Waveform's outdoor
antennas need the same sealing outdoors, unless the model comes with its
own weatherproof cover for the connectors.

- **What I use:** a Quectel omnidirectional outdoor antenna, placed indoors
  next to the wall that faces the tower: the
  [YEMX425J1A](https://www.quectel.com/product/yemx425j1a-5g-pole-wall-suction-mount-combo-antenna/),
  which Quectel lists for its RM520 series modems. It has four antennas in
  one housing, each with its own cable and SMA plug, so it uses all four of
  the enclosure's antenna ports (4x4 MIMO). It also has an IP67 weatherproof
  housing and a pole, wall or suction-cup mount. According to Quectel's
  [datasheet](https://www.quectel.com/content/uploads/2024/03/Quectel_Antenna_YEMX425J1A_Datasheet_V1.3.pdf),
  its peak gain is up to about 5-6 dBi depending on the band: about
  4-5 dBi on T-Mobile's n41 and n25, but only about 0-2 dBi on n71. The
  low gain on n71 isn't a big problem, because n71 is a low band with a
  long range that gets through walls well, so it doesn't need much antenna
  gain. It's also mostly a fallback (see
  [T-Mobile's 5G bands](#t-mobiles-5g-bands)). The gain on the fast bands,
  n41 and n25, matters more. Mine is an
  engineering sample from 2025. It cost about $50-70 including shipping
  from China, which was still cheaper than similar antennas from US
  sellers. I bought it from Quectel's official store on Taobao, a Chinese
  shopping platform that most people outside China can't easily use. You
  don't need to, though. Quectel's website lists electronics distributors
  such as Mouser and DigiKey, and in November 2026 DigiKey had it for
  about $60 for one.

- **Easier to buy:** Waveform sells several outdoor 5G antennas on Amazon
  and its own website. They seem good and arrive quickly, but they cost a
  lot more. Its omnidirectional 4x4 antenna, the
  [QuadMini](https://www.waveform.com/products/quadmini), is similar to my
  Quectel one. Waveform rates it at up to 5 dBi. In November 2026 it was
  about $150-200, roughly two to four times what mine cost. Waveform does publish
  full spec sheets for its antennas, gain included, which makes them easier
  to compare. Quectel's product page doesn't list the gain, so you have to
  find it in the datasheet PDF.
- **If you really can't get a signal:** get a directional antenna. I'd
  recommend Waveform's
  [QuadPro](https://www.waveform.com/products/quadpro), a 4x4 MIMO panel
  with up to 9 dBi gain, about $250-315 in November 2026. Like the
  QuadMini, it uses all four of the modem's antenna ports, but it has to be
  aimed at the tower.

  The only Waveform antenna with more gain is the
  [Griddy](https://www.waveform.com/products/wideband-parabolic-grid-antenna),
  a grid parabolic antenna rated at up to 24 dBi, about $243-320. It has
  big drawbacks:
  - It has a single antenna path, so one Griddy only uses one of the
    modem's four antenna ports and gives up 4x4 MIMO. For all four ports
    you would need four of them.
  - It needs a clear line of sight to the tower. Trees and buildings in the
    way make it much less effective.
  - It's big, about 2 by 3 feet, and is meant to go outside. A homeowners'
    association (HOA) may not allow it, so it's easier if you own your home
    outside an HOA. If you do have HOA rules to deal with, a low-profile
    antenna like the QuadMini or my Quectel one is less likely to cause
    problems.

  Waveform also sells cheaper directional antennas: a single-path Log
  Periodic Outdoor Antenna that looks like a Yagi (up to 11 dBi, about
  $45-80, so four of them for 4x4), and the 2x2
  [DualPlus](https://www.waveform.com/products/dualplus) (up to 8.9 dBi,
  about $210-280, sold in pairs as the DualPlus Duo).

  Any directional antenna has to be pointed at the tower, so it only helps
  if you know which tower to aim at, and the higher the gain, the more
  precisely you have to aim it. These come with mounting brackets, but you
  still need a pole or wall to fix them to so they stay aimed, and they
  have to be assembled carefully. That makes them a lot more work than the
  other options, and they may be too complicated for a first setup.
- **Skip 8x8 MIMO antennas**, such as Waveform's QuadPro Duo kit. They have
  eight antennas and eight cables, but this modem uses at most four
  antennas (4x4 MIMO), and the enclosure only has four SMA ports. You would
  be paying for four antennas you can't connect.

### Wi-Fi

A PC router usually has no Wi-Fi of its own. You don't need to buy separate
Wi-Fi equipment, because most consumer routers can run as a Wi-Fi access point
behind your main router. I use my old GL.iNet router this way, and ASUS
routers work well as access points too.

I don't recommend TP-Link routers, especially its Wi-Fi 6 (AX) models.
TP-Link sold many of them in several hardware versions (V1, V2 and so on),
each with its own firmware, and in my experience it stopped updating the
older versions quickly. When you buy one, you usually can't tell which
version you'll get, either.

An access point gets its IP address from your main router, so it can be
hard to find later when you want to log in to its settings. For ASUS
routers, ASUS's Device Discovery app finds them on your network for you.
For any brand, you can also look the address up in the main router's list
of DHCP leases.

### Ethernet switch

Most routers have only a few fast Ethernet ports. The GL.iNet Flint 2
(GL-MT6000) has two 2.5 Gb ports, one of them the WAN port by default, plus
four 1 Gb ports. While I used it as my router, I connected a 2.5 Gb switch
with 10 Gb SFP+ ports to it to get more fast ports. SFP+ ports take a small
fiber or copper module, for example for a PC with a 10 Gb network card.

This is less of a problem on GL.iNet's newer Wi-Fi 7 routers. The Flint 3
(GL-BE9300) and Flint 3e (GL-BE6500) each have five 2.5 Gb ports: one WAN,
one that can be WAN or LAN, and three LAN. You can still add a switch if
you need more 2.5 Gb ports.

I recommend 2.5 Gb Ethernet for everything wired. Many PC motherboards
from about 2020 on already have a 2.5 Gb port. The MSI MAG B550 Tomahawk,
for example, has one with a Realtek RTL8125B network chip. Most AM5
boards, and Intel boards for 12th-gen and newer CPUs, have one too. Many
budget boards still only have 1 Gb, though, like MSI's PRO A620M-E and
most H610 boards, so check the specs before you buy. Your 5G internet is
slower than 1 Gb anyway, so 2.5 Gb won't make the internet faster, but it
does speed up transfers inside your home, like between PCs or to a network
drive.

Many newer motherboards use Realtek network chips, and in my experience
their Windows drivers are less trouble. On my ASRock X570 Taichi (AM4),
which has an Intel I211AT network chip, I had strange problems with
Intel's network drivers in Windows. Installing newer Realtek drivers on
boards with Realtek chips was much easier and never crashed the computer.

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
managed version supports 802.1Q VLANs, QoS (traffic priority), spanning
tree (STP/RSTP, which stops network loops), IGMP snooping and link
aggregation. It doesn't get firmware updates as regularly as an ASUS or
GL.iNet router or a Quectel modem, but its settings and features are
already good enough for a home network.

A managed switch lets you split your network into VLANs, which are separate
virtual networks on the same switch. For example, you can put the access
point for your guest Wi-Fi on its own VLAN, so guests can't reach the rest
of your network. You can do the same for smart TVs and other smart home
devices, so if one of them is hacked, it can't reach your computers. Your
router has to support VLANs too. OpenWrt-based firmware like X-WRT does.

The main security difference between these switches and a router like a
GL.iNet or ASUS is firmware updates. The switches rarely get them, so a
security problem found later may never be fixed. For example, one Sodola
model got a security advisory (CVE-2026-27751) in 2026 because its
admin/admin login never asks to be changed. Set your own password when you
first log in, and only open the settings page from your own network.

When you're away from home, connect to your WireGuard VPN first (see
[Remote access with WireGuard](#remote-access-with-wireguard)) instead of
opening the switch to the internet. WireGuard encrypts everything between
your phone or laptop and your WireGuard server, so the trip across the
internet is protected. From the WireGuard server to the switch, it's
ordinary traffic on your home network. Be careful changing VLAN settings
over the VPN, because a mistake can cut off your own connection until you
get home.

## Cooling (optional)

The Waveshare enclosure has a heatsink with a generic blue thermal pad
between it and the modem. I replaced the pad with a better one, but the
performance didn't improve much. The RM520N is an
industrial-grade module. Quectel rates it for -30 °C to +75 °C in normal
operation, and -40 °C to +85 °C in its extended range, as long as it has a
heatsink. The heatsink and pad that come with the enclosure already keep it
within those limits at room temperature. A better pad may still help if the
modem sits somewhere hot, like a closed box, an attic, or in summer heat.

If you want to do it, these 1.0 mm pads work well:

- Thermalright Extreme Odyssey II, 14.8 W/mK, 1.0 mm
- Fehonda, 15 W/mK, 1.0 mm

1.0 mm is the usual pad thickness for M.2 SSD heatsinks, and the modem is an
M.2 card too, so pads sold for M.2 SSDs are the right kind to look for. An
85 x 45 mm sheet is enough, since the modem is only 30 x 52 mm.

1. Remove all of the old pad.
2. Draw the modem's shape on a blank sheet of printer paper. Either trace
   around the modem, or measure its length and width with a ruler and draw
   the rectangle, using the ruler as a straight edge.
3. Lay the thermal pad on top of the drawing and cut the pad along the lines
   with ordinary scissors. Keep the clear protective films on both sides of
   the pad while you cut, so it keeps its shape.
4. Peel off both films, lay the pad on the modem, and put the heatsink back
   on top. Keep the pad off the antenna connectors at the end of the modem.

Match the pad to the gap. A 1.0 mm pad fit my enclosure. A thicker pad can stop the
heatsink from sitting flat, and a thinner one may not touch the modem.

## Router firmware

You need router firmware that supports 5G modems. All of these are based on
OpenWrt.

**If you're new to 5G modems, start with a GL.iNet router and GL.iNet's
own firmware.** Its 5G modem tools are right there in the web interface:
sending AT commands, switching the usbnet mode, and checking the signal
(see [QMI or ECM mode](#qmi-or-ecm-mode), which also explains how to check
that a GL.iNet model works with a DIY modem before you buy it). X-WRT,
which I use now, doesn't include an easy way to send AT commands to the
modem or change its usbnet mode. For that, you can plug the modem into a
Windows computer and use Quectel's own software (see
[Quectel's Windows tools](#quectels-windows-tools)).

- **X-WRT** is what I use. Version 26.10 ships Quectel's own `qmi_wwan_q`
  driver, which breaks the QMI connection on that version. My package
  [qmi-guard](https://github.com/Marshall-Wagner/qmi-guard) fixes that by
  keeping the modem on the standard `qmi_wwan` driver, and checks for the
  other problems described in [Troubleshooting](#troubleshooting). Its web
  interface supports English and Chinese, and it shows up in English
  automatically if your web browser is set to English, unlike ImmortalWrt
  below. X-WRT's project website, [x-wrt.com](https://x-wrt.com/), is in
  Chinese, but your browser's translate feature works on it, and the
  builds are also listed on
  [GitHub](https://github.com/x-wrt/build-release/releases). In my
  experience, new builds show up on GitHub about 2-4 days before the
  website, but the website is better organized. It lists each router with
  the download for it, while a GitHub release is one long list of files.
  The website says X-WRT works with 5G modems. Whether a particular router
  can run one is a hardware question. On a router like a GL.iNet, check the
  USB port and power first (see [QMI or ECM mode](#qmi-or-ecm-mode)).
- **GL.iNet** routers run GL.iNet's own OpenWrt-based firmware and are easy
  for beginners. I used one to test my antenna outside. After a while,
  though, I had strange NAT problems with it. My WireGuard VPN stopped
  working from my phone on its cellular network, while it still worked fine
  from public Wi-Fi. The web servers I hosted through it kept working the
  whole time. Only the VPN was affected. Switching from WireGuard to
  OpenVPN didn't fix it either. The problem went away when I replaced the
  GL.iNet router with a PC running X-WRT. I still use the GL.iNet as a Wi-Fi
  access point behind the new router, so it didn't go to waste and I didn't
  need to buy separate Wi-Fi equipment.

  GL.iNet routers can also be flashed with other OpenWrt-based firmware. I
  tried X-WRT on my GL.iNet Flint 2 (GL-MT6000). Flashing replaces GL.iNet's
  own interface, including the modem settings and AT command box described
  in [QMI or ECM mode](#qmi-or-ecm-mode), but you can flash the original
  firmware back, as I did.
- **ImmortalWrt** is a popular OpenWrt fork with modem support. I only
  tried it briefly on my GL.iNet Flint 2. The interface was all in Chinese,
  so I quickly switched back to GL.iNet's firmware, and I don't know how
  good its modem tools are. I'd only recommend it if you're comfortable
  with the router's terminal, because its web interface is in Chinese by
  default, menus included, and it doesn't switch to English by itself. To change it, run
  `uci set luci.main.lang='en'; uci commit luci` on the router's console or
  over SSH. The setting is also in the web interface, under System > System
  > Language and Style, but you'd have to find it in Chinese.
- **ROOter** is built for cellular modems. I haven't tested it, and I
  wouldn't recommend it for now, because its newest official version is
  still based on OpenWrt 24.10, which stopped getting security updates in
  September 2026, and it hasn't moved to OpenWrt 25.12 or newer yet.
- **Stock OpenWrt** doesn't include modem drivers in its standard image. You
  can install them as packages, but that needs a working internet connection
  first, so it's harder for a first build.
- **OPNsense** and **pfSense** are popular router and firewall systems,
  and many people on YouTube recommend them, but they won't work directly
  with a 5G modem like this one. Both are based on FreeBSD, not Linux. When
  I tried OPNsense with my modem, it recognized the USB device, but it only
  has drivers for older, 4G LTE-era USB modems, not newer 5G modems like
  the RM520N (it has no QMI driver). pfSense uses the same FreeBSD drivers.
  I didn't try ECM mode with OPNsense, because I wanted the static IP on my
  own router. With the modem in ECM mode or behind a separate 5G router, you
  get double NAT and no static IP on your own router.

  Both also officially run only on 64-bit x86 (amd64) PCs, so they can't
  run on a GL.iNet router or an ARM board like a Raspberry Pi. It doesn't
  have to be a desktop, though. OPNsense's minimum is a 1 GHz dual-core CPU
  with 3 GB of RAM, so a small, low-power x86 mini PC is enough.

  Between the two, I chose OPNsense. pfSense CE wouldn't let me download it
  without creating an account on Netgate's online store and checking out a
  free order, which didn't feel right for free, open-source software,
  especially for privacy. OPNsense downloads directly from its website. OPNsense also
  supported Intel's i226 network chip, which many small firewall mini PCs
  use for their 2.5 Gb ports, before pfSense CE did. pfSense CE only got
  full support for it in version 2.7 in 2023, and both support it now. To
  use either one as your firewall anyway, see
  [Using OPNsense or pfSense as a firewall](#using-opnsense-or-pfsense-as-a-firewall).

### Using OPNsense or pfSense as a firewall

If you really want OPNsense or pfSense, put it behind the router that runs
the modem. The GL.iNet or X-WRT router keeps the modem in QMI mode and holds
the static IP, and the OPNsense or pfSense computer becomes the firewall and
main router for the rest of your network. The order is the 5G modem, then
the GL.iNet or X-WRT router, then OPNsense or pfSense, then everything else.

1. Connect the WAN port of the OPNsense or pfSense computer to a LAN port on
   the GL.iNet or X-WRT router. Don't connect any other devices to that
   router or its Wi-Fi, or they'll bypass your firewall.
2. On the front router, give the firewall's WAN port a fixed address with a
   DHCP reservation (also called a static lease).
3. Make that address the DMZ host on the front router, so it sends all
   incoming traffic to the firewall:
   - **GL.iNet:** turn on Enable DMZ under NETWORK > Port Forwarding
     (SECURITY > Port Forwarding on firmware 4.9 and newer, or
     NETWORK > Firewall on 4.5 and older), then choose the firewall's
     address.
   - **X-WRT and other OpenWrt firmware:** there's no DMZ switch, but a
     port forward does the same thing. In the standard OpenWrt menus, go to
     Network > Firewall > Port Forwards and add a rule with protocol Any,
     from the wan zone to the lan zone, with the firewall's address as the
     internal IP and no external port. Keep it as the last rule.
4. Set up port forwards and UPnP on OPNsense or pfSense, not on the front
   router.

This still gives you two layers of NAT. Because the front router sends
everything to the firewall, port forwards and UPnP on the firewall should
still work for servers and games behind it, though some consoles may
report a double NAT. The front router still faces the internet directly, so
keep its firmware updated, and don't open its web interface or SSH to the
WAN. You'll also be running two routers, and the OPNsense or pfSense PC
uses more power, which matters on a UPS (see
[Power outages](#power-outages)).

## QMI or ECM mode

Quectel modems can talk to the router over USB in several ways. You choose
one with an AT command, and the setting is saved in the modem.

| `AT+QCFG="usbnet",<mode>` | Mode | Who manages the connection | My experience |
|---|---|---|---|
| 0 | QMI (Quectel calls it RMNET) | your router | Reliable with a good antenna. Needed for a static IP on your router. |
| 1 | ECM | the modem, with its own NAT | Reliable, even with weaker antennas. |
| 2 | MBIM | your router | Odd problems, often "SIM in illegal state". |
| 3 | RNDIS | the modem, with its own NAT | Unreliable. |

- Send `AT+QCFG="usbnet"` to see the current mode.
- Send `AT+QCFG="usbnet",0` (or another number) to change it, then
  `AT+CFUN=1,1` to restart the modem.

The easiest way to do this as a beginner is with a GL.iNet router that has
a USB 3 Type-A port, such as the GL-MT3000 (Beryl AX) or GL-MT6000
(Flint 2). Plug the modem's USB enclosure into it. GL.iNet's firmware is
its own interface on top of OpenWrt, and its web interface lets you:

- switch the modem between QMI, RMNET, ECM, RNDIS and MBIM
- check the 5G or 4G LTE signal
- type AT commands to the modem, for the commands above or for band
  locking (see [T-Mobile's 5G bands](#t-mobiles-5g-bands))

**Check the model before you buy.** Only some GL.iNet routers have the
hardware for a DIY 5G modem like this one. The router needs a USB 3 Type-A
port that can run the modem. Some models have no USB port or only USB 2.0.
GL.iNet lists the routers it has validated with the RM520N-GL on its
[GL-M2 page](https://docs.gl-inet.com/router/en/4/user_guide/gl-m2/):

- **Wi-Fi 6:** GL-MT3000 (Beryl AX) and GL-MT6000 (Flint 2), both with
  MediaTek processors, plus the GL-AXT1800 (Slate AX) and GL-AX1800 (Flint)
- **Wi-Fi 7** (the "BE" in the name comes from 802.11be, the Wi-Fi 7
  standard): GL-MT3600BE (Beryl 7), GL-BE3600 (Slate 7), GL-BE10000
  (Slate 7 Pro), GL-BE9300 (Flint 3) and GL-BE6500 (Flint 3e)
- **No Wi-Fi** (wired only): GL-MT2500 (Brume 2) and GL-MT5000 (Brume 3).
  These need a separate access point for Wi-Fi (see [Wi-Fi](#wi-fi)).

The GL-M2 is GL.iNet's own M.2-to-USB board for this modem, and it has its
own DC power supply. A USB-powered enclosure like the Waveshare gets all
its power from the router's USB port instead, so a router on this list is
the right start, but not a guarantee. For any other model, search the
[GL.iNet forum](https://forum.gl-inet.com/) for that model together with
"RM520N" to see whether others have it working.

**Which one to use:**

- **QMI** if you want a static IP or anything reachable from outside (game
  hosting, a VPN or web server). Your router gets the carrier's address
  directly. It needs a good antenna. Several indoor antennas that worked in
  ECM mode kept dropping in QMI mode for me.
- **ECM** if you don't have a static IP and just want a stable connection.
  The modem runs its own router and gives your router a private address,
  which adds a second layer of NAT. Without a static IP you probably can't
  host anything from home anyway, so you lose little.

## Choosing a carrier

Coverage and speeds depend a lot on where you live, so treat this as one
location's results and test where you are.

To find out whether a carrier has any signal at your home before you sign
up, try it on a phone first. Switch the phone to that carrier (with its SIM
or eSIM) and check the signal with an app like Cellular-Z on Android, which
shows which bands you get and how strong they are.

A few years ago, Verizon and T-Mobile also offered free 7- or 15-day trials
of their 5G home internet. I don't know if they still do, but it's worth
asking, since a trial lets you test with the real equipment at home.

**5G home internet is tied to one address.** When you sign up, the carrier
asks for the street address where you'll use it. I've heard the loaned
gateways have GPS, and that if you take one traveling, for example across
the country in an RV, the carrier may cancel the service. It's meant for
the address you signed up with.

Your own modem doesn't change that. It has no GPS fix unless you connect a
GPS antenna, but the carrier always sees which towers your modem connects
to, so it still knows roughly where it is. If you want internet while
traveling, look for a plan the carrier sells for that, such as a mobile or
RV plan.

**Use a home or business internet plan, not a phone plan.** Don't put the
SIM card from a regular phone plan in the modem. Even "unlimited" phone
plans only include a limited amount of hotspot (tethering) data, often
50 GB a month or less. The carrier can tell the SIM is in a modem rather
than a phone, for example from the device's IMEI. So in a 5G modem, a phone
SIM either won't work at all, or everything you use counts against that
hotspot allowance, which a household can use up in a few days.

**On AT&T or Verizon, check the modem's IMEI first.** Both keep a whitelist
of devices allowed on their network. Before you sign up, give them your
modem's IMEI and ask them to check that it's compatible. The IMEI is printed
on the modem's label, and the AT command `AT+GSN` also shows it. Quectel's
5G modems should be on the whitelist at all the big carriers. When I gave a
Verizon store the IMEI of my RM520N, they said it was compatible. I haven't
checked with AT&T.

**Buy from the carrier itself, not a third-party reseller.** We once had
4G LTE home internet through a third-party company. It was sold as
unlimited, but it had a hidden 200-250 GB monthly limit, and the reseller
couldn't do anything when AT&T cut us off (see [Before 5G](#before-5g)).
Today the carriers sell 5G home internet themselves, so there's no reason to
go through a middle man.

My results:

- **T-Mobile** gave me the fastest speeds for the lowest price, which is why
  the rest of this guide is about T-Mobile.
- **AT&T** limits its 5G home internet to 100 Mbps or less, and it says so in
  its own paperwork. I didn't try it, for that reason and because of the
  cutoffs described in [Before 5G](#before-5g). My phone is on AT&T's
  5G service, and it often struggles to reach 15 Mbps download even when
  it shows 5G. Even right next to an AT&T cell tower, with full 5G bars, it
  only got about 17-40 Mbps. With a signal that strong, the slow speeds
  must come from AT&T's network itself.
- **Verizon** offered a faster 5G home internet plan, up to 200 Mbps, but I
  couldn't get a usable signal at my location. I tested its loaner modem,
  which has four antenna ports on the back for a 4x4 MIMO antenna, with an
  outdoor antenna for 30-60 minutes during the day. It stayed on one
  LTE band (B66), at around -88 dBm, the whole time and never found 5G.
  Speed tests over 15-30 minutes gave only 20-40 Mbps download and upload,
  and changing the DNS settings made no difference, so I didn't keep it.

### T-Mobile's 5G bands

T-Mobile mainly uses three 5G bands:

- **n71** (600 MHz) reaches the farthest but is the slowest. I got 40-70
  Mbps on it, which is still better than the 30 Mbps or less I usually get
  on AT&T, though that depends on the area and how busy the network is.
- **n41** (2.5 GHz) is the fast one, and gave me my best speeds.
- **n25** (1900 MHz) is newer for T-Mobile 5G. In my area it covers a
  slightly smaller area than n41. Its speeds are about the same as n41 in
  practice, though the upload may be slightly better.

n41 and n25 are the fast bands, and T-Mobile's own 5G home internet
gateway tries to connect to them automatically. n71 is mostly a long-range
fallback for when you can't get n41 or n25 at all.

When there's no 5G signal, the modem uses 4G LTE. All three big US
carriers use LTE bands B2 and B66. AT&T and T-Mobile also use B12, and Verizon
uses B13 instead. The modem can combine several LTE bands at once (carrier
aggregation), which makes a big difference. One or two LTE bands gave me
15-40 Mbps download, but several combined gave up to 120 Mbps (see
[Speeds I've seen](#speeds-ive-seen)).

If your modem keeps switching to a slower band, you can lock it to the
bands you want with AT commands (band locking). On a GL.iNet router you
can do this from its web interface (see [QMI or ECM mode](#qmi-or-ecm-mode)).

## T-Mobile business internet

These are the steps that worked for me in November 2026. Policies change, so
confirm with T-Mobile before you sign up.

1. **Get a business internet plan.** It was the only plan that let me use my
   own equipment, and it is the plan that offers a static IP as a paid
   add-on. A business plan doesn't include a static IP by itself.
2. **Switch from home to business internet as a sole proprietorship.** That
   option uses your Social Security number, the same as a home internet
   account, so the switch is easy.
3. **Register your modem.** Call T-Mobile and ask them to change the device
   IMEI on your business internet account to your modem's IMEI. As far as I
   know, a home internet account can't do this. This only updates the
   account. Nothing on the modem changes.
4. **Add the static IP** if you want one. It is a separate add-on that costs
   $3 a month. When you call, you first reach T-Mobile's general customer
   service for 5G home internet. Tell them you want to buy the static IP
   add-on. Because it's a paid add-on, it goes through sales, which is
   closed on Saturday and Sunday, so call on a weekday. The static IP is
   IPv4 only. When you switch to it from the shared address, you lose IPv6,
   and T-Mobile doesn't sell a static IPv6 address. Nearly everything still
   works over IPv4.
5. **Choose the nearest data center.** You'll then be forwarded to a level 2
   technician, who sets up the static IP and asks which data center it
   should be in. Level 2 technicians mostly work with business internet
   customers. Your traffic goes through that data center inside
   T-Mobile's network, much like a VPN to a remote location, so a distant one
   adds latency, which matters most for gaming.
6. **Keep the same APN.** The static IP worked with the APN I already used,
   so nothing changed on the router. The add-on also makes extra APN options
   available, such as `b2b.static`. I don't know what it changes. It might
   come with slightly higher priority on the network, but I haven't been
   able to confirm that, so I use the standard APN.

**Autopay discount.** The $5 a month autopay discount only works with a
debit card or a bank account, not a credit card, so you can't earn credit
card rewards on the bill.

## Speeds I've seen

T-Mobile's 5G home internet gets lower priority on the network than phones
(business internet may get slightly more, but I'm not sure), so speeds
depend a lot on how busy your local tower is. These are my own results at
one location, so yours may be different:

| Connection | Download | Upload | When |
|---|---|---|---|
| 4G LTE, one or two bands | 15-40 Mbps | about 15 Mbps | not recorded |
| 4G LTE, several bands combined (B66, B2, and I think B12) | up to 120 Mbps | up to 40 Mbps | not recorded |
| 5G NSA, usually band n41 | 7-340 Mbps | 7-40 Mbps | 1-3 years ago |
| 5G on band n71, SA or NSA (about the same) | 40-70 Mbps | 40-70 Mbps | any time outside the slow periods |
| 5G SA, band n41 | up to 340 Mbps | up to 40 Mbps | spring 2026 |
| 5G SA, bands n41 + n25 combined | about 120 Mbps | about 40 Mbps | late 2026 |

Until spring 2026 I still got up to 340 Mbps on 5G SA. Over the following
few months my download speed dropped to about a third, with nothing changed
on my side, no notice from T-Mobile, and the same price. The upload speed
stayed about the same. I don't know the cause yet, but it looks like a change on
the network side, such as a busier tower or lower priority for home and
business internet.

**Upload speed and live streaming.** 5G SA should give you a faster and
more stable upload speed than both 4G LTE and 5G NSA, which matters if you
want to live stream. When the connection was working well, I had 15-40 Mbps
upload most of the time, which is comfortably enough for a typical 1080p
stream. If you need more upload than that, your best options are 5G SA
with several bands combined, like the last row of the table, or fiber,
which usually uploads as fast as it downloads. Some cable companies are
also moving to newer DOCSIS versions with faster upload, but DOCSIS 3.0
cable stays around 40 Mbps (see below).

**Expect slow periods at night.** In fall 2025 and spring 2026, on some
nights, my speed dropped to around 2 Mbps, sometimes under 1 Mbps, then
went back to normal on its own. It wasn't every night, and it didn't follow
a schedule. It happened at random, sometime between the evening and the
early morning. It usually affects every band, 4G LTE and 5G alike, so
switching to another band usually doesn't help. The latency was even worse
for gaming: at least 250 ms to a nearby server, so on those nights online
games were unplayable. During the day it was fine: 27-40 ms to nearby
servers in speed tests and with `ping`, and 27-70 ms to game servers
around the US. Evenings are when the most people use the network, and
carriers often do maintenance overnight, so either could explain it. Run
your speed tests at different times of day before you decide what your
connection can do.

**Latency compared with cable.** For comparison, from what I've seen,
DOCSIS 3.0 cable internet gets up to about 1 Gbps download and 40 Mbps
upload, with 30-40 ms of latency in speed tests and in games. So when the
tower isn't slowed down, 5G home internet's latency is about as good as
cable's, and fine for gaming. Starlink's latency is OK for gaming too.

## Static IP, CGNAT and gaming

Many 5G plans use carrier-grade NAT (CGNAT). Customers share public
addresses, and your router only gets a private one. That is fine for browsing
and streaming, but nothing on the internet can start a connection to you.

That breaks two things:

- **Hosting anything at home**, like a VPN or web server. That needs a public
  address on your router: a static IP, or a changing public address kept up
  to date with DDNS. Behind CGNAT you have neither. If you only need to
  reach your own devices from outside, ZeroTier works without a public
  address (see [Remote access with WireGuard](#remote-access-with-wireguard)).
- **Peer-to-peer games**, which connect players directly to each other, such
  as Nintendo Switch games, GTA V Online, and Forza Horizon 4 and newer Forza
  games. Behind CGNAT or a second layer of NAT they often fail to join or
  host sessions.

Your console won't say "CGNAT". The connection test in its network settings
shows a NAT type instead, and each console names them differently:

| Console | Works with most games | Can fail to connect with other players |
|---|---|---|
| Nintendo Switch | NAT Type A or B | NAT Type C or D |
| PlayStation (PS3 and newer) | NAT Type 1 or 2 | NAT Type 3 |
| Xbox | Open | Moderate or Strict |

**If you can get a static IP, it is worth the extra fee.** On T-Mobile
business internet it's $3 a month. With the modem in QMI mode, your router
holds that address, so UPnP or port forwarding on the router can open the
ports your games and servers need. Run the console's
connection test again afterward. It should now show a NAT type from the
middle column.

A static IP only fixes the NAT problems. It doesn't help with the speed or
the slow periods at night described in [Speeds I've seen](#speeds-ive-seen).

## Remote access with WireGuard

With a static IP you can reach your home network from anywhere. I run a
WireGuard VPN server on a separate machine on my network, not on the router
itself.

If you have a GL.iNet router, you can run the server there instead.
GL.iNet's firmware has a WireGuard server built in, under VPN > WireGuard
Server (or the VPN Dashboard on firmware 4.7 and older).

I prefer WireGuard to OpenVPN. WireGuard is built into the Linux kernel, so
there's nothing extra to install. For good performance, OpenVPN needed an
extra kernel module, DCO (data channel offload). I uninstalled OpenVPN, and
WireGuard gave me the same experience without any add-ons. GL.iNet's own
numbers show the same difference. It rates the Flint 2 at up to 900 Mbps
over WireGuard, but only about 190 Mbps over OpenVPN without DCO.

To set it up:

1. Set up a WireGuard server, either on a GL.iNet router itself or on any
   machine on your network.
2. If the server is on a separate machine, forward the WireGuard port (UDP)
   to that machine in the router's firewall settings.
3. Test it from outside your network, for example from a phone on cellular
   data with Wi-Fi turned off.

Never make router or modem changes that take the WAN down while you are
connected over this VPN. The VPN goes down with the WAN, and you lose access
until you get home. Do those changes from your home network or the router's
console.

**Without a static IP.** A WireGuard server needs a public address, so it
won't work behind CGNAT. ZeroTier works without one. You install it on
your phone or laptop and on a device at home (or the GL.iNet router), and
they join the same ZeroTier network. ZeroTier connects them directly when it
can. When it can't, for example behind CGNAT, it sends the traffic through
its own relay servers instead, which still works but is slower and adds
latency. GL.iNet's firmware has ZeroTier built in, under APPLICATIONS >
ZeroTier. It also has Tailscale, a similar service built on WireGuard, as
a separate app under APPLICATIONS > Tailscale. GL.iNet recommends not
running either one together with its own WireGuard or OpenVPN client.
ZeroTier only gives you and your own devices a way in. It doesn't make
servers or peer-to-peer games reachable from the internet, so it doesn't
replace a static IP for those.

For the most security and privacy, I still recommend a static IP and your
own WireGuard server. With ZeroTier or Tailscale, your traffic stays
encrypted, but you depend on the company's servers to find your devices
and, behind CGNAT, to carry the traffic. I tried ZeroTier once. It reached
the devices on my home network, but while it was on, I couldn't reach
anything on the internet. That was probably a problem with how I had it
set up.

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
[Power outages](#power-outages)). For the same reason, the GL.iNet router
can run AdGuard Home itself just fine, since it has a similar ARM
processor.

Use Linux on that computer. AdGuard Home also has a Windows version, but
in my experience it had a lot of strange issues. It also needs a board that
runs a full operating system. Microcontroller boards, like most STM32 or
ESP32 boards, can't run AdGuard Home at all.

If a website or app stops working after you add a blocklist, look for a
blocked domain in AdGuard Home's query log and allow it.

## Power outages

A UPS (uninterruptible power supply, a battery backup) keeps your internet
running during a power outage. Plug the router and everything your internet
depends on into it: the router (the modem gets its power from the router
over USB), the Wi-Fi access point, and the computer running AdGuard Home if
you use one. That gives you about 15-60 minutes of internet, depending on
the size of the UPS and how much power your equipment uses. A PC router
uses more power than a small router like a GL.iNet.

As long as the cell tower still has power, 5G home internet keeps working
through the outage on the UPS.

## Troubleshooting

- **The WAN keeps going down and coming back up on X-WRT 26.10**, and the
  system log mentions `raw_ip`: the modem is on Quectel's `qmi_wwan_q`
  driver. Install [qmi-guard](https://github.com/Marshall-Wagner/qmi-guard).
- **The WAN connects and drops a second later**: ModemManager may be fighting
  the router's own QMI connection. If no interface uses it, turn it off:
  ```
  /etc/init.d/modemmanager stop
  /etc/init.d/modemmanager disable
  ```
  The [qmi-guard README](https://github.com/Marshall-Wagner/qmi-guard#modemmanager)
  explains how to spot this in the log.
- **"SIM in illegal state" in MBIM mode**: I never solved this in MBIM mode
  and switched to QMI. ModemManager was running on my router at the time, so
  it may have been the cause, but I haven't retested.
- **The VPN works from public Wi-Fi but not from your phone's cellular
  network**: I had this with a GL.iNet router. My web servers kept working,
  so the router's port forwarding itself was fine. The problem depended on
  which network the phone connected from, and it went away when I replaced
  that router with a PC running X-WRT. If changing routers isn't an option,
  try lowering the MTU in the phone's WireGuard settings (for example to
  1280), because cellular networks often allow smaller packets than Wi-Fi.
- **Drops in QMI mode but not in ECM mode**: try a better antenna, or move
  the antenna to a spot with a stronger signal.
- **To see what the router is doing**, read its system log with `logread`,
  or `logread -f` to watch it live.

### Quectel's Windows tools

Quectel makes Windows software for its modems. You can use it to update
the modem's firmware, and it's also a way out if something goes badly
wrong, for example if the router can't talk to the modem anymore. Because
the modem is in a USB enclosure, you can unplug it from the router and plug
it into a Windows PC. The software includes:

- **Quectel's Windows USB driver**, so Windows recognizes the modem
- **QNavigator**, which sends AT commands and shows the modem's status and
  signal for diagnostics
- **QCOM**, a simple terminal for typing AT commands
- **QFlash**, which flashes new firmware to the modem

They're all on Quectel's
[Download Zone](https://www.quectel.com/download-zone/), which asks you to
sign in with a Quectel account. The firmware itself isn't posted there. To
get it, ask in the 5G Module section of the
[Quectel forums](https://forums.quectel.com/), and Quectel's support staff
send it to you by email. Tell them your current firmware version, which the
AT command `AT+QGMR` shows, and check that what they send is for your exact
model. Firmware for the RM520N-GLAA has a name that starts with
`RM520NGLAA`. Some people have posted copies of Quectel's firmware on
GitHub, but those are unofficial, so you can't be sure the files are
genuine and unchanged. It's safer to get the firmware from Quectel.

I've flashed new firmware to my Quectel modems myself, using QFlash from
Quectel's Download Zone. It's worth checking for a newer version now and
then. The RM520N-GLAA still gets firmware updates, and Quectel sent out
several new versions in 2026. Qualcomm's monthly security bulletins also
kept listing security problems in the Snapdragon X62 chip it's built on,
so a newer version can fix security issues as well as add features. While
QFlash runs, keep the computer on its charger and don't unplug the modem,
because an interrupted flash can leave the modem unusable.

## License

Copyright (c) 2026 Marshall Wagner

This guide is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Creative Commons
Attribution 4.0 International). You can share and adapt it, including for
commercial use, as long as you credit me, link to the license, and say if
you changed anything. The full license text is in the `LICENSE` file.
