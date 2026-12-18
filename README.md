# AssetTrack v2.3.0 — Windows & Android Endpoint Inventory, Cleaner & Remote Desktop Suite

**Developer:** PARAG KUMAR BARMAN  
**Website:** https://barman-it-solutions.vercel.app/

---

## Included Installables (2.3.0)
- **Admin_Software/AssetTrack-Admin.exe** — Windows Admin Command Center (Windows 10 & Windows 11).
- **User_Software/AssetTrack-User.exe** — Windows User Endpoint Agent (Windows 10 & Windows 11).
- **Android_Admin_App/AssetTrack-Admin.apk** — Android Admin App (Supports Android 1.0 up to Current Android Versions; Local Wi-Fi + Online Cloud E2EE).

---

## How the Software Works

### 1. User PC Setup (AssetTrack-User.exe)
1. Run AssetTrack-User.exe on each Windows 10 / 11 User PC.
2. In **Overview & IP Lock**, enter the **Allowed Admin IP(s)** — or click **Auto-Allow LAN (DHCP)** on DHCP Wi-Fi/LAN networks — so only trusted Admin PCs & Android devices can view live details or manage the PC.
3. Toggle permissions anytime:
   - **Allow Authorized Admin to Restart PC**
   - **Allow Remote Desktop (LAN & Cloud)**
   - **Allow Admin to Clean Temp/%Temp%/Prefetch**
4. Click **Grant All Permissions (Firewall + Startup)**, then click **Save & Sync Live** and **Hide to Tray**.

### 2. Windows Admin Command Center (AssetTrack-Admin.exe)
1. Run AssetTrack-Admin.exe on the Admin PC (dmin / dmin, Vault PIN 1234 — change inside Local Vault).
2. **Automatic DHCP Auto-Connect:** Automatically discovers DHCP User PCs across active LAN subnets and updates IPs whenever DHCP leases change.
3. Click any PC in **Devices Fleet** to access:
   - **A-to-Z Specs & Hardware:** Windows/Office Genuine status, Antivirus, CPU/RAM/Disk/BIOS/Serial/Active Apps.
   - **Remote Desktop (Live):** Live desktop streaming with full interactive Mouse & Keyboard control (Win Key, Esc, Ctrl+C, Ctrl+V, Fullscreen).
   - **System Cache Cleaner:** 1-click cleaning of **%TEMP%**, **C:\Windows\Temp**, and **C:\Windows\Prefetch** on the User PC.
   - **Safe Remote Restart (10s Countdown):** 10-second confirmation timer before rebooting User PC.
   - **User Activity & Saved Logs, Reports, 3-Sheet Excel (.xlsx), Print PDF & Vault Backups.**

### 3. Android Admin App (AssetTrack-Admin.apk — Wi-Fi & Online Cloud)
1. Install AssetTrack-Admin.apk on your Android phone/tablet (Default login: dmin / dmin).
2. **Local Wi-Fi Mode:** Tap **Auto-Scan Wi-Fi** to automatically detect all User PCs on the same Wi-Fi/LAN DHCP subnet (or enter manual IP + Pairing Key in **Wi-Fi & Cloud E2EE**).
3. **Encrypted Online Cloud Mode:** Enable Cloud E2EE and enter the same **Cloud Org ID** & **Cloud E2EE Secret Key** as your User PCs to view and control them over 4G/5G/any remote network.
4. From Android you can inspect full A-to-Z details, clean **Temp / %Temp% / Prefetch**, trigger **10s Safe Remote Restart**, and open **Live Remote Desktop** with touch click & text typing.

---

**Developed by:** **PARAG KUMAR BARMAN**  
**Website:** https://barman-it-solutions.vercel.app/