# Mount SFS Turbo File Storage on Linux and Windows Server

A simple guide for connecting Linux and Windows Server ECS instances to a Huawei Cloud Scalable File Service (SFS) Turbo file system. It explains what each step is for, not just what to type, so you can adapt when your setup differs.

**Covers:** how SFS Turbo differs from EVS, the mount workflow on Linux and Windows, mount options explained, persistence, why Windows and Linux disagree about file permissions, and what may differ across OS versions.

**Tested on:** Linux ECS instances, Windows Server 2016 and Windows Server 2022. Commands are given for both major Linux package families, so confirm package names on your distribution.

**How to read this guide:** statements marked **Confirmed** were observed during testing. Statements marked **Unconfirmed** are plausible explanations or expectations that were not verified. Treat them as leads, not facts.

---

## 1. The Big Picture

### SFS Turbo is not a disk

EVS is block storage: a virtual disk you attach to one server, then partition, format and mount (see [Initialize, Mount and Expand an EVS Disk on Linux](../evs-disk-mount-linux/README.md)). SFS Turbo is a **managed network file system** that you reach over the network using NFS.

| | EVS | SFS Turbo |
| --- | --- | --- |
| **Type** | Block storage (virtual disk) | Managed file storage (NFS) |
| **How the server reaches it** | Attached in the console | Over the network, via a private IP in your VPC |
| **What you prepare** | Partition, format, mount | Install an NFS client, mount |
| **Sharing** | Normally one ECS at a time | Many ECS instances at once, Linux and Windows |

Because it is a network service:

- **There is no "attach" button.** Creating the file system in the same VPC gives it a private IP in your subnet (for example `192.168.0.2`). That IP is how clients find it.
- **There is nothing to partition or format.** The file system is already built and managed by Huawei Cloud. Huawei does not publish its internals, so this guide treats it as a black box that exports a path.
- **Every client sees the same files in real time.** That is the point of using it, and it is also why permissions and caching matter (Sections 2 and 6).

### The layers, and the question each answers

```text
 Files you use          report.docx, logs/
 ───────────────────────────────────────────────────────────
 Local access point     /localfolder (Linux)  or  X: (Windows)    "Where do I open it from?"
 NFS client             nfs-utils / Client for NFS                "Who speaks NFS on this OS?"
 Network path           VPC, subnet, security group, ports        "Can packets reach the share?"
 SFS Turbo share        192.168.0.2:/   (managed by Huawei)       "Is there a file system to talk to?"
```

Work from the bottom up. If a mount fails, the failing layer is usually the first one where the answer to its question is "no".

### The algorithm

```text
1 Network reachable?
        │
2 Install the NFS client for your OS
        │
3 Prepare the local access point   (Linux: empty folder   |   Windows: free drive letter)
        │
4 Mount the share                  (Windows: mount a permissive subfolder, not the bare root)
        │
5 Align identity and permissions   (Linux: prepare the subfolder   |   Windows: registry mapping)
        │
6 Persist the mount                (Linux: /etc/fstab   |   Windows: see Step W6, unconfirmed)
```

| # | Step | The question it answers |
| --- | --- | --- |
| 1 | **Verify reachability** | Can this ECS actually talk to the share? |
| 2 | **Install the NFS client** | Does this OS know how to speak NFS? |
| 3 | **Prepare the access point** | Where will the share appear locally? |
| 4 | **Mount** | Can I read and write files now? |
| 5 | **Align identity** | Will the permissions behave the same for every OS and user? |
| 6 | **Persist** | Will it still be there after a reboot? |

---

## 2. The Building Blocks Explained

### NFS, exports and mounts
NFS (Network File System) lets a client treat a remote directory as if it were local. The server publishes a path (the **export**, here `192.168.0.2:/`), and the client **mounts** it onto a local folder or drive letter. Reads and writes become network requests behind the scenes.

### The NFS client
The software in your OS that turns "open this file" into NFS network requests. On Linux it is part of `nfs-utils` (RHEL family) or `nfs-common` (Debian family). On Windows Server it is the **Client for NFS** feature.

