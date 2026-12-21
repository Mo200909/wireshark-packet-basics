# wireshark-packet-basics

> **TL;DR**
> A short packet-capture lab: capture one web request in Wireshark, then read the **DNS lookup** and the **TCP handshake** that every connection starts with. Done on a Kali VM.

**Goal:** be able to spot a normal DNS resolution and a normal TCP handshake in a capture, so abnormal ones stand out.

**Screenshots:** see [`WireShark-Lab.pdf`](WireShark-Lab.pdf) — Wireshark launch + capture (p.1), the `curl` (p.2), the TCP handshake (p.2–3), the DNS query/response (p.4).

---

## What I did

1. Started a capture on `eth0` in Wireshark.
2. Generated clean traffic with one command: `curl https://example.com`.
3. Filtered the capture to isolate the two things every web request starts with:
   - the DNS lookup (`dns`)
   - the TCP handshake (`tcp.flags.syn==1`)

Using `curl` instead of a browser keeps the capture small — no background tabs or telemetry.

---

## 1. DNS lookup

- Packet 14 — Kali (`10.0.2.15`) asks the DNS server (`10.0.2.3`) for `example.com`'s **A record** (its IPv4 address).
- Packet 17 — the server replies: `example.com A 172.66.147.243`.
- (Packets 13/15 are the same thing for IPv6 — the **AAAA** record.)

**In plain terms:** the computer turns a domain name into an IP address before it can connect.

**Why a SOC analyst cares:** unusual DNS — odd domains, very high query volume, or long random subdomains — can be a sign of malware calling home (C2) or data being smuggled out over DNS.

---

## 2. TCP handshake

Filtered with `tcp.flags.syn==1`:
- **SYN** — Kali → `172.66.147.243:443`: "can we connect?"
- **SYN, ACK** — server → Kali: "yes, and can we?"
- **ACK** — Kali → server: "yes" (hidden by this filter, because a pure ACK has SYN=0).

**In plain terms:** the three-step "can you hear me / yes, can you / yes" that opens every TCP connection. ACK is the confirmation reply.

**Why a SOC analyst cares:** a flood of SYNs with no matching ACK is a **SYN flood** (denial of service) or a **port scan** — the attacker never finishes the handshake.

---

## The two together

The DNS response gave `172.66.147.243` — the **same IP** the TCP handshake then connected to. So the capture shows the full chain: **resolve the name → open the connection**.

---

## Tools

Wireshark 4.6 on Kali Linux (VirtualBox). Capture interface `eth0`. Traffic generated with `curl`.

## Files

| File | What it is |
|---|---|
| `WireShark-Lab.pdf` | all capture screenshots (DNS + TCP handshake) |
