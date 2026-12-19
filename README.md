# AssetTrack v2.6.0 — Windows & Android Endpoint Inventory, MikroTik Multi-Subnet, Cleaner & Remote Desktop Suite

**Developer:** PARAG KUMAR BARMAN  
**Website:** https://barman-it-solutions.vercel.app/

---

## Included Installables (v2.6.0)
- **Admin_Software/AssetTrack-Admin-Setup.exe** — Standard Next -> Next -> Install Windows Setup Wizard for Admin Console (Recommended, Windows 10 & 11).
- **Admin_Software/AssetTrack-Admin.exe** — Standalone Portable Windows Admin Command Center (Windows 10 & 11).
- **User_Software/AssetTrack-User-Setup.exe** — Standard Next -> Next -> Install Windows Setup Wizard for User Agent (Recommended, Windows 10 & 11).
- **User_Software/AssetTrack-User.exe** — Standalone Portable Windows User Endpoint Agent (Windows 10 & 11).
- **Android_Admin_App/AssetTrack-Admin.apk** — Android Admin App (Android 1.0 up to Current; Local Wi-Fi + Multi-Subnet LAN + Encrypted Online Cloud).

---

## How the Software Works

### 1. User PC Installation (`AssetTrack-User-Setup.exe` / `AssetTrack-User.exe`)
1. Run `AssetTrack-User-Setup.exe` (Next -> Next -> Install) on each Windows 10 / 11 User PC. Setup installs cleanly into Program Files, creates Desktop/Start Menu shortcuts, configures Windows Auto-Start, opens Windows Firewall safely for LAN/MikroTik subnets, and closes any older duplicate instance automatically.
2. In **Overview & IP Lock**, click **Allow MikroTik / All LANs** if your company uses MikroTik RouterOS across multiple router ports/VLANs (`192.168.x`, `10.x`, `172.16-31.x` allowed; public Internet stays blocked), or **Auto-Allow LAN (DHCP)**, or enter a specific Admin IP.
3. Toggle permissions (**Allow Restart PC**, **Allow Remote Desktop**, **Allow Clean Temp/%Temp%/Prefetch**), click **Grant All Permissions**, click **Save & Sync Live**, and **Hide to Tray**.

### 2. Windows Admin Command Center (`AssetTrack-Admin-Setup.exe` / `AssetTrack-Admin.exe`)
1. Install with `AssetTrack-Admin-Setup.exe` (default login: `admin` / `admin`, Vault PIN: `1234` — change inside Local Vault).
2. **MikroTik RouterOS Multi-Subnet & Cross-Port Control:** In **Network -> MikroTik RouterOS & Multi-Subnet LAN**, connect Admin directly to your MikroTik RouterOS (`8728`/`8729` API or `80`/`443` v7 REST) or list extra subnet CIDRs (`192.168.20.0/24, 10.10.0.0/16`). Admin automatically discovers, pings (**Ping & Check Port**), views **A-to-Z Specs**, takes **Remote Desktop (Live)**, runs **Clean Temp/%Temp%/Prefetch**, and triggers **10s Safe Remote Restart** across different MikroTik ports seamlessly.
3. **Hardware-Identity Merging:** Automatically matches physical PCs by Serial Number, MAC Address, and Device Name when IPs change so devices never duplicate and all custom asset fields/logs remain preserved.
4. **Reports, Backups & Online Updates:** Export 3-Sheet Excel (`.xlsx`) / Print PDF, take Local Vault backups, and check **Online Update** (automatically waits for cloud server wakeup and verifies SHA-256 replacement to the newest version).

### 3. Android Admin App (`AssetTrack-Admin.apk` — Wi-Fi, Multi-Subnet & Online Cloud)
1. Install `AssetTrack-Admin.apk` on your Android device (Default login: `admin` / `admin`).
2. Configure optional **Extra Subnets** in Settings alongside **Auto-Scan Wi-Fi** or **Encrypted Online Cloud (E2EE)** using your Cloud Org ID + E2EE Key.
3. Inspect A-to-Z details, clean **Temp / %Temp% / Prefetch**, trigger **10s Safe Restart**, and control **Live Remote Desktop**.

---

**Developed by:** **PARAG KUMAR BARMAN**  
**Website:** https://barman-it-solutions.vercel.app/
