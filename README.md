# Ubuntu 24.04 Chroot on Android (Rooted Termux Guide)
© 2025 — Kagenou

A practical guide for running Ubuntu 24.04 with XFCE4 directly on an Android device using Termux and chroot.

The setup uses `Termux:X11` for the desktop display and PulseAudio for sound. Everything runs locally on the device, so you can have a usable Ubuntu environment without relying on a remote server.

This requires root access. Make sure you know what you are doing before changing mounts, permissions, or system files.

---

## What this setup gives you

You will have:

- Ubuntu 24.04 ARM64
- XFCE4 desktop
- Termux:X11 for the GUI
- PulseAudio for audio
- Rooted chroot environment
- A normal Ubuntu user instead of working directly as root

The guide is written for ARM64 Android devices.

---

## Requirements

You need:

- An Android device with root access
- Termux
- Termux:X11
- A stable internet connection
- Enough storage for the Ubuntu root filesystem and desktop packages

For Termux, use the current F-Droid release.

Termux:  
https://f-droid.org/en/packages/com.termux/

Termux:X11:  
https://github.com/termux/termux-x11/releases

---

## Step 1 — Update Termux

Start by updating the packages.

```bash
pkg update -y && pkg upgrade -y
```

Then enable the required repositories:

```bash
pkg install tur-repo root-repo x11-repo -y
```

Install the tools used by the setup:

```bash
pkg install neofetch busybox tsu wget termux-x11 pulseaudio -y
```

---

## Step 2 — Fix `tsu` path if needed

On some devices, `tsu` may fail because it cannot find the correct `su` binary.

Run this:

```bash
sed -i 's|SU_BINARY_SEARCH=.*|SU_BINARY_SEARCH=("/system/xbin/su" "/system/bin/su" "/debug_ramdisk/su")|' $PREFIX/bin/tsu
```

You can skip this step when `tsu` already works normally.

---

## Step 3 — Download Ubuntu 24.04

Download the ARM64 Ubuntu Base filesystem:

```bash
wget https://cdimage.ubuntu.com/ubuntu-base/releases/24.04/release/ubuntu-base-24.04.3-base-arm64.tar.gz
```

This is the base Ubuntu filesystem that will be used for the chroot.

---

## Step 4 — Extract Ubuntu

Enter a root shell:

```bash
tsu
```

Create the Ubuntu directory:

```bash
mkdir ../ubuntu-arm64
```

Extract the root filesystem:

```bash
tar xvf ubuntu-base-24.04.3-base-arm64.tar.gz -C ../ubuntu-arm64
```

Return to the normal Termux shell:

```bash
exit
```

---

## Step 5 — Create the Ubuntu launcher

Create `startubuntu.sh`:

```bash
cat <<'EOF' > startubuntu.sh
#!/data/data/com.termux/files/usr/bin/bash

if [ "$(whoami)" = "root" ]; then
  echo -e "\nROOT ACCESS IS NOT ALLOWED HERE!\n"
  exit 1
fi

BBX="$PREFIX/bin/busybox"
UBUNTUROOT="/data/data/com.termux/files/ubuntu-arm64"
TMPDIR="$UBUNTUROOT/tmp"
XDG_RUNTIME_DIR="$UBUNTUROOT/tmp/XDG"

pulseaudio --start \
  --exit-idle-time=-1 \
  --system=false \
  --load="module-native-protocol-tcp auth-ip-acl=127.0.0.1 auth-anonymous=1" \
  >/dev/null 2>&1 &

su -c "$BBX mount -o remount,dev,suid /data"

su -c "$BBX mount --bind /dev $UBUNTUROOT/dev"
su -c "$BBX mount --bind /dev/pts $UBUNTUROOT/dev/pts"
su -c "$BBX mount --bind /proc $UBUNTUROOT/proc"
su -c "$BBX mount --bind /sys $UBUNTUROOT/sys"

termux-x11 :0 -ac >/dev/null 2>&1 &
X11_PID=$!

su -c "$BBX chroot $UBUNTUROOT /bin/su - root"

kill -9 $X11_PID 2>/dev/null
pulseaudio --kill

su -c "umount -lf $UBUNTUROOT/dev/pts" 2>/dev/null
su -c "umount -lf $UBUNTUROOT/dev" 2>/dev/null
su -c "umount -lf $UBUNTUROOT/proc" 2>/dev/null
su -c "umount -lf $UBUNTUROOT/sys" 2>/dev/null

echo -e "\n© Kagenou - 2025"
EOF

chmod +x startubuntu.sh
```

Start Ubuntu with:

```bash
sh startubuntu.sh
```

At this point, you should be inside the Ubuntu chroot as root.

---

## Step 6 — Configure the network

Inside Ubuntu, replace the resolver configuration:

