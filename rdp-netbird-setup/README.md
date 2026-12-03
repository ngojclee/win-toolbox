# RDP Secure Setup — Netbird Integration

Lock down Windows RDP so **only your Netbird peers** can connect. Non-standard port, dedicated user, IP whitelist — no credentials stored.

## Security Layers

```
┌───────────────────────────────────────────┐
│  Layer 1: Port 33389 (not default 3389)   │  Avoids 99% of bot scanners
│  Layer 2: Firewall IP whitelist           │  Only Netbird peers allowed
│  Layer 3: Dedicated "rdp" user            │  Separate account (admin optional)
│  Layer 4: Netbird VPN tunnel              │  Already encrypted + auth'd
└───────────────────────────────────────────┘
```

## How It Works

```
┌─────────────────────────────────────────────────┐
│             First Run (no state file)           │
│                                                 │
│  1. Enable RDP service                          │
│  2. Change port 3389 → 33389 (or custom)        │
│  3. Ask: allow blank password? (y/n)            │
│  4. Create dedicated RDP user (optional)        │
│  5. Query Netbird peers → pick which IPs        │
│  6. Create firewall rules (Allow + Block)       │
│  7. Save state to ProgramData                   │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│           Subsequent Runs (state exists)        │
│                                                 │
│  Shows current config summary, then menu:       │
│  [1] Toggle peers from Netbird                  │
│  [2] Add IP manually                            │
│  [3] Change RDP port                            │
│  [4] Toggle blank password policy               │
│  [5] Manage RDP user                            │
│  [6] Full reset → re-run First Run              │
└─────────────────────────────────────────────────┘
```

## Requirements

- **Windows 10 / 11**
- **PowerShell 5.1+**
- **Administrator** privileges
- **Netbird** installed and connected (for peer auto-detection)

## Quick Start

### Option A — One-liner (paste into any PowerShell)

Downloads and auto-runs with admin privileges (UAC popup):

```powershell
irm "https://raw.githubusercontent.com/ngojclee/win-toolbox/main/rdp-netbird-setup/rdp-netbird-setup.ps1" -OutFile "$env:TEMP\rdp-setup.ps1"; Start-Process powershell -Verb RunAs -ArgumentList "-ExecutionPolicy Bypass -File `"$env:TEMP\rdp-setup.ps1`""
```

### Option B — Download and run manually

```powershell
irm "https://raw.githubusercontent.com/ngojclee/win-toolbox/main/rdp-netbird-setup/rdp-netbird-setup.ps1" -OutFile rdp-setup.ps1
powershell -ExecutionPolicy Bypass -File rdp-setup.ps1
```

### Option C — Clone the whole toolbox

```powershell
git clone https://github.com/ngojclee/win-toolbox.git
cd win-toolbox\rdp-netbird-setup
powershell -ExecutionPolicy Bypass -File rdp-netbird-setup.ps1
```

### Optional Parameters (Custom Defaults)

Override the prompt defaults via CLI parameters or environment variables (`RDP_DEFAULT_USER`, `RDP_DEFAULT_PORT`):

```powershell
powershell -ExecutionPolicy Bypass -File rdp-netbird-setup.ps1 -DefaultUser "my-rdp-user" -DefaultPort 33389
```

## First Run Walkthrough

The script guides you through 5 steps:

```
====================================================
  First Run - Cau Hinh Ban Dau
====================================================

[1/5] Bat RDP...
  [OK] RDP da duoc bat.

[2/5] Doi port RDP...
  Port RDP hien tai: 3389
  Port khuyen nghi : 33389 (tranh scanner, de nho)
  Nhap port moi (Enter = 33389):
  Port: ↵
  [OK] RDP port da doi thanh 33389

[3/5] Blank password policy...
  Cho phep RDP bang tai khoan khong co mat khau?
  (y/n): y

[4/5] Cau hinh user RDP...
  [1] Tao user rieng (khuyen nghi)
  [2] Dung user hien tai (MyUser)
  Chon (Enter = 1): ↵
  Nhap ten user RDP (Enter = 'rdp-user'):
  Username: ↵
  Cho user 'rdp-user' quyen Administrator?
  Cho Admin? (y/n, Enter = n): ↵
  [OK] Tao user 'rdp-user' (khong mat khau).
  [OK] Da them 'rdp-user' vao Remote Desktop Users.

[5/5] Chon may duoc phep RDP vao may nay...
  [  0]  >>> CHON TAT CA (2 peers Connected) <<<

  [ 1]  [ON]  peer-a.netbird.cloud          100.64.0.10
  [ 2]  [ON]  peer-b.netbird.cloud            100.64.0.11
  Enter = chon tat ca Connected
  Chon (Enter = all): ↵
  [OK] Da chon tat ca 2 peers Connected.
```

## Config Summary

After setup, you'll see a summary box:

```
  ┌──────────────────────────────────────────────┐
  │          CAU HINH HIEN TAI                   │
  ├──────────────────────────────────────────────┤
  │  RDP Port      : 33389                      │
  │  RDP User      : rdp-user                    │
  │  Blank password : Cho phep                   │
  │  IP whitelisted : 2                          │
  │                                              │
  │    - 100.64.0.10                              │
  │    - 100.64.0.11                              │
  └──────────────────────────────────────────────┘

  >> Ket noi: mstsc /v:<IP>:33389
     User   : rdp-user
     Vi du  : mstsc /v:100.64.0.10:33389
