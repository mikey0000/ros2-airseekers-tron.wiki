# Getting root on the mower

The stock image has ssh enabled for user `airseekers`, but the stock password is not known.
The only way in is to pull the root filesystem over USB, set your own passwords in it, and
flash it back. You need a laptop with `rkdeveloptool` and a USB-C cable to the mower's port.

## Why root is needed

- The deploy scripts install udev rules, systemd units and zram swap on the host.
- Docker runs as root.
- Until you set your own password the mower runs with one shared by every Tron.

## 1. Put the board in loader mode

1. Connect the laptop to the mower's USB-C port which can be located underneath the top camera unit (unscrew and remove) at the rear.
2. Power the mower on while holding the recovery key (button labeled with a B).
3. Check it shows up:

```bash
sudo rkdeveloptool ld
```

## 2. Pull the rootfs

The rootfs partition starts at LBA `13664256`. The loader is `tools/rkbin/rk3588_loader_v1.24.114.bin` (from Rockchip's rkbin).

```bash
sudo rkdeveloptool db tools/rkbin/rk3588_loader_v1.24.114.bin
sudo rkdeveloptool rl 13664256 <sectors> rootfs.img   # <sectors> = partition size / 512
```

Keep `rootfs.img` untouched. Work on a copy.

## 3. Set your passwords in a copy

Use `scripts/host/rootfs_set_passwords.sh` from the stack repo. See [[Image-Script]].

```bash
scripts/host/rootfs_set_passwords.sh -i rootfs.img -o rootfs.mod.img \
  --permit-root-ssh --authorized-key ~/.ssh/id_ed25519.pub
```

## 4. Flash it back

```bash
sudo rkdeveloptool db tools/rkbin/rk3588_loader_v1.24.114.bin
sudo rkdeveloptool wl 13664256 rootfs.mod.img
sudo rkdeveloptool rd
```

After the reboot:

```bash
ssh airseekers@<mower-ip>   # your new password
sudo -i
```

## Later backups

Once you have root, back up the live partition over ssh before each modify-and-flash cycle,
because flashing an old image reverts everything installed on the host since (udev rules, host
services, zram; see [[Mower-Setup-And-Deploy]]). Find the partition with `lsblk` / `findmnt /`.

```bash
ssh airseekers@<mower-ip> 'sudo dd if=/dev/<rootfs-partition> bs=4M status=progress' > rootfs.img
```

If you did flash an old image, re-run `install_host_services.sh` afterwards.
