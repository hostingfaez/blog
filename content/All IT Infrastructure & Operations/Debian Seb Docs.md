Seb is the name for this computer for this documentation. The ISO is the standard version.

Download : https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/

[[Chapter Z7 Debian Version]] ; Several versions that you can download.

> Note: This is headless version and that means there are no desktop environment inside the installer. if you are a beginner please go to [[Debian Docs]] since it has a desktop environment (GUI) . You can download using the network installer iso / live iso.


[[Chapter 1 Why Debian Headless?]] 

---

Chapter 2 Post-Installation Configurations
- [[Chapter 2.1 Paritioning]]
	- [[Chapter 2.1.1 1TB Partitioning]]
- [[Chapter 2.2 Console Blank]]
- [[Chapter 2.3 Memory Management (ZFS Mirror)]] 
- [[Chapter 2.4 Cannot Clear]] ; 'xterm-kitty': unknown terminal type
- [[Chapter 2.5 Remove Unnecessary Packages]] ; Kalau install guna live ISO.
- [[Chapter 2.6 Setup Bridge]] ; for those who want to setup VM and it acts as another physical device (for server hosting).
- [[Chapter 2.7 Save System Config Files]] ; If SSD OS cannot boot.
- [[Chapter 2.8 Bridge Rampas NIC Physical Server]]
- [[Chapter 2.9 Memory Management (ZFS->Backup Drive using Cron)]]

---

Chapter 3 Apps Installation & Configurations

- [[Chapter 3.1 CasaOS]] ;
	- [[Chapter 3.1.1 Cockpit]] (9090); ZFS Management 
	- [[Chapter 3.1.2 Jellyfin]] ; Stream and play the movies that have downloaded. 
	- Chapter 3.1.3 Cloudflared ; tunneling daemon by Cloudflare that safely exposes your web servers into the internet.
	- [[Chapter 3.1.4 Navidrome]] ; Music hosting 
	- [[Chapter 3.1.5 Calibre Web]] ; Book hosting
	- [[Chapter 3.1.6 Radarr]] ; Manages your movie library. 
	- [[Chapter 3.1.7 Sonarr]] ; Manages your TV library. 
	- [[Chapter 3.1.8 Prowlarr]]; Manages torrent sites.
- [[Chapter 3.2 Samba]] ; File sharing protocol
- [[Chapter 3.3 Flare Solverr]] ; Bypass indexer that use Cloudflare DDOS Protection
- [[Chapter 3.4 Tailscale]] ; VPN
- [[Chapter 3.5 qBitTorrent]] ; Download files using torrent links.
- [[Chapter 3.6 UPS]] 
- [[Chapter 3.7 Fail2Ban]] ; An intrusion prevention software framework.
- [[Chapter 3.8 SMTP Relay]]
- [[Chapter 3.9 Rsync]] ; Backup your data from your server to another storage.
- [[Chapter 3.10 Curl]] ; Download stuffs in the Internet without GUI
- [[Chapter 3.11 Cloudflared]] ; A service that lets you connect your web apps, APIs, or other servers to Cloudflare without using a publicly routable IP address.
- Chapter 3.12 Caddy ; Reverse proxy
- [[Chapter 3.13 GNS3 On Remote Server]]
- [[Chapter 3.5 x11vnc]] ; Access to server GUI remotely


---

Chapter 4 Automation

- [[Chapter 4.1 Ansible]] ; An agentless automation tool that you install on a single host (referred to as the control node).
	- [[Chapter 4.1.1 Automate Infrastructure Management]] ; Don't have to configure managed and control node.
	- [[Chapter 4.1.2 Automate Infrastructure Management From Control Node]]
- Chapter 4.2 Seb ; https://github.com/FaezBun/seb/
- [[Chapter 4.3 Telegram Bot Additional Features]]


