# 🏘️ Mtaa-Net: Linux Networking Services Lab (DHCP, DNS & FTP)
A hands-on, end-to-end Linux networking lab built from scratch on **Kali Linux** using isolated **Linux Network Namespaces (`ip netns`)** and virtual Ethernet pairs (`veth`).

## 🎯 What This Project Demonstrates
- **DHCP (`dnsmasq`)**: Automatic IPv4 address assignment via the **D.O.R.A.** handshake (Discover, Offer, Request, Acknowledge) + DHCP Option 6 (DNS Server).
- **DNS (`dnsmasq`)**: Custom local domain resolution (`files.mtaa.local`, `hq.mtaa.local`, `kibandaski.mtaa.local`) using IPv4 **A Records** on Port 53.
- **FTP (`vsftpd`)**: Authenticated file upload (`put`) and download (`get`) over Port 21 (Control) and Port 20 (Data), plus security analysis of plaintext FTP vs. SFTP/FTPS.

## 🗺️ Architecture
```text
[Main House: Kali Server (192.168.50.1)]
   ├── DHCP Server (dnsmasq, UDP 67)  --> Hands out 192.168.50.10–50 + Option 6 DNS
   ├── DNS Server  (dnsmasq, UDP 53)  --> Resolves *.mtaa.local -> 192.168.50.1
   └── FTP Server  (vsftpd,  TCP 21/20) --> Authenticated file transfer (mtaauser)
          │
     (veth-srv <==== virtual cable ====> veth-cli)
          │
[Servant Quarter: tenant1 Namespace (192.168.50.42 via DHCP)]
  └── Runs dhclient -> pings files.mtaa.local -> uploads/downloads via FTP

  
