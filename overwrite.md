# sometimes deb packages that was already installed before updates sometimes gets messed errors here is the fix lol


sudo dpkg --force-overwrite -i /var/cache/apt/archives/karos-system_1.2_all.deb
sudo dpkg --force-overwrite -i /var/cache/apt/archives/zram-tools.deb
just example commmands but whatever