# Windows Server Golden Image on Proxmox (Cloudbase-Init + OpenSSH for Ansible)

Every VM cloned from this template boots with:

- a local administrator account named **`ansible`**
- OpenSSH Server running on TCP 22, with PowerShell as the default shell
- the SSH public key from the VM's Proxmox **Cloud-Init** settings written to
  `C:\ProgramData\ssh\administrators_authorized_keys`, so Ansible can connect with key auth

**Requirements**

| Component | Version |
|---|---|
| Proxmox VE | 8.2 or later (earlier versions don't pass SSH keys or passwords to Windows guests) |
| Windows Server | 2022 or 2025 |
| Ansible | ansible-core 2.18+ (first release with official Windows-over-SSH support) |

---

## How it works

```
Proxmox VM config (sshkeys, ipconfig0, cipassword)
        │
        ▼
Cloud-Init drive (configdrive2 ISO, label "config-2")
  openstack/latest/meta_data.json → public_keys: { "key-0": "ssh-ed25519 ..." }
        │
        ▼
Cloudbase-Init (Windows' cloud-init) on first boot
  CreateUserPlugin            → creates "ansible", adds to Administrators
  SetUserSSHPublicKeysPlugin  → writes C:\Users\ansible\.ssh\authorized_keys
  LocalScriptsPlugin          → runs copy-keys.ps1
        │
        ▼
copy-keys.ps1 → C:\ProgramData\ssh\administrators_authorized_keys (Administrators + SYSTEM only)
        │
        ▼
sshd accepts the key for "ansible"
```

**Why the copy step is needed:** the default Windows `sshd_config` ends with:

```
Match Group administrators
       AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
```

So for any member of Administrators, sshd ignores `C:\Users\<user>\.ssh\authorized_keys`.
Cloudbase-Init can only write keys to the user's profile, so a small local script copies them
to the ProgramData file and sets the permissions sshd requires.

**Proxmox behaviour to know about**

- `ciuser` is **ignored** for Windows guests. The account name comes from `cloudbase-init.conf`.
- `citype` must be `configdrive2`. That's the default for Windows OS types.
- For Windows OS types, `cipassword` is stored in **plain text** on the Cloud-Init ISO. Set the
  OS type to Windows **before** setting a password, or Proxmox hashes it and Windows gets the hash.
- If you don't set `cipassword`, Cloudbase-Init gives the account a random password, so the account works with SSH keys only.

---

## 1. Create the template VM (Proxmox host)

Adjust the storage, bridge and ISO names to match your setup.

```bash
qm create 9000 --name win2022-golden --ostype win11 --machine q35 --bios ovmf \
  --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=1 \
  --cpu host --cores 4 --memory 8192 \
  --scsihw virtio-scsi-single --scsi0 local-lvm:60,iothread=1,discard=on \
  --net0 virtio,bridge=vmbr0 \
  --ide2 local:iso/WindowsServer2022.iso,media=cdrom \
  --ide0 local:iso/virtio-win.iso,media=cdrom \
  --agent enabled=1 \
  --boot 'order=ide2;scsi0'

qm start 9000
```

- `--ostype win11` covers Windows 11, Server 2022 and Server 2025.
- During Windows Setup, the disk won't appear until you click **Load driver** and browse to
  `vioscsi\2k22\amd64` (or `2k25`) on the virtio-win CD.

**Inside Windows, after setup finishes:**

1. Run `virtio-win-guest-tools.exe` from the virtio-win CD. It installs the remaining drivers and the QEMU guest agent.
2. Install all Windows updates and reboot until none are pending.
3. Install anything else you want in every clone.

---

## 2. Install and configure OpenSSH (admin PowerShell in the VM)

```powershell
# Install and start sshd
Get-WindowsCapability -Name OpenSSH.Server* -Online | Add-WindowsCapability -Online
Set-Service -Name sshd -StartupType Automatic -Status Running

# Open TCP 22
New-NetFirewallRule -Name 'sshd-Server-In-TCP' -DisplayName 'Inbound rule for OpenSSH Server (sshd) on TCP port 22' -Action Allow -Direction Inbound -Enabled True -Profile Any -Protocol TCP -LocalPort 22

# PowerShell as the default SSH shell (Ansible expects this)
New-ItemProperty -Path 'HKLM:\SOFTWARE\OpenSSH' -Name 'DefaultShell' -Value 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe' -PropertyType String -Force
```

- Starting sshd for the first time creates `C:\ProgramData\ssh\sshd_config` and the host keys.
- On Server 2025, OpenSSH Server is already installed, so the `Add-WindowsCapability` line does nothing.
- On WSUS-managed or offline hosts, `Add-WindowsCapability` may fail with `0x800f0954`. It needs
  Windows Update or a Features on Demand source.

**Confirm the admin key-file rule is present:**

```powershell
Get-Content C:\ProgramData\ssh\sshd_config | Select-String -Context 0,1 'Match Group'
```

The output should include `AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys`.

**Optional: key-only SSH.** Edit `C:\ProgramData\ssh\sshd_config` in Notepad. **Above** the
`Match Group administrators` line, change `#PasswordAuthentication yes` to `PasswordAuthentication no`.
Then test the config and restart sshd:

```powershell
& C:\Windows\System32\OpenSSH\sshd.exe -t      # no output = config is valid
Restart-Service sshd
```

---

## 3. Install Cloudbase-Init

Download the x64 MSI from <https://cloudbase.it/cloudbase-init/> and run it. In the installer:

| Setting | Value |
|---|---|
| Username | `ansible` |
| Use metadata password | ticked |
| User's local groups | `Administrators` |
| Serial port for logging | *(leave blank, unless the VM has a `serial0` port)* |
| Run Cloudbase-Init service as LocalSystem | **ticked** |
| Final page: Run Sysprep / Shutdown | **leave both unticked**. You'll run sysprep yourself in step 6 |

---

## 4. Configure Cloudbase-Init

The config files are in `C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf\`.

### `cloudbase-init.conf`

This file runs on first boot, as a Windows service. Edit the `[DEFAULT]` section so it contains:

```ini
[DEFAULT]
username=ansible
groups=Administrators
inject_user_password=true
first_logon_behaviour=no
rename_admin_user=false

metadata_services=cloudbaseinit.metadata.services.configdrive.ConfigDriveService

plugins=cloudbaseinit.plugins.common.mtu.MTUPlugin,cloudbaseinit.plugins.windows.ntpclient.NTPClientPlugin,cloudbaseinit.plugins.common.sethostname.SetHostNamePlugin,cloudbaseinit.plugins.windows.createuser.CreateUserPlugin,cloudbaseinit.plugins.common.networkconfig.NetworkConfigPlugin,cloudbaseinit.plugins.windows.extendvolumes.ExtendVolumesPlugin,cloudbaseinit.plugins.common.setuserpassword.SetUserPasswordPlugin,cloudbaseinit.plugins.common.sshpublickeys.SetUserSSHPublicKeysPlugin,cloudbaseinit.plugins.common.localscripts.LocalScriptsPlugin

local_scripts_path=C:\Program Files\Cloudbase Solutions\Cloudbase-Init\LocalScripts\
allow_reboot=true
check_latest_version=false
logging_serial_port_settings=
```

Leave the installer's other lines alone (`bsdtar_path`, `mtools_path`, `logdir`, and so on).

| Option | Why |
|---|---|
| `username` / `groups` | Creates `ansible` as a local admin. Proxmox ignores `ciuser` for Windows guests, so the name has to be set here |
| `inject_user_password` | Uses `cipassword` from Proxmox if set; otherwise sets a random password |
| `first_logon_behaviour=no` | Stops Windows forcing a password change at first logon |
| `metadata_services` | Reads only the Proxmox config drive. Without this, Cloudbase-Init waits for other metadata services to time out, which takes minutes |
| `plugins` | Plugins run **in this order**. `LocalScriptsPlugin` must come after `SetUserSSHPublicKeysPlugin` |
| `allow_reboot=true` | Lets Cloudbase-Init reboot if the hostname changed |

### `cloudbase-init-unattend.conf`

This file runs once during the sysprep *specialize* pass. Reboots aren't allowed there, so `allow_reboot` stays `false`.

```ini
[DEFAULT]
username=ansible
groups=Administrators
inject_user_password=true
first_logon_behaviour=no

metadata_services=cloudbaseinit.metadata.services.configdrive.ConfigDriveService
plugins=cloudbaseinit.plugins.common.mtu.MTUPlugin,cloudbaseinit.plugins.common.sethostname.SetHostNamePlugin,cloudbaseinit.plugins.windows.extendvolumes.ExtendVolumesPlugin

allow_reboot=false
check_latest_version=false
logging_serial_port_settings=
```

---

## 5. Add the key-copy script

Create `C:\Program Files\Cloudbase Solutions\Cloudbase-Init\LocalScripts\copy-keys.ps1`:

```powershell
$src = 'C:\Users\ansible\.ssh\authorized_keys'
$dst = 'C:\ProgramData\ssh\administrators_authorized_keys'
if (Test-Path $src) {
    Copy-Item $src $dst -Force
    icacls.exe $dst /inheritance:r /grant '*S-1-5-32-544:F' /grant '*S-1-5-18:F'
}
```

- `/inheritance:r` removes the permissions the file would inherit from `C:\ProgramData`.
- `*S-1-5-32-544` is the SID for **Administrators** and `*S-1-5-18` is the SID for **SYSTEM**. Using SIDs instead of names works on non-English Windows too.
- sshd ignores the file if any other account has access to it.
- `LocalScriptsPlugin` runs this script on **every boot**. If you change the keys in Proxmox,
  click **Regenerate Image** and reboot the VM. The new keys reach the user profile and then this file.

If you copied the file onto the VM rather than creating it there, unblock it. Cloudbase-Init runs
scripts with the `RemoteSigned` policy, which blocks downloaded files:

```powershell
Unblock-File 'C:\Program Files\Cloudbase Solutions\Cloudbase-Init\LocalScripts\copy-keys.ps1'
```

---

## 6. Seal the image

Do these steps **last**, immediately before sysprep, with nothing else running in between.

### 6a. Remove the per-user Edge package

Edge updates register `Microsoft.MicrosoftEdge.Stable` for the logged-in user only, and that makes sysprep fail.
Removing it doesn't uninstall the Edge browser.

```powershell
Get-AppxPackage -AllUsers -Name Microsoft.MicrosoftEdge.Stable | Remove-AppxPackage -AllUsers
```

If that fails with `0x80073CFA` ("part of Windows and cannot be uninstalled"), mark the package
end-of-life for each user who has it, then remove it:

```powershell
# Which users have it?
Get-AppxPackage -AllUsers -Name Microsoft.MicrosoftEdge.Stable |
    Select-Object PackageFullName, @{n='Users';e={$_.PackageUserInformation.UserSecurityId.Username}}

$pkg = (Get-AppxPackage -AllUsers -Name Microsoft.MicrosoftEdge.Stable).PackageFullName
$sid = (Get-LocalUser -Name $env:USERNAME).SID.Value     # repeat for each user listed above

New-Item -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Appx\AppxAllUserStore\EndOfLife\$sid\$pkg" -Force
Remove-AppxPackage -Package $pkg -User $sid

# Confirm (should return nothing), then remove the EndOfLife key you created
Get-AppxPackage -AllUsers -Name Microsoft.MicrosoftEdge.Stable
Remove-Item "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Appx\AppxAllUserStore\EndOfLife\$sid" -Recurse
```

Don't open Edge again after this.

### 6b. Make sure no reboot is pending

```powershell
Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending'
```

If this returns `True`, reboot and go back to 6a.

### 6c. Remove machine-specific SSH files

```powershell
Stop-Service sshd
Remove-Item C:\ProgramData\ssh\ssh_host_* -Force
Remove-Item C:\ProgramData\ssh\administrators_authorized_keys -Force -ErrorAction SilentlyContinue
```

Each clone generates its own host keys the first time sshd starts. Without this step, every server would share one host key.

### 6d. If you tested Cloudbase-Init on the template, reset its state

Cloudbase-Init records which plugins have already run under one registry key per instance.
If you booted the template with a Cloud-Init drive attached, clear that record so the plugins run again on each clone:

```powershell
Get-ChildItem 'HKLM:\SOFTWARE\Cloudbase Solutions\Cloudbase-Init' -ErrorAction SilentlyContinue | Remove-Item -Recurse -Force
Remove-Item 'C:\Program Files\Cloudbase Solutions\Cloudbase-Init\log\*' -Force -ErrorAction SilentlyContinue
```

### 6e. Run sysprep

You must run this from the `conf` folder, because `/unattend:Unattend.xml` is a relative path:

```powershell
cd 'C:\Program Files\Cloudbase Solutions\Cloudbase-Init\conf'
C:\Windows\System32\Sysprep\sysprep.exe /generalize /oobe /shutdown /unattend:Unattend.xml
```

The VM shuts down when sysprep finishes. **Don't boot it again.** Booting it would run first-boot setup on the template itself.

---

## 7. Convert to a template (Proxmox host)

```bash
# Eject the install ISOs
qm set 9000 --ide2 none,media=cdrom --ide0 none,media=cdrom

# OS type must be Windows BEFORE any cipassword is set
qm set 9000 --ostype win11

# Cloud-Init drive on any free IDE/SATA slot (Windows reads these without extra drivers)
qm set 9000 --ide3 local-lvm:cloudinit
qm set 9000 --citype configdrive2

# Defaults every clone inherits (each clone can override these)
qm set 9000 --sshkeys ~/.ssh/ansible_ed25519.pub
qm set 9000 --ipconfig0 ip=dhcp

qm template 9000
```

---

## 8. Deploy clones

```bash
qm clone 9000 201 --name winsrv01 --full

# Optional per-clone settings
qm set 201 --ipconfig0 ip=10.0.10.51/24,gw=10.0.10.1
qm set 201 --nameserver 10.0.10.1
qm set 201 --sshkeys ~/.ssh/other_key.pub
# qm set 201 --cipassword 'Long-Console-Passw0rd!'   # stored in plain text; only set it if you need console login

# Check exactly what Proxmox will pass to the VM
qm cloudinit dump 201 meta

qm start 201
```

- Proxmox uses the VM name as the hostname. Windows cuts hostnames to **15 characters** (NetBIOS limit).
- The first boot runs sysprep's specialize pass, then Cloudbase-Init, and may reboot once to apply the hostname.
  Allow a few minutes before you try to connect.

---

## 9. Verify

**On the clone (console or RDP):**

```powershell
Get-Content 'C:\Program Files\Cloudbase Solutions\Cloudbase-Init\log\cloudbase-init.log' -Tail 50
Get-LocalGroupMember Administrators                        # ansible should be listed
Get-Content C:\ProgramData\ssh\administrators_authorized_keys
icacls C:\ProgramData\ssh\administrators_authorized_keys   # only Administrators and SYSTEM
Get-ChildItem C:\ProgramData\ssh\ssh_host_*                # fresh host keys exist
```

**From the Ansible control node:**

```bash
ssh -i ~/.ssh/ansible_ed25519 ansible@10.0.10.51
```

---

## 10. Ansible inventory

```ini
[windows]
winsrv01 ansible_host=10.0.10.51

[windows:vars]
ansible_user=ansible
ansible_connection=ssh
ansible_shell_type=powershell
ansible_ssh_private_key_file=~/.ssh/ansible_ed25519
# Each clone generates its own host key; accept it automatically on first connect only
ansible_ssh_common_args=-o StrictHostKeyChecking=accept-new
```

```bash
ansible windows -i inventory.ini -m ansible.windows.win_ping
```

---

## Troubleshooting

### Sysprep

Sysprep's error dialog rarely says what went wrong. The cause is in its log:

```powershell
Get-Content C:\Windows\System32\Sysprep\Panther\setuperr.log -Tail 30
Select-String -Path C:\Windows\System32\Sysprep\Panther\setupact.log -Pattern 'Error|Fail' | Select-Object -Last 20
```

| Log message / symptom | Fix |
|---|---|
| `Package <name> was installed for a user, but not provisioned for all users` | Remove that package (step 6a). For packages other than Edge: `Get-AppxPackage -AllUsers -Name <name> \| Remove-AppxPackage -AllUsers` |
| Fails right away, a reboot is pending | Reboot, then run sysprep again (step 6b) |
| Unattend file not found | Run sysprep from the Cloudbase-Init `conf` folder (step 6e) |
| A previous run got stuck | `Stop-Process -Name sysprep`, then check `Get-ItemProperty HKLM:\SYSTEM\Setup\Status\SysprepStatus \| Select GeneralizationState`. A value of `7` means you can run sysprep again |
| Drive is encrypted | Check with `manage-bde -status C:` and turn BitLocker off before sysprep |

### First boot / Cloudbase-Init

| Symptom | Check |
|---|---|
| `ansible` user missing | `cloudbase-init.log`: check `username=` in both `.conf` files, and that the Cloud-Init drive is attached (`qm config <vmid>`) |
| Password doesn't work | OS type was set after the password, so Proxmox hashed it. Set `--ostype win11`, set `--cipassword` again, Regenerate Image |
| Login fails on the very first boot | Normal: Cloudbase-Init may reboot to apply the hostname. Wait for that reboot |
| Cloudbase-Init takes minutes | `metadata_services` isn't limited to `ConfigDriveService` |
| Wrong or no key in the profile | `qm cloudinit dump <vmid> meta`: the key should appear under `public_keys` |

### SSH

| Symptom | Check |
|---|---|
| `Permission denied (publickey)` | Event Viewer → *Applications and Services Logs → OpenSSH → Operational* |
| Key file ignored | `icacls` on the key file must show only Administrators and SYSTEM. Run the `icacls` line from step 5 again |
| Key file missing | Check that `copy-keys.ps1` exists, is unblocked, and is listed after the SSH key plugin in `plugins=` |
| Host key warning for every clone | Host keys weren't deleted before sysprep (step 6c). On the clone, delete `ssh_host_*` and `Restart-Service sshd` |
| Ansible errors about the shell | `DefaultShell` registry value (step 2) and `ansible_shell_type=powershell` |

### Updating the template later

1. `qm clone 9000 9001 --full`, boot the clone, and update it.
2. Repeat **step 6**, including the Edge removal, because updates often register the Edge package again.
3. Convert the new VM with step 7, and switch your deployments over to it.