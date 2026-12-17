# Initialize, Mount and Expand an EVS Disk on Linux

A simple guide for attaching an Elastic Volume Service (EVS) data disk to a Linux ECS on Huawei Cloud. It explains what each command is for, not just what to type, so you can adapt when the situation differs.

**Covers:** new disk setup, disks restored from snapshots, persistence across reboots, expanding a disk, and why you can't "stack" disks on one folder.

---

## 1. The Big Picture

When you attach a new EVS disk in the console, Linux sees a **raw block of numbered storage** and nothing else. There are no folders, no filenames, and nowhere to put a file. Making it usable is a story in four layers, each one answering a question the layer below can't:

```text
 Files and folders        report.pdf, logs/, app/        ← what you actually use
 ──────────────────────────────────────────────────
 Mount point              /mnt/data                      "Where in the folder tree does it appear?"
 Filesystem               ext4 / xfs                     "How are names, folders and permissions tracked?"
 Partition                /dev/vdb1                      "Which part of the disk is ours to use?"
 Block device (disk)      /dev/vdb                       "Is there a disk at all?"
 ──────────────────────────────────────────────────
 EVS volume               virtual disk on Huawei's storage
```

Every command in this guide builds one layer, working from the bottom up. If you remember the questions above, you can reconstruct the commands.

**The whole algorithm in one view:**

```text
Is the disk new/empty, or restored from a snapshot / used before?
│
├── NEW (no filesystem) ──► 1 Discover → 2 Partition → 3 Refresh → 4 Format
│                              → 5 Mount point → 6 Mount → 7 Persist (fstab)
│
└── RESTORED / HAS DATA ──► 1 Discover → 5 Mount point → 6 Mount → 7 Persist (fstab)
                               (skip 2, 3, 4: they would wipe your data)
```

| # | Step | The question it answers |
| --- | --- | --- |
| 1 | **Discover** | Does Linux see the disk, and is it empty? |
| 2 | **Partition** | Where does the usable area begin and end? |
| 3 | **Refresh** | Has the kernel noticed the new partition? |
| 4 | **Format** | How will files be stored and found? |
| 5 | **Create mount point** | Which folder will lead into the disk? |
| 6 | **Mount** | Can I read and write files now? |
| 7 | **Persist** | Will it still be there after a reboot? |

---

## 2. The Building Blocks Explained

### Block device
The disk as the kernel sees it: a long run of fixed-size blocks you can read or write by number, with no concept of files. Examples: `/dev/vdb` (disk), `/dev/vdb1` (partition).

**Naming depends on the ECS disk mode.** VBD mode shows `/dev/vdb`, `/dev/vdc`. SCSI mode shows `/dev/sdb`, `/dev/sdc`. `vda`/`sda` is the system disk. This guide uses `/dev/vdb`. **Always confirm yours with `lsblk` first.**

### Partition (and the partition table)
A partition is a **named slice of a disk**. The slices are recorded in a small **partition table** at the start of the disk. Each entry holds a start sector, an end sector and a type.

- **Why partition a single data disk at all?** It isn't strictly required, since you can format the whole disk. But partitions are the convention, tools expect them, and they let you split a disk later.
- **MBR vs GPT:** MBR is the older table format and cannot address more than **2 TiB**. GPT removes that limit. Use GPT for any disk over 2 TiB.
- **The end sector is a fixed number.** If the disk later grows, the partition does **not** grow with it. Remember this for the expansion section.

### Filesystem
A filesystem is the **bookkeeping structure written onto a partition** that turns raw blocks into files and folders. It records:

- which names exist and which blocks hold each file's data (the directory entries and **inodes**),
- which blocks are free or used,
- permissions, owners and timestamps,
- (on ext4 and xfs) a **journal**, a log of pending changes that keeps the filesystem consistent after a crash.

Without a filesystem, a partition is just numbered blocks. With one, it can store `/mnt/data/report.pdf`. Common choices are **ext4** (the safe default) and **xfs** (strong with big files and big disks).

### Mount point
Linux has **one folder tree** starting at `/`, with no drive letters like `D:`. To use another filesystem, you **graft it onto an empty folder** in that tree. That folder is the mount point, and everything in the filesystem then appears under it.

> Mounting onto a folder that already has files **hides** them until you unmount. Always use an empty folder.