### Security groups and ports
The ECS and the SFS Turbo share must be able to exchange traffic. In practice that means the **security group rules** must allow NFS traffic. The ports listed for this setup are `111` (RPC portmapper), `2049` (NFS) and `2051`, `2052`, `20048` (other NFS-related services), for TCP and UDP. Confirm the current list in the Huawei Cloud documentation for your SFS Turbo type. The ECS and the share are normally in the same VPC. Clients in other VPCs need network connectivity set up first (for example peering or a VPN).

### Identity: NFS knows you by number
This is the concept that explains most cross-platform trouble. With classic NFS (v3), the client simply tells the server "I am user ID 1000, group ID 1000", and the server applies each file's permission bits to those numbers.

- Linux already works in UIDs and GIDs, so the numbers carry over naturally. `root` is UID `0`.
- Windows has no UIDs. It has account names and SIDs. Client for NFS must **invent** a number for every request. By default it uses the anonymous identity, which appears as `-2`, matching no real Linux user.

So a Windows client with default settings behaves like a stranger on the Linux side. Whether a stranger can edit a file depends entirely on that file's permission bits.

### Permission bits in one minute
A mode like `644` means: owner can read and write (`6`), group can read (`4`), everyone else can read (`4`). Two rules matter here:

- **Editing an existing file needs write permission on the file itself.** A `777` folder does not make a `644` file writable.
- **Creating, deleting and renaming files needs write permission on the folder.** Some applications save by writing a new file and renaming it over the old one, so they can succeed in a writable folder even when the original file is read-only to them. This is general Linux behavior, and it means different applications may behave differently on the same file.

### Hard vs soft mounts
If the network drops briefly, a **hard** mount keeps retrying, so applications wait instead of failing. A **soft** mount gives up after the retries and returns an error, which can leave partly written files. Hard is the safer default for data you care about. Linux NFS mounts are hard by default. Windows needs it selected explicitly (Step W2).

### Caching and locking
- **Lookup caching:** clients remember directory lookups for speed. If a client also remembers "this file does not exist" and another ECS creates it a second later, the first client may keep reporting it missing. The mount option `lookupcache=pos` avoids that.
- **Locking (`nolock`):** `nolock` turns off NFS file-lock coordination. This keeps mounts simpler and more resilient, but **file locks are then local to each client**. Two ECS instances will not see each other's locks. If your application depends on cross-server locking, this setting matters.

---

## 3. Prerequisites

- An SFS Turbo file system created in the same VPC as your ECS instances (or reachable from them).
- The share's **private IP and export path** from the console. Use only the clean address, for example `192.168.0.2:/`. Never paste template characters from the console's example command.
- Security group rules that allow the NFS ports (Section 2).
- Administrator rights: root or `sudo` on Linux, an elevated Command Prompt on Windows.

---

## 4. Linux Setup

### Step L1: Check whether the NFS client is installed
**Why:** Avoid reinstalling, and know whether a package is missing before the mount fails with an unhelpful error.

```bash
rpm -qa | grep nfs          # CentOS / RHEL / Huawei Cloud EulerOS
dpkg -l | grep nfs          # Ubuntu / Debian
```

No output means it is not installed.

### Step L2: Install the NFS client
**Why:** Provides `mount.nfs`, the helper that `mount -t nfs` calls. The DNS tools are only needed if you mount by domain name instead of IP.

```bash
# CentOS / RHEL / Huawei Cloud EulerOS
sudo yum -y install nfs-utils bind-utils

# Ubuntu / Debian
sudo apt update && sudo apt install -y nfs-common
```

### Step L3: Create the mount point
**Why:** You need an empty folder to graft the share onto. If the folder already has files, mounting hides them until you unmount.

```bash
mkdir -p /localfolder
```

### Step L4: Mount with production-grade options
**Why:** The options make the mount resilient to network blips and consistent across several ECS instances. Do not put spaces after commas inside `-o`.

```bash
mount -t nfs -o vers=3,timeo=600,noresvport,nolock,tcp,lookupcache=pos 192.168.0.2:/ /localfolder
```

