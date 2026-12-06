# Persistent Swap on Stock ASUSWRT Firmware

A clean workaround to automatically enable a Linux swap partition (or swap file) on boot using **stock ASUSWRT firmware**, without flashing custom firmware like Asuswrt-Merlin.

## Why This Is Needed

When transferring large files over **Samba (SMB)** or **FTP** to an external USB SSD/HDD connected to an ASUS router, the Linux kernel caches incoming write buffers in RAM faster than they can be flushed to USB storage. On routers with limited RAM (e.g., 512 MB) and no default swap space, heavy file transfers quickly trigger an **Out-Of-Memory (OOM)** condition, causing the router to freeze or reboot.

### Challenges on Stock Firmware

1. **No JFFS custom scripts:** Stock ASUSWRT does not execute `/jffs/scripts/post-mount`.

2. **Blocked NVRAM hooks:** Modern stock firmware versions ignore `nvram set script_usbmount=...` for security reasons.

3. **`asusware` service filtering:** Even if you initialize the `asusware` environment on the USB drive, the startup manager (`app_init_run.sh`) only runs `init.d` scripts that belong to registered packages with `Enabled: yes` inside `lib/ipkg/info/*.control`.

### The Solution

1. Format the primary data partition as native **`ext4`** (eliminates CPU/RAM overhead caused by proprietary NTFS/exFAT drivers).

2. Use a dedicated **`swap` partition** (or swap file) and lower `vm.swappiness` to `10`.

3. Bootstrap the `asusware` directory structure once via **Download Master** (which can be completely uninstalled after creating our custom package).

4. Register a dummy **`swap.control`** package metadata file (and `swap.list`) in `ipkg/info/` so the stock firmware natively executes our **`S99swap`** init script on every boot.

## Prerequisites

* An ASUS router running **stock ASUSWRT firmware** with **SSH enabled** (*Administration -> System -> Enable SSH*).

* An external USB drive connected to the router with:

  * **Partition 1 (`/dev/sda1`):** Formatted as `ext4` (labeled `data`, mounted at `/tmp/mnt/data`).

  * **Partition 2 (`/dev/sda2`):** Formatted as `linux-swap` (e.g., 1–2 GB).

## Step-by-Step Setup

### 1. Prepare Partitions (Optional)

If your drive is not yet partitioned/formatted, you can prepare it on a Linux machine (or directly via SSH on the router after unmounting):

```bash
# Format main data partition as ext4
mkfs.ext4 -L data /dev/sda1

# Initialize the swap partition
mkswap /dev/sda2
```

*(Note: After connecting an `ext4` drive, you may need to re-save Samba/FTP folder permissions in the router's Web UI or run `chmod -R 777 /tmp/mnt/data` via SSH).*

### 2. Initialize the `asusware` Environment

To make the router automatically mount and execute services from your USB drive at boot:

1. Open the router Web UI and go to **USB Application -> Download Master**.

2. Click **Install** and select your USB drive (`/tmp/mnt/data`). This creates the `/tmp/mnt/data/asusware.arm/` directory structure.

*(Note: Keep Download Master installed until you complete Steps 3 and 4 so its uninstaller does not remove the newly created `asusware.arm` directory tree).*

### 3. Create the Startup Script (`S99swap`)

Connect to your router via SSH and create `/tmp/mnt/data/asusware.arm/etc/init.d/S99swap`:

```bash
cat << 'EOF' > /tmp/mnt/data/asusware.arm/etc/init.d/S99swap
#!/bin/sh

ENABLE_LOG=0
LOG_FILE="/tmp/mnt/data/asusware.arm/etc/init.d/swap.log"

log() {
    if [ "$ENABLE_LOG" = "1" ]; then
        echo "[$(date)] $1" >> "$LOG_FILE"
    fi
}

run_logged() {
    if [ "$ENABLE_LOG" = "1" ]; then
        "$@" >> "$LOG_FILE" 2>&1
    else
        "$@" >/dev/null 2>&1
    fi
}

log "Called with arg: [$1]"

if [ "$1" = "stop" ]; then
    log "Stopping swap..."
    run_logged /sbin/swapoff /dev/sda2
    log "swapoff exit code: $?"
elif [ "$1" = "start" ] || [ "$1" = "restart" ] || [ -z "$1" ]; then
    log "Starting swap (sleeping 3s)..."
    sleep 3
    if [ -b /dev/sda2 ]; then
        log "/dev/sda2 found, running swapon..."
        run_logged /sbin/swapon /dev/sda2
        log "swapon exit code: $?"
        echo 10 > /proc/sys/vm/swappiness
        log "swappiness set to $(cat /proc/sys/vm/swappiness)"
    else
        log "ERROR: /dev/sda2 not found!"
    fi
else
    log "Unhandled argument: [$1]"
fi
EOF

chmod 755 /tmp/mnt/data/asusware.arm/etc/init.d/S99swap
```

*(Tip: Set `ENABLE_LOG=1` while debugging to trace boot arguments such as `start`, `stop`, or `firewall-start` in `swap.log`).*

### 4. Register the Package Metadata (`swap.control` & `swap.list`)

Stock ASUSWRT ignores standalone scripts in `init.d` during boot unless they match an enabled package in `lib/ipkg/info/`. Create `swap.control` and `swap.list` to properly register `S99swap` in `ipkg`:

```bash
cat << 'EOF' > /tmp/mnt/data/asusware.arm/lib/ipkg/info/swap.control
Package: swap
Architecture: arm
Priority: optional
Section: net
Version: 1.0.0
OptionalUtility: 1.0.0.1+
Maintainer: local
Source: http://127.0.0.1/
URL: http://127.0.0.1/
Description: Custom swap partition activation
Depends: 
Suggests: 
Conflicts: 
Enabled: yes
EOF

echo "/opt/etc/init.d/S99swap" > /tmp/mnt/data/asusware.arm/lib/ipkg/info/swap.list
```

*(Note: Ensure the `Package:` name `swap` matches the suffix of your `S99swap` script, and check your architecture folder name — `asusware.arm` on ARM-based routers).*

### 5. Clean Up Download Master

Once `S99swap`, `swap.control`, and `swap.list` are in place:

1. Go back to **USB Application -> Download Master** in the router Web UI and click **Uninstall**.

2. The uninstaller removes Download Master and its dependencies (`asuslighttpd`, etc.) to free up disk space and RAM, while leaving your `asusware.arm` structure and custom `swap` package intact.

## Verification

Reboot the router to verify persistence:

```bash
reboot
```

After the router boots back up, reconnect via SSH and check active memory and swap:

```bash
free -m
cat /proc/swaps
cat /proc/sys/vm/swappiness
```

Expected output:

* `free -m` shows your swap partition size under the `Swap:` row.

* `cat /proc/swaps` lists `/dev/sda2` as an active `partition`.

* `cat /proc/sys/vm/swappiness` outputs `10`.