### UUID
A unique ID generated when a filesystem is created. Device names (`/dev/vdb`) can change between boots, but the UUID stays with the filesystem, so it's the reliable way to refer to a disk in `/etc/fstab`.

---

## 3. Prerequisites

- The EVS disk is created **in the same AZ** as the ECS and **attached** to it in the console.
- You have root access (`sudo -i` or run commands with `sudo`).
- Steps 2 to 4 are **destructive**. Be certain you are targeting the right device.

---

## 4. Step-by-Step

### Step 1: Discover the disk
**Why:** Before changing anything, find out what Linux sees and whether the disk already holds a filesystem.

```bash
lsblk -f
```

- Match the disk by **size**, not by assumption. The new disk is usually the one with no partitions and no mount point.
- **`FSTYPE` empty → raw disk** → continue with Step 2.
- **`FSTYPE` shows `ext4`/`xfs` → already formatted** (e.g. restored from a snapshot) → **skip to Step 5**.

Other options:

```bash
lsblk        # clean tree view of disks and partitions
fdisk -l     # detailed view: sizes, sector counts, partition table type
```

---

### Step 2: Partition the disk
**Why:** Define the usable area. This writes the partition table (`/dev/vdb` → `/dev/vdb1`).

**Option A: `fdisk` (interactive, MBR, disks up to 2 TiB)**

```bash
fdisk /dev/vdb
```

| Input | Meaning |
| --- | --- |
| `n` | **New** partition |
| `p` | **Primary** partition (standard for a single-partition data disk) |
| `1` | Partition **number** → creates `/dev/vdb1` |
| Enter | **First sector**: accept default (usually `2048`) |
| Enter | **Last sector**: accept default (uses the whole disk) |
| `p` | **Print** the table and check size/layout before saving |
| `w` | **Write** to disk and exit (nothing is saved until you do this; `q` quits without saving) |

**Option B: `parted` (non-interactive, GPT, required for disks over 2 TiB)**

```bash
parted /dev/vdb --script mklabel gpt mkpart primary 0% 100%
```

**Option C: skip partitioning and format the whole disk**

Run `mkfs` directly on `/dev/vdb`. It's simpler, and expansion is easier later because there is no partition to grow. The trade-off is that it's less conventional and some tools expect partitions. Pick one approach and stay consistent.

---

### Step 3: Refresh the kernel's view
**Why:** The kernel reads the partition table once, when it first sees the disk. After you change it, the kernel needs to be told.

```bash
partprobe /dev/vdb
lsblk            # confirm vdb1 now appears under vdb
```

If `partprobe` isn't installed or doesn't work: `partx -u /dev/vdb`.

---

### Step 4: Format with a filesystem
**Why:** Build the bookkeeping structure from Section 2 onto the partition. **This erases anything on it.**

```bash
mkfs -t ext4 /dev/vdb1
```

| Filesystem | Command | Grow later with | Notes |
| --- | --- | --- | --- |
| **ext4** | `mkfs -t ext4 /dev/vdb1` | `resize2fs` | Default choice, widely supported, can grow and shrink |
| **xfs** | `mkfs.xfs /dev/vdb1` | `xfs_growfs` | Strong with large files and big disks, **cannot shrink** |

Optional label for easier identification: `mkfs -t ext4 -L appdata /dev/vdb1`.

---

### Step 5: Create the mount point
**Why:** You need an empty folder to graft the filesystem onto.

```bash
mkdir -p /mnt/data
```

The name is arbitrary (`/mnt/data`, `/data`, `/var/lib/app`).

---

### Step 6: Mount and verify
**Why:** Graft the filesystem onto the folder, then confirm it is live with the expected capacity.

```bash
mount /dev/vdb1 /mnt/data
df -Th /mnt/data
```

`-T` shows the filesystem type. `-h` prints sizes in powers of 1024, while `-H` uses powers of 1000 (so `-H` shows slightly larger numbers).

A mount done this way **disappears on reboot**. Continue to Step 7.

---

### Step 7: Persist across reboots (`/etc/fstab`)
**Why:** `mount` only changes the running system. `/etc/fstab` is the list Linux reads at boot to decide what to mount.

Use the **UUID** rather than `/dev/vdb1`, because device names can shift between boots.

