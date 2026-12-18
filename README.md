# AssetTrack v2.2.0 — Live Endpoint Inventory, Remote Desktop & Monitoring Suite

**Developer:** PARAG KUMAR BARMAN  
**Website:** https://barman-it-solutions.vercel.app/

---

## Included Executables (2.2.0)
- **Admin_Software/AssetTrack-Admin.exe** — Admin Command Center (Windows 10 & Windows 11).
- **User_Software/AssetTrack-User.exe** — User Endpoint Agent (Windows 10 & Windows 11).

---

## How the Software Works

### 1. User PC Setup (AssetTrack-User.exe)
1. Run AssetTrack-User.exe on the User Windows 10 / 11 PC.
2. In **Overview & IP Lock**, enter the **Allowed Admin IP(s)** — or click **Auto-Allow LAN (DHCP)** on DHCP networks — so only trusted Admin systems can view live details, control Remote Desktop, or trigger restarts.
3. Choose whether Authorized Admins may **Restart PC** or **Control Remote Desktop** via the checkboxes.
4. Click **Grant All Permissions (Firewall + Startup)**, then click **Save & Sync Live** and **Hide to Tray**.

### 2. Automatic DHCP Detection, Live Inventory & Remote Desktop (AssetTrack-Admin.exe)
1. Run AssetTrack-Admin.exe on the Admin PC and sign in:
   - **Default Username:** dmin
   - **Default Password:** dmin *(recommended: change immediately inside Local Vault)*
   - **Default Master Vault PIN:** 1234
2. **Automatic DHCP Auto-Connect:** Admin Console automatically discovers DHCP User PCs across active LAN subnets and updates their IPs whenever DHCP leases change.
3. **Device Workspace & Live Remote Desktop:** Click any PC in **Devices Fleet** to open its in-page workspace:
   - **A-to-Z Specs & Hardware:** CPU, RAM, Disk, Motherboard, BIOS, OS & Office Genuine/Pirated checks, Antivirus status.
   - **Remote Desktop (Live):** Click **Start Remote Desktop** to view the live screen and take full interactive Mouse & Keyboard control (Win Key, Esc, Ctrl+C, Ctrl+V, scroll wheel, right-click, Fullscreen), encrypted end-to-end over LAN or Cloud.
   - **User Active Apps & Saved Logs:** Track active user apps, idle time, and historical logs stored locally on the Admin PC.
   - **Reports, 3-Sheet Excel & Safe Restart:** Export .xlsx / .csv / Print PDF, or initiate a Remote Restart with a 10-second confirmation countdown.

### 3. Encrypted Online Remote Access (Access From Anywhere)
1. Open **Add IP, LAN & Cloud E2EE** in the Admin Dashboard, enable **Encrypted Online Remote Sync**, set a **Cloud Org / Workspace ID**, and generate/save a strong **Cloud E2EE Secret Key**.
2. Enter the same **Cloud Org ID** and **Cloud E2EE Secret Key** inside AssetTrack-User.exe on the User PC and save.
3. All inventory, Remote Desktop frames, keyboard/mouse events, and restart commands are End-to-End Encrypted (LAN mode locally, automatic CLOUD E2EE mode remotely).

### 4. One-Click Online Updates & Vault Backups
- Use **Online Update** inside both AssetTrack-Admin.exe and AssetTrack-User.exe to upgrade seamlessly without losing saved settings or device history.
- Unlock **Local Vault** (PIN: 1234) for encrypted .zip full backups, local snapshots, restore, password changes, and audit logs.

---

**Developed by:** **PARAG KUMAR BARMAN**  
**Website:** https://barman-it-solutions.vercel.app/