```

## What the Script Does

| Action | Detail |
|--------|--------|
| **Enable RDP** | Sets `fDenyTSConnections = 0`, starts `TermService` |
| **Change port** | Modifies `PortNumber` in `HKLM:\...\RDP-Tcp`, restarts TermService |
| **Blank password** | Toggles `LimitBlankPasswordUse` in `HKLM:\...\Lsa` |
| **Create user** | `net user rdp-user /add` + `Remote Desktop Users` (optionally `Administrators`) |
| **Firewall Allow** | Creates rule `RDP - Allowed IPs Only` (TCP on custom port, whitelisted IPs) |
| **Firewall Block** | Creates rule `RDP - Block All Others` (TCP on custom port, block everything else) |
| **State file** | Saves config to `%ProgramData%\rdp-netbird-setup\state.json` |
| **Group Policy** | Runs `gpupdate /force` after first setup |

## RDP User Details

The dedicated RDP user is:

| Property | Value |
|----------|-------|
| **Default name** | `rdp-user` (customizable) |
| **Group** | `Remote Desktop Users` |
| **Admin rights** | Optional — script asks during setup (default: **no**) |
| **Password** | Blank (if allowed) or user-set |
| **Expiry** | Password never expires |

> 💡 **Tip**: Use the same username (`rdp-user`) across all your machines for consistency. Every prompt has a sensible default—just press Enter through everything for a quick setup.
>
> You don't need to log into the `rdp-user` user locally — just RDP in remotely. Your main local account stays separate.

## Port Configuration

| Setting | Value |
|---------|-------|
| **Default port** | `33389` (not the standard `3389`) |
| **Range** | `1024-65535` |
| **Reserved ports** | Script warns about well-known ports (80, 443, 22, etc.) |

> ⚠️ **After changing port**: You must specify the port when connecting: `mstsc /v:100.64.0.10:33389`

## Firewall Rules

Two Windows Firewall rules work together:

1. **`RDP - Allowed IPs Only`** — Allow TCP on custom port from whitelisted Netbird IPs
2. **`RDP - Block All Others`** — Block TCP on custom port from all other sources

Windows evaluates Allow rules before Block rules, so only your selected peers get through.

> ⚠️ **If the whitelist is empty**, no firewall rules are created and RDP is open to all IPs. The script warns you about this.

## Security Notes

| Item | Detail |
|------|--------|
| **No credentials stored** | Safe for public repos — all config is interactive |
| **Dedicated user** | `rdp` user is separate from main account; admin rights optional |
| **Non-standard port** | Eliminates automated scanner traffic |
| **Blank password risk** | Only enable if your machine is exclusively behind Netbird VPN |
| **State file** | Contains only: flags, port, username, IP list, timestamp |
| **Admin required** | Script modifies firewall, registry, user accounts — must run elevated |

## Without Netbird

If Netbird CLI is not found or returns no peers, the script falls back to **manual IP entry**. You can use it to whitelist any IP addresses for RDP access.

## Re-Running

Run anytime. The script detects the existing state file and shows the management menu. Use **option 6** to fully reset and start over.

## File Locations

| File | Path |
|------|------|
| Script | `rdp-netbird-setup.ps1` (portable) |
| State | `%ProgramData%\rdp-netbird-setup\state.json` |
| FW Rule (TCP Allow) | `RDP - Allowed IPs Only (TCP)` |
| FW Rule (UDP Allow) | `RDP - Allowed IPs Only (UDP)` |
| FW Rule (TCP Block) | `RDP - Block All Others (TCP)` |
| FW Rule (UDP Block) | `RDP - Block All Others (UDP)` |

## Troubleshooting

| Issue | Fix |
|-------|-----|
| "Khong tim thay Netbird CLI" | Install Netbird or add it to PATH |
| Can't connect after port change | Use `mstsc /v:<IP>:<port>` — port is required |
| Peers show `[OFF]` | Peer is registered but not currently connected |
| RDP still blocked after adding IP | Check `wf.msc` → Inbound Rules for conflicts with old port |
| Can't connect with blank password | Ensure option was set to `y` and `gpupdate` ran |
| User `rdp-user` can't log in | Check user is in `Remote Desktop Users`: `net localgroup "Remote Desktop Users"` |
| Want to undo everything | Run script → option 6 (reset), then manually delete user & FW rules |

## Diagnostics Checklist

Run these on the **target machine** (the one you configured for RDP) to verify everything is working:

### 1. Port listening (TCP + UDP)?

```powershell
netstat -an | findstr 33389
```

Expected: both TCP and UDP lines with `LISTENING`.

### 2. RDP service running?

```powershell
Get-Service TermService | Select Status, StartType
```

Expected: `Running` / `Automatic`.

### 3. RDP enabled in registry?

```powershell
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections | Select fDenyTSConnections
```

Expected: **0** (0 = enabled, 1 = blocked).

### 4. RDP port correct in registry?

```powershell
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" -Name PortNumber | Select PortNumber
```

Expected: **33389** (or your custom port).

### 5. Firewall rules correct?

```powershell
Get-NetFirewallRule -DisplayName "RDP*" | Format-Table DisplayName, Enabled, Action
Get-NetFirewallRule -DisplayName "RDP*" | Get-NetFirewallAddressFilter | Select RemoteAddress
```

Expected: 4 rules (TCP/UDP Allow + Block), your IP in the whitelist.

### 6. Your Netbird IP (run on YOUR machine)

```powershell
netbird status
```

Note the `NetBird IP` — it must be in the whitelist from step 5.

### 7. Connection test (run on YOUR machine)

```powershell
Test-NetConnection <target_netbird_ip> -Port 33389
```

Expected: `TcpTestSucceeded: True`.

### 8. Connect via RDP

```powershell
mstsc /v:<target_netbird_ip>:33389
```

Login with user `rdp-user` (or your configured username).

| Forgot the port | Check state: `type %ProgramData%\rdp-netbird-setup\state.json` |