```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

Set `/etc/hosts`:

```bash
echo "127.0.0.1 localhost" > /etc/hosts
```

Create the Android-related groups:

```bash
groupadd -g 3003 aid_inet
groupadd -g 3004 aid_net_raw
groupadd -g 1003 aid_graphics
```

Add the required permissions:

```bash
usermod -g 3003 -G 3003,3004 -a _apt
usermod -G 3003 -a root
```

---

## Step 7 — Set the timezone and create a user

Set the timezone:

```bash
ln -sf /usr/share/zoneinfo/Asia/Singapore /etc/localtime
```

Create the groups:

```bash
groupadd storage
groupadd ubuntu
```

Create the Ubuntu user:

```bash
useradd -m -g users -G ubuntu,audio,video,storage,aid_inet -s /bin/bash ubuntu
```

Set the password:

```bash
echo "ubuntu:123" | chpasswd
```

You can replace the password later. The password shown here is only an example.

---

## Step 8 — Install Ubuntu packages

Update the package database:

```bash
apt update -y && apt upgrade -y
```

Install the basic tools:

```bash
apt install sudo nano vim net-tools git curl locales -y
```

Install XFCE4 and the required DBus components:

```bash
apt install xubuntu-desktop dbus-x11 -y
```

Generate the locale:

```bash
locale-gen en_US.UTF-8
```

This part can take a while because `xubuntu-desktop` pulls in a fairly large number of packages.

---

## Step 9 — Configure the Ubuntu session

Allow the `ubuntu` user to use sudo without entering a password:

```bash
echo "ubuntu ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers
```

Create the runtime directory:

```bash
mkdir /tmp/XDG
chown ubuntu:ubuntu /tmp/XDG
```

Create the login environment:

```bash
cat <<'EOF' > /var/lib/login
export DISPLAY=:0
export TMPDIR=/tmp
export XDG_RUNTIME_DIR=/tmp/XDG
export XKB_CONFIG_ROOT=/usr/share/X11/xkb
EOF
```

Create the logout script:

```bash
cat <<'EOF' > /var/lib/logout
pkill -9 -U "$(id -u)"
EOF
```

Make both scripts executable:

```bash
chmod +x /var/lib/login /var/lib/logout
```

Load the environment automatically:

```bash
echo "source /var/lib/login" >> /home/ubuntu/.bashrc
echo "source /var/lib/logout" >> /home/ubuntu/.bash_logout
```

---

## Step 10 — Fix the PAM issue

Some Ubuntu installations can run into PAM problems inside the chroot.

Remove the problematic `pam_keyinit.so` entries:

```bash
sed -i '/pam_keyinit.so/d' /etc/pam.d/login || true
sed -i '/pam_keyinit.so/d' /etc/pam.d/su-l || true
```

Return to the Termux shell:

```bash
exit
```

---

## Step 11 — Make Ubuntu the default user

Back in Termux, change the launcher so it logs into the `ubuntu` user instead of root:

```bash
sed -i 's|/bin/su - root|/bin/su - ubuntu|' ~/startubuntu.sh
```

Add an easier command:

```bash
echo 'alias ubuntu="~/startubuntu.sh"' >> ~/.bashrc
```

Reload the shell:

```bash
source ~/.bashrc
```

Make sure the launcher is executable:

```bash
chmod +x ~/startubuntu.sh
```

Now Ubuntu can be started with:

```bash
ubuntu
```

---

## Step 12 — Enable audio

Inside Ubuntu, point PulseAudio to the Termux host:

```bash
echo 'export PULSE_SERVER=127.0.0.1' >> ~/.bashrc
```

Reload the shell:

```bash
source ~/.bashrc
```

PulseAudio should now be available to applications inside the chroot.

---

## Step 13 — Create the XFCE launcher

Create a command called `desk`:

```bash
sudo tee /usr/local/bin/desk > /dev/null <<'EOF'
#!/bin/bash
set -euo pipefail

echo "Starting XFCE4 desktop..."

eval $(dbus-launch --sh-syntax --exit-with-session)

xfce4-session >/tmp/xfce4.log 2>&1 &
XFCE_PID=$!

echo "XFCE4 running in background."
echo "Switch to Termux:X11 to view the desktop."

(
  while pgrep -f "xfce4-session" >/dev/null 2>&1; do
    sleep 2
  done

  pkill -9 -P 1 -u ubuntu 2>/dev/null || true
  pkill -9 -U "$(id -u)" 2>/dev/null || true
) & disown
EOF
```

Make it executable:

```bash
sudo chmod +x /usr/local/bin/desk
```

Add `/usr/local/bin` to the PATH:

```bash
echo 'export PATH=$PATH:/usr/local/bin' >> ~/.bashrc
```

Reload:

```bash
source ~/.bashrc
```

---

## Running the desktop

Start the Ubuntu environment:

```bash
ubuntu
```

Then start XFCE4:

```bash
desk
```

Open the Termux:X11 application and the XFCE4 desktop should appear.

---

## Troubleshooting

### Termux:X11 shows a blank screen

Make sure the Termux:X11 application is installed and running correctly. Restart it and try launching the Ubuntu session again.

### XDG runtime directory errors

The runtime directory needs to belong to the same user running the desktop session.

```bash
mkdir -p /tmp/XDG
chown ubuntu:ubuntu /tmp/XDG
```

### No audio

Check that PulseAudio is running in Termux and that the Ubuntu session has:

```bash
export PULSE_SERVER=127.0.0.1
```

You can also restart PulseAudio from Termux:

```bash
pulseaudio --kill
pulseaudio --start
```

### The desktop does not start

Check the XFCE log:

```bash
cat /tmp/xfce4.log
```

That usually gives a better idea of what is actually failing.

---

## Notes

This setup is intended for ARM64 devices.

The process modifies mounts, networking, permissions, and the Ubuntu filesystem, so testing it on a device you can recover or restore is strongly recommended.

Keep backups of anything important before experimenting with chroot, root access, or system-level changes.

---

## Done

That's it.

You now have a local Ubuntu 24.04 ARM64 environment with XFCE4, X11, and audio running through Termux on Android.

The basic workflow is simply:

```bash
ubuntu
```

then:

```bash
desk
```

and switch to Termux:X11.

© Kagenou — 2025