| Option | Purpose |
| --- | --- |
| `vers=3` | Use NFSv3 explicitly, so the client does not try to negotiate a different version |
| `timeo=600` | Wait 60 seconds (600 tenths of a second) before retrying a timed-out request |
| `noresvport` | Use any unprivileged source port (above 1024), so the client can reconnect immediately after a network interruption instead of waiting on a stuck reserved port |
| `nolock` | Disable NFS lock coordination (see Section 2) |
| `tcp` | Use reliable TCP instead of UDP |
| `lookupcache=pos` | Cache only lookups that succeeded, never "not found" results (see Section 2) |

### Step L5: Verify the mount
**Why:** Confirm the mount is live before you rely on it.

```bash
mount -l | grep /localfolder
df -hT /localfolder          # also shows type, capacity and usage
```

### Step L6: Persist across reboots
**Why:** `mount` only changes the running system. `/etc/fstab` is what Linux reads at boot.

```bash
cp /etc/fstab /etc/fstab.bak
vi /etc/fstab
```

Append (use your own share IP):

```text
192.168.0.2:/  /localfolder  nfs  vers=3,timeo=600,noresvport,nolock,tcp,lookupcache=pos  0  0
```

| Field | Value | Meaning |
| --- | --- | --- |
| 1 | `192.168.0.2:/` | Server and export |
| 2 | `/localfolder` | Local mount point |
| 3 | `nfs` | Filesystem type |
| 4 | `vers=3,...` | The same options as the manual mount |
| 5 | `0` | Legacy dump backup: disabled |
| 6 | `0` | No fsck, because this is a network filesystem |

**Unconfirmed, but standard practice:** adding `_netdev` (wait for the network before mounting) and `nofail` (boot even if the share is unreachable) to the options is commonly recommended for network mounts. It was not part of the tested setup.

Test before you reboot. Unmount first, otherwise `mount -a` has nothing to prove:

```bash
umount /localfolder
mount -a                     # no output = success
df -hT /localfolder
```

### Step L7: Create a test file and a subfolder for Windows
**Why:** Confirm read and write access between Linux clients, and prepare a dedicated, writable subfolder for Windows clients (the reason is explained in Section 6).

```bash
echo "Hello from Linux" > /localfolder/test.txt
cat /localfolder/test.txt

mkdir -p /localfolder/win
chmod 777 /localfolder/win
```

> `chmod 777` makes the folder writable by everyone. That is the simplest option for a test and is the setup that was confirmed to work. For real data, consider the narrower alternatives in Section 6.

---

## 5. Windows Server Setup

> Tested on Windows Server 2016 and 2022. Other versions may differ (Section 7).

### Step W1: Install the NFS client feature
**Why:** Windows needs the Client for NFS driver before it can mount anything.

- **GUI:** Server Manager → **Add Roles and Features** → on **Features**, tick **Client for NFS** → install → **restart the ECS** so the driver loads.
- **PowerShell:** `Install-WindowsFeature -Name NFS-Client` installs Client for NFS only.

**Unconfirmed:** the tested setup also installed **Server for NFS** (under File and Storage Services). Only the client is expected to be needed for mounting a share, and whether Server for NFS is required was not tested.

### Step W2: Configure TCP and hard mounts
**Why:** Match Linux's reliable transport and avoid silent write failures during short network interruptions (Section 2).

1. Open **Administrative Tools** → **Services for Network File System (NFS)**.
2. Right-click **Client for NFS** → **Properties**.
3. Set **Transport protocol** to **TCP**, tick **Use hard mounts**, click **OK**.

A command-line equivalent exists (`nfsadmin client config`). Run `nfsadmin client config /?` to see the exact options on your version.

### Step W3: Map the anonymous identity to UID/GID 0
**Why:** By default, Windows presents itself as anonymous (`-2`). Linux-created files with mode `644` belong to `root` (UID `0`), so an anonymous client can read them but not edit them. Mapping the anonymous identity to `0` makes Windows act as the file owner.

Run in **Command Prompt as Administrator**:

