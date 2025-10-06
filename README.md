# 🐧 Ubuntu 24.04 Chroot on Android (Rooted Termux Guide)
© 2025 - Written by Kagenou

---
## ⛓️‍💥 In XFCE4 Desktop
![XFCE4 Desktop](./example1.png)

## 🫆 In SSH Ubuntu
![SSH Ubuntu](./example2.png)

## 📖 Overview
This guide explains **how to install and run Ubuntu 24.04 Desktop (XFCE4)** inside **Termux using chroot** on a **rooted Android device**.  
You’ll get a full Linux desktop running locally — including GUI and audio — with `Termux:X11` and `PulseAudio`.

> ⚠️ **Disclaimer:** This process requires root access. Proceed carefully — you are fully responsible for any damage to your device.

---

## ⚙️ Requirements
- Android device **with root access**
- **Termux** (latest version from [F-Droid](https://f-droid.org/en/packages/com.termux/))
- **Termux-x11** (latest version from [Github](https://github.com/termux/termux-x11/releases))
- **Internet connection** to download Ubuntu rootfs

---

## 🧩 Step 1: Update & Install Required Packages

Open Termux and run:

```bash
pkg update -y && pkg upgrade -y
```
```bash
pkg install tur-repo root-repo x11-repo -y
```
```bash
pkg install neofetch busybox tsu wget termux-x11 pulseaudio -y
```

---

## 🧰 Step 2: Fix tsu Binary Path (if it fails to run)

```bash
sed -i 's|SU_BINARY_SEARCH=.*|SU_BINARY_SEARCH=("/system/xbin/su" "/system/bin/su" "/debug_ramdisk/su")|' $PREFIX/bin/tsu
```

---

## 📦 Step 3: Download Ubuntu RootFS (ARM64)

```bash
wget https://cdimage.ubuntu.com/ubuntu-base/releases/24.04/release/ubuntu-base-24.04.3-base-arm64.tar.gz
```

---

## 📂 Step 4: Extract Ubuntu Filesystem

```bash
tsu
```
```bash
mkdir ../ubuntu-arm64
tar xvf ubuntu-base-24.04.3-base-arm64.tar.gz -C ../ubuntu-arm64
```
Left from tsu:
```bash
exit
```

---

## 🚀 Step 5: Create Launch Script

Create a new script `startubuntu.sh`:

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
pulseaudio --start --exit-idle-time=-1 --system=false   --load="module-native-protocol-tcp auth-ip-acl=127.0.0.1 auth-anonymous=1" >/dev/null 2>&1 &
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

Run it:

```bash
sh startubuntu.sh
```

---

## 🌐 Step 6: Network Configuration

Inside Ubuntu:

```bash
echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "127.0.0.1 localhost" > /etc/hosts
groupadd -g 3003 aid_inet
groupadd -g 3004 aid_net_raw
groupadd -g 1003 aid_graphics
usermod -g 3003 -G 3003,3004 -a _apt
usermod -G 3003 -a root
```

---

## 🕒 Step 7: Set Timezone & Create User

```bash
ln -sf /usr/share/zoneinfo/Asia/Singapore /etc/localtime
groupadd storage
groupadd ubuntu
useradd -m -g users -G ubuntu,audio,video,storage,aid_inet -s /bin/bash ubuntu
echo "ubuntu:123" | chpasswd
```

---

## 📦 Step 8: Install Ubuntu Packages

```bash
apt update -y && apt upgrade -y
```
```bash
apt install sudo nano vim net-tools git curl locales -y
```
```bash
apt install xubuntu-desktop dbus-x11 -y
```
```bash
locale-gen en_US.UTF-8
```

---

## 🔐 Step 9: Setup Login & Environment

```bash
echo "ubuntu ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers
mkdir /tmp/XDG
chown ubuntu:ubuntu /tmp/XDG
```

Create environment scripts:

```bash
cat <<'EOF' > /var/lib/login
export DISPLAY=:0
export TMPDIR=/tmp
export XDG_RUNTIME_DIR=/tmp/XDG
export XKB_CONFIG_ROOT=/usr/share/X11/xkb
EOF

cat <<'EOF' > /var/lib/logout
pkill -9 -U "$(id -u)"
EOF

chmod +x /var/lib/login /var/lib/logout
echo "source /var/lib/login" >> /home/ubuntu/.bashrc
echo "source /var/lib/logout" >> /home/ubuntu/.bash_logout
```

---

## 🧩 Step 10: Fix PAM Issue

```bash
sed -i '/pam_keyinit.so/d' /etc/pam.d/login || true
sed -i '/pam_keyinit.so/d' /etc/pam.d/su-l || true
```
Left from ubuntu:
```bash
exit
```
---

## 👤 Step 11: Switch Default User to Ubuntu

```bash
sed -i 's|/bin/su - root|/bin/su - ubuntu|' ~/startubuntu.sh
echo 'alias ubuntu="~/startubuntu.sh"' >> ~/.bashrc
source ~/.bashrc
chmod +x ~/startubuntu.sh
```

start Ubuntu:
```bash
ubuntu
```

---

## 🔊 Step 12: Enable Sound System

```bash
echo 'export PULSE_SERVER=127.0.0.1' >> ~/.bashrc
source ~/.bashrc
```

---

## 🖥️ Step 13: Create Desktop Launcher

```bash
sudo tee /usr/local/bin/desk > /dev/null <<'EOF'
#!/bin/bash
set -euo pipefail
echo "Starting XFCE4 desktop..."
eval $(dbus-launch --sh-syntax --exit-with-session)
xfce4-session >/tmp/xfce4.log 2>&1 &
XFCE_PID=$!
echo "XFCE4 running in background. Switch to Termux:X11 to view the desktop."
(
  while pgrep -f "xfce4-session" >/dev/null 2>&1; do
    sleep 2
  done
  pkill -9 -P 1 -u ubuntu 2>/dev/null || true
  pkill -9 -U "$(id -u)" 2>/dev/null || true
) & disown
EOF
sudo chmod +x /usr/local/bin/desk
echo 'export PATH=$PATH:/usr/local/bin' >> ~/.bashrc
```

---

## ✅ DONE!
🎉 You now have **Ubuntu 24.04 Desktop (XFCE4)** running inside Termux using **chroot**!

**Username:** `ubuntu`  
**Password:** `123`  
**To start GUI:** `desk`

---

## Troubleshooting & Notes
-This guide only work on arm64
- If `termux-x11` fails to show display, check that the Termux:X11 app has permission and is running on your Android device.
- If `XDG_RUNTIME_DIR` ownership mismatch appears (`uid 100000` vs `uid 1000`), create a dedicated XDG folder inside the chroot and chown it appropriately.
- For audio issues, ensure pulseaudio is running in Termux host and `PULSE_SERVER` is set to `127.0.0.1`.
- Always backup important data before experimenting with chroot or rooting.

---
