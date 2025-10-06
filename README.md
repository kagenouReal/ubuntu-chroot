#############################
# 🐧 UBUNTU 24.04 TERMUX (ROOT)
# © Kagenou - 2025
############################

# 1. Update & install pkg
pkg update -y && pkg upgrade -y
pkg install tur-repo root-repo x11-repo -y
pkg install neofetch busybox tsu wget termux-x11 pulseaudio -y

# 2. Fix tsu termux
sed -i 's|SU_BINARY_SEARCH=.*|SU_BINARY_SEARCH=("/system/xbin/su" "/system/bin/su" "/debug_ramdisk/su")|' $PREFIX/bin/tsu

# 3. Download Ubuntu(arm64)
wget https://cdimage.ubuntu.com/ubuntu-base/releases/24.04/release/ubuntu-base-24.04.3-base-arm64.tar.gz

# 4. Enter root & ekstrak Ubuntu
tsu
mkdir ../ubuntu-arm64
tar xvf ubuntu-base-24.04.3-base-arm64.tar.gz -C ../ubuntu-arm64
exit

# 5. Create startubuntu.sh untuk launch
cat <<'EOF' > startubuntu.sh
#!/data/data/com.termux/files/usr/bin/bash
if [ "$(whoami)" = "root" ]; then
  echo -e "\nROOT DILARANG MASUK!!! \n"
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
echo -e "\n © Kagenou - 2025"
EOF

# 6. Start Ubuntu
sh startubuntu.sh

# 7. Setup awal Ubuntu 
echo "nameserver 8.8.8.8" > /etc/resolv.conf
echo "127.0.0.1 localhost" > /etc/hosts
groupadd -g 3003 aid_inet
groupadd -g 3004 aid_net_raw
groupadd -g 1003 aid_graphics
usermod -g 3003 -G 3003,3004 -a _apt
usermod -G 3003 -a root

# 8. Time zone & user setup
ln -sf /usr/share/zoneinfo/Asia/Singapore /etc/localtime
groupadd storage
groupadd ubuntu
useradd -m -g users -G ubuntu,audio,video,storage,aid_inet -s /bin/bash ubuntu
echo "ubuntu:123" | chpasswd

# 9. Install pkg for ubuntu
apt update -y && apt upgrade -y
apt install sudo -y
sudo apt install -y nano vim net-tools git curl locales
sudo locale-gen en_US.UTF-8
sudo apt install -y xubuntu-desktop dbus-x11

# 10. Setup system login/logout
echo "ubuntu ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers
mkdir /tmp/XDG
chown ubuntu:ubuntu /tmp/XDG
cd /var/lib
echo $TMPDIR
echo $DISPLAY
echo $XDG_RUNTIME_DIR
echo $XKB_CONFIG_DIR
echo $XKB_CONFIG_ROOT
cat <<'EOF' > login
export DISPLAY=:0
export TMPDIR=/tmp
export XDG_RUNTIME_DIR=/tmp/XDG
export XKB_CONFIG_ROOT=/usr/share/X11/xkb
EOF
cat <<'EOF' > logout
pkill -9 -U "$(id -u)"
EOF
chmod a+x login
chmod a+x logout
cd /
echo "source /var/lib/login" >> /home/ubuntu/.bashrc
echo "source /var/lib/logout" >> /home/ubuntu/.bash_logout
echo $DISPLAY
source /var/lib/login
echo $DISPLAY

# 11. Dell pam_key
sed -i '/pam_keyinit.so/d' /etc/pam.d/login || true
sed -i '/pam_keyinit.so/d' /etc/pam.d/su-l || true
exit

# 12. Switch user dari root ke ubuntu
sed -i 's|/bin/su - root|/bin/su - ubuntu|' startubuntu.sh
echo 'alias ubuntu="~/startubuntu.sh"' >> ~/.bashrc
source ~/.bashrc
chmod +x ~/startubuntu.sh

# 13. Start Ubuntu 
ubuntu

# 14. Tambah sound system
echo 'export PULSE_SERVER=127.0.0.1' >> ~/.bashrc
source ~/.bashrc

# 15. Create desk launcher for gui
mkdir /usr/local/bin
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

###########################
# ✅ DONE PAKCIK
# Ubuntu Desktop 24.04 
# Username: ubuntu | Password: 123
# Start GUI just type: desk
###########################