```cmd
reg add HKLM\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default /v AnonymousUid /t REG_DWORD /d 0 /f
reg add HKLM\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default /v AnonymousGid /t REG_DWORD /d 0 /f
nfsadmin client stop && nfsadmin client start
```

**Security note:** this makes every Windows user on that server act as `root` on the share. That is convenient for testing and for trusted single-purpose servers, but it is broad. Section 6 lists narrower alternatives. Remount the drive after changing these values.

### Step W4: Mount the subfolder to a drive letter
**Why:** Windows needs a drive letter as its local access point. Mount the **writable subfolder** created in Step L7, not the bare root (Section 6 explains what was observed).

Use **Command Prompt (`cmd.exe`)**:

```cmd
mount -o nolock -o casesensitive=yes 192.168.0.2:/win X:
```

| Option | Purpose |
| --- | --- |
| `nolock` | Disable lock coordination, as on Linux |
| `casesensitive=yes` | Treat file names as case-sensitive like Linux. Without it, Windows treats `File.txt` and `file.txt` as the same name, which can cause collisions on a share that Linux also writes to |

> **Do not use PowerShell for this command.** In PowerShell, `mount` is an alias for `New-PSDrive`, which produces syntax errors. In PowerShell you can call `mount.exe` explicitly instead.

### Step W5: Verify read and write access
**Why:** The mount succeeding does not prove you can edit. Test the exact case that fails by default: editing a file that Linux created.

```cmd
mount                        REM lists active NFS mounts
dir X:\
echo Hello from Windows > X:\win_test.txt
```

Then in File Explorer, open `X:`, open a file created on Linux (mode `644`), edit it and save.

### Step W6: Persist across reboots (unconfirmed)
**Why:** A drive mapped with `mount` is not expected to survive a reboot on its own. This was **not tested**, so verify after a restart. The registry values from Step W3 live in the registry, so they should persist. Only the drive mapping is in question.

First, check whether it already persists. Restart the server, then:

```cmd
mount
dir X:\
```

If `X:` is gone, these are the possible approaches. Each is **unconfirmed**:

| Approach | Command or action | Expected behavior and caveats |
| --- | --- | --- |
| **Scheduled task at logon** | `schtasks /create /tn "Mount SFS Turbo" /sc onlogon /rl highest /delay 0000:30 /tr "cmd /c mount -o nolock -o casesensitive=yes 192.168.0.2:/win X:"` | Runs in the signed-in user's session, so the drive should be visible to that user. The delay gives the network time to come up |
| **Scheduled task at startup** | Same command with `/sc onstart` | Runs before anyone signs in, usually as `SYSTEM`. The drive may exist only in that session and not appear for interactive users, so it suits services running as `SYSTEM` more than people |
| **Map Network Drive in Explorer** | Map `\\192.168.0.2\win` to a drive letter and tick **Reconnect at sign-in** | Simple, but mount options such as `nolock` and `casesensitive` may not carry over, so check them |

Remember the identity mapping from Step W3 applies to all of these, and remount after any change to it.

---

## 6. Cross-Platform Behavior

### Why mount a subfolder instead of the root?

**Confirmed on Windows Server 2016 and 2022:** with the bare root export (`192.168.0.2:/`) mounted to a drive letter, the drive appeared in **This PC** but would not open in File Explorer. On Server 2016 this was still the case with the identity mapping from Step W3 in place. Mounting a subfolder whose permissions were fully open (`192.168.0.2:/win`, mode `777`) opened immediately. On Server 2022, with the registry mapping set, the same subfolder mount allowed full read and write.

**Unconfirmed:** why the root fails. Two things differed between the failing and working mounts: the export path (root vs subfolder) and the folder's permissions (the root's mode and owner vs `777`). Only the combination was tested. One caveat on the permissions explanation: once the identity is mapped to UID `0`, plain permission bits should not block `root`, unless the share's access rules squash root. So permissions alone may not be the full story. Two small tests would separate the variables:

- Mount a subfolder created with a restrictive mode (for example `755`) and see whether it opens.
- Set the root of the share to a permissive mode and retry the root mount.

