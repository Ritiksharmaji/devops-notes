# File systems, disks and disk scheduling

> Part of **Operating systems** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## From disk to folder

```text
disk (/dev/nvme0n1) -> partition (/dev/nvme0n1p1) -> file system (ext4) -> mounted at a folder (/)
```

- A **disk** is only a long row of blocks.
- A **partition** is a part of it. With **LVM** you get flexible volumes instead of fixed partitions.
- A **file system** gives names, folders and permissions.
- **Mounting** connects a file system to a folder. Linux has one tree that starts at `/`; there are no letters like `C:`.

| File system | Used for |
|---|---|
| **ext4** | Default on Ubuntu and Debian |
| **XFS** | Default on RHEL and Amazon Linux. Can grow; plan as if it can never shrink |
| **Btrfs**, **ZFS** | Snapshots, checksums |
| **tmpfs** | In RAM, empty after restart |
| **overlay** | Layers of container images |
| **NFS** (AWS EFS) | Over the network, for many servers |
| **NTFS**, **FAT32/exFAT** | Windows; USB sticks and boot partitions |

ext4 and XFS keep a **journal**: they write down a change first. After a power cut they repair themselves in seconds.

## How full is it?

```bash
df -hT / /dev/shm              # file systems: size, type, use
mkdir -p data/logs data/img
head -c 3000000 /dev/zero > data/logs/app.log
head -c 1000000 /dev/zero > data/img/a.png
du -sh data/* | sort -rh       # which folder is big
```

```text
Filesystem     Type     Size  Used Avail Use% Mounted on
overlay        overlay   20G  2.7G   16G  15% /
shm            tmpfs     64M     0   64M   0% /dev/shm
2.9M	data/logs
984K	data/img
```

`df` asks the file system, `du` adds up the files. To find what fills a server, go down step by step:

```bash
sudo du -xh --max-depth=1 /usr 2>/dev/null | sort -rh | head -4
```

```text
336M	/usr
221M	/usr/lib
60M	/usr/bin
41M	/usr/share
```

`-x` stays in one file system, so `/proc` and network drives are left out. Usual suspects: `/var/log`, `/var/lib/docker`, old kernels in `/boot`, backups in `/home`.

## Inodes

A file has two parts: the **inode** (owner, permissions, times, where the blocks are) and the data. The **name** is not in the inode; it is in the folder, as a link from name to inode number.

```bash
cd data
echo "config v1" > app.conf
ln app.conf hard.conf          # hard link: second name, same inode
ln -s app.conf soft.conf       # symbolic link: a small file with a path
ls -li *.conf | awk '{print $1, $2, $3, $10, $11, $12}'
rm app.conf
cat hard.conf
cat soft.conf 2>&1 || true
```

```text
807897 -rw-r--r-- 2 app.conf  
807897 -rw-r--r-- 2 hard.conf  
807898 lrwxrwxrwx 1 soft.conf -> app.conf
config v1
cat: soft.conf: No such file or directory
```

The first number is the inode, the third column counts the names. `rm` removes only a **name**; the data goes when no name is left and no program has the file open.

| | Hard link | Symbolic link |
|---|---|---|
| Points to | The inode | A path |
| Works after the original name is gone | Yes | No (broken link) |
| Across file systems | No | Yes |
| To a folder | No | Yes |
| Use | Backups that share files | `current -> releases/42`, nginx `sites-enabled` |

Two famous problems come from here:

**1. "No space left on device" but `df -h` shows free space.** The inodes are used up by millions of tiny files (sessions, mail, cache). ext4 fixes their number when it is created. Check with `df -i`:

```bash
df -i / | awk '{print $2, $3, $4, $5}' | column -t
```

```text
Inodes   IUsed  IFree    IUse%
1310720  58371  1252349  5%
```

**2. You deleted a big log, but the disk is still full.** A program still has it open:

```bash
cd ~/work
head -c 20000000 /dev/zero > big.log
tail -f big.log > /dev/null &
T=$!
sleep 0.5
rm big.log
lsof -p $T 2>/dev/null | grep deleted | awk '{print $1, $7, $9, $10}'
kill $T
```

```text
tail 20000000 /home/asha/work/big.log (deleted)
```

Find all with `sudo lsof +L1`. Restart the program, or empty the file instead of deleting it: `truncate -s 0 big.log`.

## Add a disk to a server