```bash
blkid /dev/vdb1                    # copy the UUID from the output
cp /etc/fstab /etc/fstab.bak       # safety net
vi /etc/fstab
```

Append (use **your** UUID):

```text
UUID=8493dccb-1a8c-4225-8e9c-84eb1243cf23  /mnt/data  ext4  defaults,nofail  0  2
```

| Field | Value | Meaning |
| --- | --- | --- |
| 1 | `UUID=...` | Which filesystem |
| 2 | `/mnt/data` | Where to mount it |
| 3 | `ext4` | Filesystem type (use `xfs` for xfs) |
| 4 | `defaults,nofail` | Standard read/write options. **`nofail` lets the server boot even if the disk is missing** (e.g. detached) |
| 5 | `0` | Legacy `dump` backup: disabled |
| 6 | `2` | fsck order. `1` is for the root filesystem, `2` for others, `0` to skip (use `0` for xfs) |

**Test before you reboot.** A bad fstab line can leave the server stuck in emergency mode:

```bash
umount /mnt/data
mount -a                    # mounts everything in fstab; no output = success
df -Th /mnt/data            # should show the disk mounted again
findmnt --verify            # optional: syntax check of fstab
```

---

## 5. A Disk Restored from a Snapshot (Mount Only)

A snapshot is a **block-for-block copy**. The restored disk already contains the partition table, the filesystem and your data, which means layers 2 to 4 of the story are already built.

**Do not run `fdisk`, `parted` or `mkfs` on it.** Formatting overwrites the filesystem and permanently destroys the restored data.

```bash
lsblk -f                           # find it; FSTYPE should already be set
mkdir -p /mnt/restored
mount /dev/vdc1 /mnt/restored      # adjust device name
df -Th /mnt/restored
```

Then persist it with Step 7 if needed.

**Gotcha: duplicate UUIDs.** A disk restored from a snapshot of a disk that is *still attached to the same server* carries the **same UUID** as the original.

- **xfs** refuses to mount a duplicate UUID. Use `mount -o nouuid /dev/vdc1 /mnt/restored`.
- **ext4** mounts, but a UUID-based fstab entry becomes ambiguous. Give the copy a new UUID with `tune2fs -U random /dev/vdc1`.

---

## 6. Expanding a Disk

### What actually happens

An EVS volume is a **virtual disk**. It is not one physical drive but a volume carved out of a large, shared, distributed storage pool, with its data spread (and replicated) across many physical drives. The size the VM sees is largely **metadata**: a number the storage layer reports for that virtual disk. Huawei doesn't publish the internals, but this is the general model for cloud block storage.

That's why expansion is quick. When you expand the volume in the console:

1. The storage layer allocates more backing capacity.
2. The reported size of the virtual disk increases.
3. The VM sees a **bigger block device**. If `lsblk` still shows the old size, rescan the disk (for example `echo 1 > /sys/class/block/vdb/device/rescan` on SCSI-attached disks).

**That is all the console does.** It makes layer 1 bigger. Everything above it was built for the old size and does not know about the extra space:

```text
After console expansion (10 GB → 20 GB):

 Filesystem      still sized for 10 GB      ← you must grow this
 Partition       still ends at 10 GB        ← you must grow this
 Block device    now 20 GB                  ← done by the console
```

The partition's end sector is a fixed number in the partition table, so even a partition that fills the *whole* old disk doesn't stretch on its own. You grow from the bottom up: partition first, then filesystem.

> EVS disks can only be expanded, never shrunk. Expansion of attached disks is supported in most cases. Follow the console prompts for your disk type.

### What to run depends on your layout

| Your layout | After expanding in the console, run |
| --- | --- |
| Partition + ext4 | `growpart` → `resize2fs` |
| Partition + xfs | `growpart` → `xfs_growfs` |
| No partition (whole disk formatted), ext4 or xfs | `resize2fs` or `xfs_growfs` only |
| LVM on a partition | `growpart` → `pvresize` → `lvextend -r` |
| LVM on the whole disk | `pvresize` → `lvextend -r` |

### Commands (partition + ext4/xfs)

```bash
lsblk                                  # confirm the disk shows the new size
# growpart comes from cloud-utils-growpart (RHEL family) / cloud-guest-utils (Debian family)
growpart /dev/vdb 1                    # note the space between device and partition number
resize2fs /dev/vdb1                    # ext4: takes the device
# xfs_growfs /mnt/data                 # xfs: takes the mount point, not the device
df -Th /mnt/data                       # verify the new capacity
```

