# AssetTrack v2.5.0 — Windows & Android Endpoint Inventory, Cleaner & Remote Desktop Suite

**Developer:** PARAG KUMAR BARMAN  
**Website:** https://barman-it-solutions.vercel.app/

---

## Included Installables (2.5.0)
- **Admin_Software/AssetTrack-Admin.exe** — Windows Admin Command Center (Windows 10 & Windows 11).
- **User_Software/AssetTrack-User.exe** — Windows User Endpoint Agent (Windows 10 & Windows 11).
- **Android_Admin_App/AssetTrack-Admin.apk** — Android Admin App (Android 1.0 up to Current; Local Wi-Fi + Encrypted Online Cloud).

---

## How the Software Works

### 1. User PC Setup (AssetTrack-User.exe)
1. Run AssetTrack-User.exe on each Windows 10 / 11 User PC. (Launching or updating to a newer version automatically closes any older running copy cleanly so only one instance runs.)
2. In **Overview & IP Lock**, enter the **Allowed Admin IP(s)** — or click **Auto-Allow LAN (DHCP)** on DHCP networks.
3. Toggle user permissions (Allow Restart PC, Allow Remote Desktop, Allow Clean Temp/%Temp%/Prefetch).
4. Click **Grant All Permissions (Firewall + Startup)**, then click **Save & Sync Live** and **Hide to Tray**.

### 2. Windows Admin Command Center (AssetTrack-Admin.exe)
1. Run AssetTrack-Admin.exe (dmin / dmin, Vault PIN 1234 — change inside Local Vault).
2. **Automatic DHCP & Hardware-Identity Merging:** Automatically discovers DHCP User PCs across LAN subnets. If a User PC changes its IP address (DHCP/Wi-Fi/LAN/Cloud), Admin matches the physical hardware (Serial Number, MAC Address, Device Name) so the device is **never duplicated** and all saved Asset fields & historical logs stay intact on that single PC record.
3. Click any PC in **Devices Fleet** for **A-to-Z Specs**, **Remote Desktop (Live)** mouse/keyboard control, **Clean Temp/%Temp%/Prefetch**, **10s Safe Remote Restart**, **User Active Apps & Saved Logs**, **3-Sheet Excel (.xlsx) / Print PDF**, and **Local Vault Backups**.

### 3. Android Admin App (AssetTrack-Admin.apk — Wi-Fi & Online Cloud)
1. Install AssetTrack-Admin.apk on your Android device (Default login: dmin / dmin).
2. Use **Auto-Scan Wi-Fi** on local LAN/Wi-Fi or enable **Encrypted Online Cloud (E2EE)** with your **Cloud Org ID** + **Cloud E2EE Key** to access PCs from anywhere (automatic deduplication prevents duplicate entries across LAN & Cloud).
3. Inspect full A-to-Z details, clean **Temp / %Temp% / Prefetch**, trigger **10s Safe Restart**, and control **Live Remote Desktop**.

---

**Developed by:** **PARAG KUMAR BARMAN**  
**Website:** https://barman-it-solutions.vercel.app/