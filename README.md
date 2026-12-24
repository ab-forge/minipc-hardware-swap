# Mini PC Hardware Swap & BitLocker Data Recovery

My [Origimagic A1 mini PC](https://www.amazon.com/dp/B0FFSKS1K3) died out of nowhere, but its modular parts (32 GB of DDR5 SO-DIMM RAM, a 1 TB PCIe Gen4 NVMe SSD, and an Intel AX210 Wi-Fi 6E card) were still fine. Instead of paying twice for memory and storage on another prebuilt, I picked up a barebones [Minisforum UM870 Slim](https://www.amazon.com/dp/B0DTHCR5KM) and moved the internals over. From there I booted an Ubuntu Live USB (`toram` + `nomodeset`) to unlock the BitLocker drive, mount the dirty NTFS volume read-only, and pull my files off before wiping the machine to NixOS.

![Origimagic A1 (left) next to the replacement Minisforum UM870 Slim (right)](pics/01-chassis-comparison.jpg)

## Hardware Overview

| Component | Dead: [Origimagic A1](https://www.amazon.com/dp/B0FFSKS1K3) | New: [Minisforum UM870 Slim (Barebone)](https://www.amazon.com/dp/B0DTHCR5KM) | Notes |
| :--- | :--- | :--- | :--- |
| APU / Graphics | AMD Ryzen 7 7840HS + Radeon 780M | AMD Ryzen 7 8745H + Radeon 780M (`F7BSI-8745H-V1.1`) | Replacement chassis & board |
| Memory | 32 GB (2×16 GB) DDR5 SO-DIMM | Dual DDR5 SO-DIMM slots (empty) | Moved over |
| Storage | 1 TB Kingston PCIe Gen4 M.2 2280 (`OM8TAP41024K1-A00`) | Dual M.2 2280 PCIe 4.0 slots (empty) | Moved over |
| Wi-Fi (M.2 2230) | Intel Wi-Fi 6E `AX210NGW` | MediaTek `MT7902BEN` (pre-installed) | Swapped `MT7902BEN` → `AX210NGW` |

## Part 1: Hardware Swap

### 1. Opening Both Cases & Moving RAM + NVMe

Both mini PCs open from the bottom: four corner screws under the rubber feet, then prying gently along the seam with a plastic spudger.

> [!CAUTION]
> Both bottom lids have a fan wired to a small motherboard header. On the UM870 Slim, the inner tray also acts as the M.2 heatsink (with pre-applied thermal pads), so lift the lid slowly and unplug the fan cable before pulling it free.

The DDR5 SO-DIMMs (wrapped in black sleeves) and the 1 TB Kingston NVMe SSD (`OM8TAP41024K1-A00`) moved straight into the UM870 Slim:

![Opened Origimagic A1 (left) and Minisforum UM870 Slim (right) with detached fan lids](pics/02-internals-side-by-side.jpg)

### 2. Why Swap the Wi-Fi Card (`MediaTek MT7902BEN` → `Intel AX210NGW`)

Even sold barebones, the UM870 Slim ships with a MediaTek `MT7902BEN` Wi-Fi card installed. The `MT7902` has iffy Linux support, though mainline support did land starting in Linux 7.1.

Since I already had a better-supported and much more common Intel `AX210NGW` sitting in the dead PC, I decided to swap that over too.

| Donor `AX210NGW` inside Origimagic A1 | `AX210NGW` pulled from the stripped board |
| :---: | :---: |
| ![Intel AX210NGW macro in Origimagic A1](pics/03-donor-ax210-module.jpg) | ![Extracted Intel AX210NGW next to empty Origimagic A1](pics/04-ax210-extracted.jpg) |

### 3. Reaching the Stacked Wi-Fi Slot (Hex Standoff)

The Wi-Fi slot sits directly underneath the primary M.2 NVMe slot. Usually this wouldn't even be worth mentioning, except the M.2 mounting was surprising.

After unscrewing the small top Phillips screw, the Kingston SSD was still clamped down: the threaded hex standoff itself sits on top of the NVMe PCB's half-moon mounting notch. A `5mm` Craftsman socket fit inside the case to back out the standoff and release the drive:

| Threaded hex standoff pinning the NVMe notch | Backing out the standoff with a `5mm` socket |
| :---: | :---: |
| ![Hex M.2 standoff holding down the Kingston NVMe SSD](pics/05-nvme-hex-standoff.jpg) | ![Craftsman socket removing the hex M.2 standoff](pics/06-socket-removing-standoff.jpg) |

### 4. Installing the `AX210NGW` & Reassembling

Pulling the NVMe drive exposed the stock MediaTek `MT7902BEN` underneath. One nice touch on the Minisforum board is a translucent white plastic retention clip held down by the M.2 screw. It sits over both MHF4 antenna snap connectors (`MAIN` black, `AUX` grey) so they can't pop loose under the SSD.

1. Unscrewed the black Phillips M.2 screw and lifted off the white plastic antenna clip.
2. Gently popped off the `MAIN` and `AUX` MHF4 coax leads with the blue spudger and pulled the `MT7902BEN`.
3. Seated the Intel `AX210NGW`, snapped both antenna leads onto their pads, and put the plastic retention clip + screw back on.
4. Reinstalled the Kingston NVMe SSD over the Wi-Fi slot, tightened the hex standoff and top screw, plugged the lid's 4-pin fan cable back in, and closed the bottom plate.

| Stock MediaTek `MT7902BEN` under primary M.2 slot | Intel `AX210NGW` installed with antenna clip |
| :---: | :---: |
| ![MediaTek MT7902BEN Wi-Fi module inside Minisforum UM870 Slim](pics/07-stock-mediatek-mt7902.jpg) | ![Intel AX210NGW installed in Minisforum UM870 Slim](pics/08-ax210-installed.jpg) |

| Completed swap (RAM + NVMe + AX210) | Bottom plate seated (note cable warning sticker) |
| :---: | :---: |
| ![Completed internal assembly in Minisforum UM870 Slim](pics/09-completed-internals.jpg) | ![Minisforum UM870 Slim bottom cover warning label](pics/10-bottom-cover-warning.jpg) |

## Part 2: Data Backup via Ubuntu Live USB

Because of TPM and BitLocker, reusing the existing Windows install on a new motherboard is basically not an option, even just for data recovery.

Moving boards breaks the TPM-backed login PIN, so you have to [jump through registry and Safe Mode hoops](https://www.winhelponline.com/blog/something-happened-pin-not-available-diagnostic-mode/) just to get a password prompt to appear on the login screen. I actually went through that whole process only to find that Windows *must* have internet connectivity to sign in, which wasn't possible because Windows wasn't detecting the Wi-Fi adapter.

Seeing how insane that process is, I decided to grab my files from a Linux live USB, wipe the machine to NixOS, and forget Windows entirely.

### Flashing the Live USB

I used [balenaEtcher](https://etcher.io/) on another Windows machine to burn the ISOs, which made flashing and verifying them painless and reliable.

One hardware warning on the thumb drive itself (the orange swivel stick in the boot photo below): [these cheap 10-pack USB 2.0 flash drives](https://www.amazon.com/dp/B07FLHLBT4) are garbage. Burn an ISO to one twice and it straight-up dies. Not worth the hassle; buy real flash. (It also made `toram` doubly nice here, since once the live image finishes loading into memory, you aren't relying on a sketchy USB stick staying alive.)

### 1. Kernel Boot Parameters: `toram` and `nomodeset`

At the Ubuntu GRUB menu, hit `e` on **Try or Install Ubuntu**, add `toram` and `nomodeset` to the `linux` line, and press `F10` (`Ctrl-x`) to boot:

```text
linux   /casper/vmlinuz toram --- quiet splash nomodeset
```

* `nomodeset`: Skips early KMS graphics handoff on the Radeon 780M during boot, avoiding black-screen hangs over HDMI on mobile Ryzen APUs.
* `toram`: Copies the live SquashFS image into system RAM at boot. With 32 GB of DDR5 there is plenty of headroom, so the live OS runs out of memory without USB read stalls and leaves the USB ports free for backup drives.

| Editing GRUB boot flags (`toram` + `nomodeset`) | UM870 Slim booting Ubuntu Live into RAM |
| :---: | :---: |
| ![GNU GRUB editor showing toram and nomodeset parameters](pics/11-grub-toram-nomodeset.jpg) | ![Minisforum UM870 Slim booting Ubuntu Live USB on workbench](pics/12-live-usb-booting.jpg) |

### 2. Checking the `AX210`

Once on the Ubuntu desktop, Wi-Fi and Bluetooth came right up on `iwlwifi`:

```bash
lspci | grep -i intel
# 03:00.0 Network controller: Intel Corporation Wi-Fi 6E(802.11ax) AX210/AX1675* 2x2 [Typhoon Peak] (rev 1a)
```

![Terminal showing lspci output for Intel Wi-Fi 6E AX210](pics/13-lspci-intel-ax210.jpg)

### 3. Unlocking the BitLocker Volume

Clicking the 1.0 TB Kingston drive in GNOME Files brings up a passphrase prompt (backed by `cryptsetup`'s `bitlk` support) and maps the decrypted NTFS volume under `/dev/mapper/`.

You can look up your BitLocker recovery key at [aka.ms/aadrecoverykey](https://aka.ms/aadrecoverykey) by signing into your Microsoft account.

> [!NOTE]
> Include the `-` dashes from your BitLocker key when typing it in as the password.

```bash
# Equivalent CLI unlock if you aren't using the GNOME prompt:
sudo cryptsetup open --type bitlk /dev/nvme0n1p4 windows_bitlk
```

![Ubuntu authentication prompt to unlock BitLocker on the Kingston 1TB SSD](pics/14-bitlocker-unlock-prompt.jpg)

### 4. Mounting the Dirty NTFS Volume Read-Only (`ntfs3 -o ro`)

Right after unlocking BitLocker, GNOME's auto-mounter refused to mount `/dev/dm-0`:

> `Unable to access "1.0 TB Volume"`
> `Error mounting /dev/dm-0 at /run/media/ubuntu/...: wrong fs type, bad option, bad superblock on /dev/mapper/..., missing codepage or helper program, or other error`

![GNOME Files error when auto-mounting dirty NTFS volume](pics/15-dirty-ntfs-mount-error.jpg)

Because the old PC died mid-use (and Windows leaves Fast Startup / hybrid hibernation on by default), the NTFS dirty bit was still set, so Linux's `ntfs3` driver refuses a default read-write mount.

Mounting read-only (`-o ro`) gets around that and is what you want for recovery anyway so nothing writes to the disk. Check the unlocked mapper name with `lsblk -f` and mount it manually:

```bash
lsblk -f
sudo mkdir -p /mnt/windows

# Escape the colon (\:) if the auto-generated mapper name contains "C:"
sudo mount -t ntfs3 -o ro /dev/mapper/14W6_WORKBENCH_C\:_1_26_2026 /mnt/windows
```

![Terminal showing lsblk -f and sudo mount -t ntfs3 -o ro command](pics/16-lsblk-readonly-mount.jpg)

### 5. Backing Up User Files

With `/mnt/windows` mounted read-only, `/mnt/windows/Users/` was intact and ready to copy off before wiping the drive:

```bash
ls -la /mnt/windows/Users/
```

![Terminal listing recovered Windows user directories under /mnt/windows/Users](pics/17-recovered-users-dir.jpg)

## Takeaways

* Barebones mini PCs take a lot of the sting out of a dead motherboard, since standard SO-DIMM DDR5, M.2 2280 NVMe drives, and M.2 2230 Wi-Fi cards swap straight over.
* Check under stacked M.2 slots before seating your NVMe drive, and keep a `5mm` socket around in case the M.2 standoff sits above the SSD notch.
* Swapping a MediaTek `MT7902` for an Intel `AX210` is worth doing while the case is already open. Newer kernels (7.1+) finally support the `MT7902`, but `iwlwifi` on the `AX210` is far more battle-tested.
* `toram` + `nomodeset` + `cryptsetup` (`bitlk`) + `mount -t ntfs3 -o ro` is a clean, zero-write way to pull files off a BitLocker Windows drive from a dead machine.
* Skip [cheap bulk USB sticks](https://www.amazon.com/dp/B07FLHLBT4) for live ISOs: flashing them twice straight-up kills them. Buy real flash, and use [balenaEtcher](https://etcher.io/) if you're burning ISOs from Windows.