Until then, treat "mount a permissive subfolder" as a working fix, not an explained one.

### Two separate problems, two separate fixes

| Problem | What fixes it | Evidence |
| --- | --- | --- |
| Drive will not open in Explorer | Mount a **permissive subfolder** (`/win`, mode `777`) | Confirmed on Server 2016 and 2022. The identity mapping alone did not fix the root mount on 2016 |
| Linux-created `644` files cannot be edited from Windows | **Identity mapping** (`AnonymousUid`/`AnonymousGid` = `0`) **or** making the file itself writable (for example `chmod 777`) | Confirmed: both worked, and without either the file stayed read-only |

Neither fix replaces the other. Keep both.

### What changes file editing

Consider a file owned by `root` with mode `644` inside a `777` folder:

| Windows identity | File mode | Can read? | Can edit in place? | Why |
| --- | --- | --- | --- | --- |
| Anonymous `-2` (default) | `644` | Yes | **No** | Not the owner and not in the group, so only the "other" read bit applies |
| Anonymous `-2` | `777` (or any mode with the "other" write bit) | Yes | **Yes** | The "other" write bit now applies to the anonymous identity |
| Mapped to `0` | `644` | Yes | **Yes** | Matches the owner, so the owner's `rw` applies |

The `777` on the folder lets anyone create, delete and rename entries in it. It does not grant write access to the existing file itself. Changing the mode on each file works but must be repeated for every new file, while the identity mapping solves it once.

### Narrower alternatives to mapping everything to root
**Unconfirmed in this setup**, but standard NFS and Linux practice:

| Approach | Idea | Trade-off |
| --- | --- | --- |
| Map `AnonymousUid`/`AnonymousGid` to a specific non-root account's IDs | Windows acts as one ordinary Linux user who owns the shared files | Anything root-owned stays read-only |
| Shared group with group-write on the folder (for example `chmod 2775` plus a common group) | Both sides write via group permission | Needs consistent GIDs on every Linux client |
| Create files with a permissive umask on the Linux side | Files are born group- or world-writable | Weakens permissions everywhere |
| Windows `mount -o fileaccess=...` | Sets the mode for files created from Windows | Does not change the permissions of existing files |
| Proper user mapping (Active Directory or a mapping server) | Real Windows users map to real Linux users | More infrastructure to set up |

Also check the share's access rules in the console. SFS Turbo permission rules may include user and root squashing options, which would change the identity the server applies. Their exact behavior was not tested here.

### Files created from the other side
Files created on Windows while mapped to `0` are owned by `root` on Linux. Without the mapping they are owned by the anonymous ID, which non-root Linux users typically cannot modify. Decide which identity should own shared files before you populate the share.

---

## 7. What May Differ by OS and Version

| Area | Linux | Windows Server | Status |
| --- | --- | --- | --- |
| NFS client | `nfs-utils` (yum/dnf) or `nfs-common` (apt) | **Client for NFS** feature, restart required | Confirmed commands |
| Mount tool | `mount -t nfs -o ...` | `mount.exe` in `cmd.exe` | Confirmed |
| Shell caveat | None | PowerShell aliases `mount` to `New-PSDrive` | Confirmed |
| Local access point | Any empty folder | A free drive letter | Confirmed |
| Identity | Native UID/GID | Anonymous `-2` unless mapped | Confirmed on 2016, mapping confirmed working on 2022 |
| Bare root export | Mounts and works | Does not open in Explorer | Confirmed on 2016 and 2022 |
| Permissive subfolder (`777`) | Works | Opens and allows read/write with the mapping set | Confirmed on 2016 and 2022 |
| Case sensitivity | Native | Needs `casesensitive=yes` | Confirmed option |
| NFS version | Newer clients may negotiate other versions unless `vers=3` is set | Client for NFS supports NFSv3 | Unconfirmed for your image |
| Mount persistence | `/etc/fstab` | Needs extra setup (Step W6) | Linux confirmed, Windows untested |
| Drive mapping scope | n/a | Windows may keep mappings separate per logon session, including elevated vs standard sessions | Unconfirmed for NFS here |
| Other Windows versions | n/a | 2019 and Windows desktop editions were not tested | Not verified |