For example, a new EBS volume on EC2. **`mkfs` deletes everything on the disk, so check the name with `lsblk` first.**

```bash
# no-run  (needs a real extra disk)
lsblk -f                                   # the new disk has no FSTYPE
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
sudo blkid /dev/nvme1n1                    # shows the UUID
echo 'UUID=<uuid> /data ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo findmnt --verify                      # check fstab BEFORE you restart
sudo mount -a
```

Use the **UUID**, because names like `/dev/nvme1n1` can change. `nofail` lets the server start even if the disk is missing.

When you made a cloud disk bigger, the partition and the file system must grow too:

```bash
# no-run  (needs a real server)
sudo growpart /dev/nvme0n1 1
sudo resize2fs /dev/nvme0n1p1              # ext4
sudo xfs_growfs /                          # XFS
```

## Is the disk slow?

| Word | Meaning | Matters for |
|---|---|---|
| **IOPS** | Operations per second | Databases (small random reads) |
| **Throughput** | MB per second | Backups, logs, video |
| **Latency** | Time for one operation | Everything |

```bash
# no-run  (iostat is in the package sysstat, iotop in iotop)
iostat -xz 1        # r_await / w_await: ms per operation, %util
sudo iotop -o       # which process reads and writes
```

Cloud disks have limits. When a volume reaches its IOPS, the wait time jumps although your code did not change. For SSDs, `%util` near 100 does not always mean "full", because they do many things at once; look at the waiting time.

Writing goes to the cache in RAM first and to the disk later. A program that must be sure calls `fsync`. Databases do this at every commit; so slow disks make slow commits.

## Disk scheduling in brief

A hard disk has a moving **head**. The time to move it (**seek time**) is the slow part, so the order of requests matters. This is the classic exam topic:

| Algorithm | Rule | Note |
|---|---|---|
| **FCFS** | In order of arrival | Fair, much movement |
| **SSTF** | Nearest first | Good average; far requests may starve |
| **SCAN** | Go to one end, then back, like an elevator | |
| **C-SCAN** | Go to the end, jump back to the start, again in one direction | More even waiting times |
| **LOOK / C-LOOK** | Like SCAN / C-SCAN, but turn at the last request | Less movement |

Head at 50, requests 95, 45, 62, 10, 20:

```bash
python3 - <<'PY'
start, req = 50, [95, 45, 62, 10, 20]
def moved(order):
    pos, total = start, 0
    for r in order: total += abs(r - pos); pos = r
    return total
def sstf():
    left, pos, order = req[:], start, []
    while left:
        pos = min(left, key=lambda r: abs(r - pos)); left.remove(pos); order.append(pos)
    return order
up   = sorted(r for r in req if r >= start)
down = sorted((r for r in req if r < start), reverse=True)
for name, order in [("FCFS", req), ("SSTF", sstf()), ("LOOK", up + down)]:
    print(f"{name}  {order}  moved {moved(order)}")
PY
```

```text
FCFS  [95, 45, 62, 10, 20]  moved 174
SSTF  [45, 62, 95, 20, 10]  moved 140
LOOK  [62, 95, 45, 20, 10]  moved 130
```

**Today:** an SSD has no head, so this order saves nothing. Linux lets you choose a scheduler per disk: `none` (common for NVMe), `mq-deadline`, `bfq`, `kyber`. You see it with `cat /sys/block/nvme0n1/queue/scheduler`. In a cloud VM you almost never need to change it.

## Exam words

- **File allocation**: *contiguous* (all blocks in a row), *linked* (each block points to the next), *indexed* (one index with all block numbers; inodes work like this). ext4 stores **extents**: "from block X, N blocks".
- **Free space**: a *bitmap* (one bit per block) or a list of free blocks.

## Common mistakes

- A wrong line in `/etc/fstab` without `nofail`: the server hangs at the next start. Run `sudo findmnt --verify`.
- `rm` on a log that is still open. Use **logrotate**; see [Linux](../05-linux/README.md).
- No alarm for disk space. A full disk stops databases and logins. Alarm at 80%, for inodes too.
- Data on the root disk of a server that Auto Scaling can delete.

---
← [Memory management](06-memory-management.md) | [Section overview](README.md) · [Quick view](notes.md) | [Virtualization](08-virtualization.md) →

---
← [Memory management](06-memory-management.md) | [Section overview](README.md) · [Quick view](notes.md) | [Virtualization](08-virtualization.md) →
