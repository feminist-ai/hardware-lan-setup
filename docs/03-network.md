# 03 - Network: wire the party LAN

A party LAN is a small, private network: a switch in the middle, machines on the ends. That's it. The goals are:

1. **Fast local file transfer** (models are multi-GB; gigabit is usable, 10G gives you much faster connections).
2. **Everyone can reach the shared server(s)** and each other.
3. **The party stays separate from the internet** by default (simpler + safer).

## Topology

```
                 (internet) — optional, off by default
                      |
              +-------+-------+
              |    SWITCH     |   24-port, 10G (or 8-port gigabit)
              +---------------+
              |      |        |
         ai-01    ai-02    laptops 1..N
        (host)   (host)    (USB to Ethernet adapters)
```

One cable per machine, from the machine's Network connection (or USB-Ethernet adapter) to a switch port. No Wi-Fi needed.

## What we brought

| Component | What we chose | Price (EUR) |
| --- | --- | --- |
| Switch | MikroTik CRS328-24P-4S+ (24-port 10G PoE, rackmount) | 400.19 |
| USB-to-Ethernet adapters | TP-Link UE300C gigabit, ×10 | 180.70 |
| **Total** | | **€ 580.89** |

**Why that switch:** 24 ports, 10G, and rackmount, easy to transport, built for fast inference and a lot of machines.
**Cheaper is fine:** if you're connecting one server and a few laptops, any 8-port gigabit switch works.

**Adapters:** many laptops have no Ethernet port, so attendees need a USB-to-Ethernet adapter. Buy as many as you have extra ports (leave a few for the servers). Match the adapter's USB type to the laptop (USB-A vs. USB-C), so a USB-C laptop (many laptops today and all Macbooks) needs a C-type adapter (or a dongle).

> 📝 **What happened to us:** we bought the switch and the ten adapters from MediaMarkt and OMG.de. If you want a smaller switch with less capability, that'll do fine, especially if you're only connecting one server.

## Wiring plan

| From | To | Cable | Notes |
| --- | --- | --- | --- |
| Each host machine | Switch | long enough to reach | measure the room first |
| Each laptop | Switch (or a small desktop switch) | 3-10 m | one per attendee or port (pair programming is encouraged!) |
| Host to uplink port | (internet, if wanted) | 1 | **leave unplugged by default because it might interrupt the host network** |

- Label the cables at both ends (masking tape + a pen beats everything).
- Count: ports needed = hosts + laptops (but okay to have fewer ports and encourage people to work together on one laptop).
- For a venue, measure cable runs before you go, or to contact the host space if they have some they can lend for the party. Having "long enough" cables is the most common party-day regret.

## IP addressing

Keep it boring and predictable:

- Subnet: **10.0.0.0/24**
- Host machines: static IPs, `10.0.0.10` to `10.0.0.19`
- Laptops: whatever the switch's DHCP gives out (or static, if you prefer)
- Names: `ai-01`, `ai-02`, … `ai-10`.  Enable mDNS/Avahi on the hosts so `ai-01.local` resolves without any configuration

Attendees should be able to reach everything with:

```bash
ping ai-01            # or ping 10.0.0.10
```

## Internet: off by default

A party LAN with **no uplink to the internet** is simpler, safer, and perfectly usable. Models and data live on the shared server, and that's the whole point of a local AI party.

If you do want internet access for the venue (lookups, docs), plug exactly one uplink cable into the internet router and treat it as a shared courtesy, not something the party depends on.

## Testing (before the doors open)

1. `ping` between your laptop and the server(s). All should respond.
2. Transfer a ~1 GB file between two machines (e.g. `scp` or a SMB share) and check the real throughput:
   - gigabit link ≈ 100+ MB/s
   - 10G link ≈ 1 GB/s
3. Open the file server and the inference endpoint from a laptop (see [04 - Software](04-software.md) and [05 - Attendees](05-attendees.md)).

## Venue logistics

- **Power:** each server draws 100–300 W typically and more under load; a 1200 W PSU peaks well above that. Ask the venue about circuit capacity, use proper power strips (no daisy-chaining), and consider a UPS for the host machine if outages would kill a training run (only for advanced training setups, so uncommon).
- **Space and seating:** plan a spot per 2 attendees (laptop + chair + cable reach), plus a home base for the hosts.
- **Wi-Fi (optional):** fine for light use; point it at the same 10.0.0.0/24 if you run an AP, or keep it on a separate network (usually better for hosts and location needs to not compete with their Wi-Fi channels).
- **Heat and noise:** GPU machines get loud and warm under load, so keep airflow around the servers. Usually people also want to check out how they work so a walking area around them is a good idea.

---

Back to [02 - Build](02-building.md)  or Forward to: [04 - Software](04-software.md)