---

## 8. Quick Reference

**Linux**

```bash
sudo yum -y install nfs-utils bind-utils        # or: sudo apt update && sudo apt install -y nfs-common
mkdir -p /localfolder
mount -t nfs -o vers=3,timeo=600,noresvport,nolock,tcp,lookupcache=pos 192.168.0.2:/ /localfolder
df -hT /localfolder
mkdir -p /localfolder/win && chmod 777 /localfolder/win
# persist: add the fstab line from Step L6, then:
umount /localfolder && mount -a && df -hT /localfolder
```

**Windows (Command Prompt as Administrator)**

```cmd
reg add HKLM\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default /v AnonymousUid /t REG_DWORD /d 0 /f
reg add HKLM\SOFTWARE\Microsoft\ClientForNFS\CurrentVersion\Default /v AnonymousGid /t REG_DWORD /d 0 /f
nfsadmin client stop && nfsadmin client start
mount -o nolock -o casesensitive=yes 192.168.0.2:/win X:
dir X:\
```

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Network path not found` when mounting | A stray template character (such as `!`) in the address | Use only the clean export path, for example `192.168.0.2:/win`. **Confirmed** |
| Mount times out or hangs | Security group or route blocks NFS ports, or the client is in a different VPC | Check the security group rules and connectivity (Section 2). **Likely** |
| `X:` shows in **This PC** but will not open | Bare root export mounted on Windows | Mount a permissive subfolder (`/win`). **Confirmed fix on 2016 and 2022, cause unconfirmed** |
| Linux-created files open as read-only or give Access Denied on Windows | Windows presents as anonymous `-2` and the file is `644` | Map `AnonymousUid`/`AnonymousGid` (Step W3), or make the file writable (`chmod 777`). **Confirmed** |
| `Network Error 85` or `umount` fails when remounting | The drive letter is still held by a stale mapping | Run `net use X: /delete /y`, in both an Administrator and a standard Command Prompt. **Confirmed** |
| A drive remains visible and accessible after unmounting, sometimes with a red cross | A leftover mapping, possibly from the other (elevated or standard) session, or a cached Explorer entry | Delete the mapping in both session types, run `nfsadmin client stop && nfsadmin client start`, and reboot if it persists. **Cause unconfirmed** |
| `mount` syntax errors on Windows | Running in PowerShell | Use `cmd.exe` or `mount.exe`. **Confirmed** |
| Windows drive missing after a reboot | The mapping does not persist by itself | See Step W6. **Unconfirmed** |
| A file created on one ECS is not visible on another for a moment | Client-side lookup caching | Use `lookupcache=pos` (Step L4) |
| File locks do not work across servers | `nolock` disables lock coordination | Remove `nolock` only if your application needs shared locks, and test first. **Unconfirmed** |

---

## 10. Not Yet Verified

Open questions worth testing with one variable changed at a time:

- Why the bare root export does not open on Windows while a permissive subfolder does. Separate the export path from the folder permissions (Section 6) and check the share's squash settings.
- Whether the Windows mapping survives a reboot, and which approach in Step W6 works best.
- Whether **Server for NFS** is needed on Windows for mounting, or only Client for NFS.
- The exact cause of a drive staying accessible after unmounting.
- Behavior on Windows Server 2019, Windows desktop editions, and other Linux distributions.

---

## 11. Cleanup

**Linux**

```bash
umount /localfolder
vi /etc/fstab          # remove the share's line
```

**Windows**

```cmd
umount X:
net use X: /delete /y
schtasks /delete /tn "Mount SFS Turbo" /f      REM only if you created the task in Step W6
```

Optionally remove the `AnonymousUid` and `AnonymousGid` registry values if you no longer want Windows acting as `root`, then restart the NFS client.

**Console:** delete test files you no longer need. If you created the SFS Turbo file system only for testing, **delete it**. A provisioned file system keeps billing while idle.