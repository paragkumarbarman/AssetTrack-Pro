# AssetTrack v2.6.2 — Windows & Android Endpoint Inventory, Dual-MikroTik Multi-Network Control, Cleaner & Remote Desktop Suite

**Developer:** PARAG KUMAR BARMAN  
**Website:** https://barman-it-solutions.vercel.app/

---

## Included Installables (v2.6.2 — Full English Edition)
- **Admin_Software/AssetTrack-Admin-Setup.exe** — Standard Next -> Next -> Install Windows Setup Wizard for Admin Console (Recommended, Windows 10 & 11).
- **Admin_Software/AssetTrack-Admin.exe** — Standalone Portable Windows Admin Command Center (Windows 10 & 11).
- **User_Software/AssetTrack-User-Setup.exe** — Standard Next -> Next -> Install Windows Setup Wizard for User Agent (Recommended, Windows 10 & 11).
- **User_Software/AssetTrack-User.exe** — Standalone Portable Windows User Endpoint Agent (Windows 10 & 11).
- **Android_Admin_App/AssetTrack-Admin.apk** — Android Admin App (Android 1.0 up to Current; Local Wi-Fi + Multi-Subnet LAN + Encrypted Online Cloud).

---

## How the Software Works

### 1. User PC Installation (`AssetTrack-User-Setup.exe` / `AssetTrack-User.exe`)
1. Run `AssetTrack-User-Setup.exe` (Next -> Next -> Install) on each Windows 10 / 11 User PC. Setup installs cleanly into Program Files, creates Desktop/Start Menu shortcuts, configures Windows Auto-Start, opens Windows Firewall rules safely, and automatically closes any older duplicate copy.
2. In **Overview & IP Lock**, enter your Admin IP (e.g., `192.168.80.254`), or click **Allow MikroTik / All LANs**, or **Auto LAN**.
3. Even across **two separate MikroTik routers or separate LAN/Wi-Fi subnets behind NAT**, as long as the User PC can send heartbeats to Admin, **Clean Temp/%Temp%/Prefetch**, **Remote Desktop (Live)**, and **10s Safe Restart** work automatically over the encrypted LAN Reverse Tunnel.
4. Click **Grant All Permissions (Firewall + Startup)**, click **Save & Sync Live**, and **Run in Tray**.

### 2. Windows Admin Command Center (`AssetTrack-Admin-Setup.exe` / `AssetTrack-Admin.exe`)
1. Install with `AssetTrack-Admin-Setup.exe` (default login: `admin` / `admin`, Vault PIN: `1234` — change inside Local Vault & Backups).
2. **Dual-MikroTik & Multi-Network Full Control:** Connect to your MikroTik RouterOS (`8728`/`8729` API or `80`/`443` v7 REST) or add extra subnet CIDRs under **Add IP, MikroTik & Cloud**. Admin automatically probes all local network adapters of dual-NIC PCs and falls back cleanly to the encrypted **LAN Reverse Tunnel (`LAN-TUNNEL`)** across NAT routers for **Remote Desktop (Live)**, **Clean `Temp`/`%Temp%`/`Prefetch`**, and **10s Safe Remote Restart**.
3. **Hardware-Identity Merging:** Matches physical PCs by Serial Number, MAC Address, and Device Name across IP changes so devices never duplicate and all asset records/logs stay intact.
4. **Reports, Backups & Online Updates:** Export 3-Sheet Excel (`.xlsx`) / Print PDF, create Local Vault backups, and check **Online Update** (handles cloud cold-start wakeup automatically and verifies SHA-256 replacement).

### 3. Android Admin App (`AssetTrack-Admin.apk` — Wi-Fi, Multi-Subnet & Online Cloud)
1. Install `AssetTrack-Admin.apk` on your Android device (Default login: `admin` / `admin`).
2. Use **Auto-Scan Wi-Fi** (with optional extra subnets) or **Encrypted Online Cloud (E2EE)** with your Cloud Org ID + E2EE Key to view A-to-Z specs, clean **Temp / %Temp% / Prefetch**, trigger **10s Safe Restart**, and control **Live Remote Desktop**.

---

**Developed by:** **PARAG KUMAR BARMAN**  
**Website:** https://barman-it-solutions.vercel.app/