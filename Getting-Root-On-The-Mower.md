# Getting root on the mower

## How the stock login works

- The mower runs Ubuntu 20.04 with the stock ROS 1 software.
- It accepts ssh on its Wi-Fi address as user `airseekers`.
- The stock password is `<stock-password>`.
- `airseekers` can use `sudo -i` for a root shell.

```bash
ssh airseekers@<mower-ip>
sudo -i
```

## Why root is needed

- The deploy scripts install udev rules, systemd units and zram swap on the host.
- Docker runs as root.
- The stock password is shared by every Tron. Change it before you put the mower on any network you do not control.

## 1. Back up the rootfs

Option A, over ssh from the running mower. Find the rootfs partition first (`lsblk`, `findmnt /`).

```bash
ssh airseekers@<mower-ip> 'sudo dd if=/dev/<rootfs-partition> bs=4M status=progress' > rootfs.img
```

Option B, with `rkdeveloptool` while the mower is in loader mode (see step 3 for entering it).
The rootfs starts at LBA `13664256`. The loader is `tools/rkbin/rk3588_loader_v1.24.114.bin` (from Rockchip's rkbin).

```bash
sudo rkdeveloptool db tools/rkbin/rk3588_loader_v1.24.114.bin
sudo rkdeveloptool rl 13664256 <sectors> rootfs.img   # <sectors> = partition size / 512
```

Keep `rootfs.img` untouched. Work on a copy.

## 2. Modify the copy

Use `scripts/host/rootfs_set_passwords.sh` from the stack repo. See [[Image-Script]].

```bash
scripts/host/rootfs_set_passwords.sh -i rootfs.img -o rootfs.mod.img \
  --authorized-key ~/.ssh/id_ed25519.pub
```

## 3. Flash it back

1. Connect the laptop to the mower's USB-C port.
2. Put the board in loader mode: from a root shell run `reboot loader`, or hold the recovery key while powering on.
3. Check it shows up: `sudo rkdeveloptool ld`.
4. Load the loader, write the rootfs, reboot:

```bash
sudo rkdeveloptool db tools/rkbin/rk3588_loader_v1.24.114.bin
sudo rkdeveloptool wl 13664256 rootfs.mod.img
sudo rkdeveloptool rd
```

## Warning: base the copy on the live partition

- Flashing an old or stock image reverts everything installed on the host later.
- That includes udev rules, the host services and zram swap (see [[Mower-Setup-And-Deploy]]).
- Take a fresh backup of the live partition before each modify-and-flash cycle.
- If you did flash an old image, re-run `install_host_services.sh` afterwards.
