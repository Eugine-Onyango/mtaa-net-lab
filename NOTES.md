# 🏘️ Mtaa-Net Networking Lab — My Study Notes
## Sprint 0: Lab Setup
- Built my project folder `mtaa-net-lab` on Kali Linux.
cat << 'EOF' >> NOTES.md

## Sprint 1: DHCP (The Estate Caretaker)
- **What it does:** Automatically hands out IP addresses ("house numbers") to devices joining a network for a set time (**Lease**).
- **Dual Analogy:** Hotel Receptionist handing out room keys / Estate Caretaker assigning a house in Roysambu so two tenants don't fight over the same house.
- **D.O.R.A. Handshake:**
  1. **Discover:** Tenant shouts to everyone (*Broadcast* on UDP port 67) looking for a DHCP server.
  2. **Offer:** Caretaker offers an available IP (e.g., `192.168.50.42`).
  3. **Request:** Tenant accepts the offered IP.
  4. **Acknowledge:** Caretaker confirms, sets the lease time (`1h`), and records it in `mtaa-leases.txt`.
- **Real-World Troubleshooting Win:** `ufw` firewall blocked UDP port 67 until we allowed traffic on `veth-srv` (`sudo ufw allow in on veth-srv`).
EOF
- **What it does:** Translates human-friendly domain names (like `files.mtaa.local`) into computer-friendly IP addresses (`192.168.50.1`).
- **Dual Analogy:** Phone Contacts App / Saving your boda guy as "Brayo Boda" instead of cramming `0722-489-102`.
- **Key Concepts:**
  - **A Record:** Maps a domain name to an IPv4 address. (`AAAA` is for IPv6!)
  - **Port 53:** The official counter window where DNS servers listen for lookups.
- **Tools Tested:** `dig` and `nslookup` from `tenant1` against our `dnsmasq` DNS server at `192.168.50.1`.
