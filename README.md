# AssetTrack v2.1.0 — Live Endpoint Inventory & Monitoring Suite

**Developer:** PARAG KUMAR BARMAN  
**Website:** https://barman-it-solutions.vercel.app/

---

## Included Executables (2.1.0)
- **Admin_Software/AssetTrack-Admin.exe** — Admin Command Center (runs on Administrator PC for Windows 10 & Windows 11).
- **User_Software/AssetTrack-User.exe** — User Endpoint Agent (installs & runs quietly in system tray on User PCs for Windows 10 & Windows 11).

---

## How the Software Works

### 1. User PC Setup (AssetTrack-User.exe)
1. Run AssetTrack-User.exe on the User Windows 10 / 11 PC.
2. In **Overview & IP Lock**, enter the **Allowed Admin IP(s)** — or click **Auto-Allow LAN (DHCP)** if your office/home network uses dynamic DHCP IPs — so only trusted Admin systems on your LAN can view live details or trigger restarts.
3. Click **Grant All Permissions (Firewall + Startup)** to configure Windows Firewall access and automatic Windows Startup launch.
4. *(Optional)* Fill **Asset & User Info** (Asset ID, Department, Location, Assigned To, Designation, Date of Purchase, AMC, Remarks).
5. Click **Save & Sync Live** and minimize with **Hide to Tray**.

### 2. Automatic DHCP Detection & Admin Setup (AssetTrack-Admin.exe)
1. Run AssetTrack-Admin.exe on the Admin PC and sign in:
   - **Default Username:** dmin
   - **Default Password:** dmin *(recommended: change immediately inside Local Vault)*
   - **Default Master Vault PIN:** 1234
2. **Automatic DHCP Auto-Connect:** Admin Console automatically scans active LAN subnets on startup and continuously in the background, so any DHCP User PC on the network is **detected and shown live in the Devices Fleet automatically** — even when its DHCP IP changes.
3. Click any device row to inspect A-to-Z specs, edit asset fields, view active user apps & historical logs stored locally on the Admin PC, export Reports / 3-Sheet Excel (.xlsx) / Print PDF, or trigger a **Safe Remote PC Restart** (with a mandatory 10-second confirmation countdown).

### 3. Encrypted Online Remote Access (Access From Anywhere)
1. Open **Add IP, LAN & Cloud E2EE** in the Admin Dashboard.
2. Enable **Encrypted Online Remote Sync**, set a **Cloud Org / Workspace ID**, and generate/save a strong **Cloud E2EE Secret Key**.
3. Enter the same **Cloud Org ID** and **Cloud E2EE Secret Key** inside AssetTrack-User.exe on the User PC and save.
4. Data is End-to-End Encrypted before leaving the PC (LAN mode on local network, automatic CLOUD E2EE mode when remote).

### 4. One-Click Online Updates & Vault Backups
- Use **Online Update** inside both AssetTrack-Admin.exe and AssetTrack-User.exe to upgrade seamlessly without losing saved settings or device history.
- Unlock **Local Vault** (PIN: 1234) for encrypted .zip full backups, local snapshots, restore, credential changes, and audit logs.

---

**Developed by:** **PARAG KUMAR BARMAN**  
**Website:** https://barman-it-solutions.vercel.app/