- `growpart` moves the partition's end sector out to the end of the disk. It only works if the free space is directly after the partition.
- The filesystem grows **while mounted**, with no downtime.
- **MBR limit:** if the disk uses MBR, the partition can't use space beyond 2 TiB. Convert to GPT before growing past that size.

---

## 7. Can Multiple Disks Share One Folder?

**No, not with a plain `mount`.**

Mounting `/dev/vdc1` onto `/mnt/data` while `/dev/vdb1` is already mounted there does **not** combine their space. The new mount **overlays** the old one. The first disk's files are hidden (not deleted) until you `umount /dev/vdc1`.

A filesystem lives on **one** block device. To get one folder backed by several disks, you need a pooling layer **underneath** the filesystem. That layer is LVM.

**Or skip the problem:** on Huawei Cloud, it is often simpler to expand the single EVS disk (Section 6) than to manage several disks.

### LVM (Logical Volume Manager) explained

LVM inserts a flexible layer between the disks and the filesystem. It has three building blocks:

| Block | What it is | Analogy |
| --- | --- | --- |
| **PV** (Physical Volume) | A disk or partition that has been prepared for LVM | A bucket of water |
| **VG** (Volume Group) | A pool made from one or more PVs | A tank all the buckets are poured into |
| **LV** (Logical Volume) | A usable "virtual partition" carved from the pool. This is what you format and mount | A cup filled from the tank |

```text
/dev/vdb ─┐                          ┌─ datalv ──► mkfs ──► mount /mnt/data
          ├──► VG: datavg (30 GB) ───┤
/dev/vdc ─┘                          └─ (free space for more LVs)
   PVs                  pool                    LVs
```

Inside a VG, space is divided into fixed-size chunks called **physical extents** (4 MiB by default). An LV is simply a list of extents, and they can come from different PVs. That is how one LV can be larger than any single disk and how it can grow later.

**Create it (two new 10 GB disks → one 20 GB folder):**

```bash
pvcreate /dev/vdb /dev/vdc                 # 1. label the disks as PVs (overwrites their start, so destructive)
vgcreate datavg /dev/vdb /dev/vdc          # 2. pool them into a VG named "datavg"
lvcreate -l 100%FREE -n datalv datavg      # 3. create LV "datalv" using all free space
mkfs -t ext4 /dev/datavg/datalv            # 4. format the LV, not the raw disks
mkdir -p /mnt/data
mount /dev/datavg/datalv /mnt/data         # 5. mount the LV
```

- `-l 100%FREE` uses all remaining extents. For a fixed size use `-L 15G`.
- `-n datalv` is the LV's name. The device is available as `/dev/datavg/datalv` (also `/dev/mapper/datavg-datalv`).
- For fstab, use the LV's UUID from `blkid /dev/datavg/datalv`, exactly as in Step 7.

**Inspect it:**

```bash
pvs     # physical volumes and which VG they belong to
vgs     # volume groups: total and free space
lvs     # logical volumes and their sizes
lsblk   # shows the whole stack as a tree
```

**Grow it by adding a disk:**

```bash
pvcreate /dev/vdd                               # prepare the new disk
vgextend datavg /dev/vdd                        # add it to the pool
lvextend -r -l +100%FREE /dev/datavg/datalv     # grow the LV; -r also grows the filesystem
```

`-r` (`--resizefs`) runs `resize2fs` or `xfs_growfs` for you. Without it, you'd extend the LV and then resize the filesystem manually.

**Grow it by expanding an EVS disk that is already a PV:**

```bash
growpart /dev/vdb 1                              # only if the PV is a partition
pvresize /dev/vdb                                # tell LVM the PV is bigger (use /dev/vdb1 if the PV is the partition)
lvextend -r -l +100%FREE /dev/datavg/datalv
```

**Remove it (reverse order):**

```bash
umount /mnt/data
lvremove /dev/datavg/datalv
vgremove datavg
pvremove /dev/vdb /dev/vdc
```

**Trade-offs:**

- A default LV is **linear**: it fills one disk, then the next. If a disk is lost, the LV is damaged.
- LVM does not add redundancy, but EVS already replicates data