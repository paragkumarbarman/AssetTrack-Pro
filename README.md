# AssetTrack v2.0.0 — Live Endpoint Inventory & Monitoring Suite

**Developer:** PARAG KUMAR BARMAN  
**Website:** https://barman-it-solutions.vercel.app/

---

## Included Executables (2.0.0)
- **Admin_Software/AssetTrack-Admin.exe** — Admin Command Center (runs on Administrator PC for Windows 10 & Windows 11).
- **User_Software/AssetTrack-User.exe** — User Endpoint Agent (installs & runs quietly in system tray on User PCs for Windows 10 & Windows 11).

---

## How the Software Works

### 1. User PC Setup (AssetTrack-User.exe)
1. Run AssetTrack-User.exe on the User Windows 10 / 11 PC.
2. In **Overview & IP Lock**, enter the **Allowed Admin IP(s)** so only trusted Admin systems on your LAN can view live details or send restart commands.
3. Click **Grant All Permissions (Firewall + Startup)** to automatically configure Windows Firewall access and Windows Startup auto-launch.
4. *(Optional)* Fill **Asset & User Info** (Asset ID, Department, Location, Assigned To, Designation, Date of Purchase, AMC, Remarks).
5. Click **Save & Sync Live** and minimize with **Hide to Tray**.

### 2. Admin Command Center Setup (AssetTrack-Admin.exe)
1. Run AssetTrack-Admin.exe on the Admin PC.
2. Sign in to the Admin Dashboard:
   - **Default Username:** dmin
   - **Default Password:** dmin *(recommended: change immediately inside Local Vault)*
   - **Default Master Vault PIN:** 1234
3. View all connected systems live with Online/Offline status, Hardware/Software A-to-Z specs, Windows & MS Office Genuine/Pirated checks, Antivirus status, active applications, and per-device historical logs stored locally on the Admin PC.
4. Click any device row to inspect full specs, edit asset details, export Reports / 3-Sheet Excel (.xlsx) / Print PDF, or trigger a **Safe Remote PC Restart** (protected by a mandatory 10-second confirmation countdown).

### 3. Encrypted Online Remote Access (Access From Anywhere)
- When the Admin needs to monitor User PCs from outside the local network:
  1. Open **Add IP, LAN & Cloud E2EE** in the Admin Dashboard.
  2. Enable **Encrypted Online Remote Sync**, enter a **Cloud Org / Workspace ID**, and generate/set a strong **Cloud E2EE Secret Key**.
  3. Enter the same **Cloud Org ID** and **Cloud E2EE Secret Key** inside AssetTrack-User.exe on the User PC and save.
- All telemetry and remote restart commands are **End-to-End Encrypted** using your secret key before leaving the PC. When both Admin and User PCs are on the same LAN, connection seamlessly uses direct LAN mode and automatically switches to CLOUD E2EE when remote.

### 4. Built-in One-Click Online Updates & Backups
- Use the **Online Update** button inside both AssetTrack-Admin.exe and AssetTrack-User.exe to download and install newer versions seamlessly without losing saved settings, passwords, or device history.
- Unlock the **Local Vault** (PIN: 1234) to download full encrypted .zip backups, create local Admin PC snapshots, restore backups, change credentials, and inspect forensic audit logs.

---

**Developed by:** **PARAG KUMAR BARMAN**  
**Website:** https://barman-it-solutions.vercel.app/