# karos-updates
* apt repo currently hopefully has the debain 14 testing branch 
* this is the apt repo for karos
* current codename is sottish foldy
* some of the karos debs are not in the os iso
* so to fix issues try running the apt install eg ```karos-config``` to fix the issues (i dont know why is not working still figuring it out just wont install during building iso)
* somethings may require an reinstall like adding recovery mode since that needs to be via usb. or maybe you allready added recovery mode and apt repo changed so just recovery mode after running the ```sudo /usr/local/sbin/update-recovery``` command since most things need an reinstall like also apt configs that can't be configured easy requiring redownloading iso


# commands to build the github apt repo (mostly so i don't forget the commands)
## 1. Build os packages
```bash
mkdir -p pool/main
dpkg-deb --build --root-owner-group src1/karos pool/main/karos-system.deb
```

## packages.gz file build
```
dpkg-scanpackages --multiversion . > Packages
gzip -k -f Packages
apt-ftparchive release . > Release
gpg --default-key "replace-this-with-private-key" --clearsign -o InRelease Release
```

# make sure you installed ```reprepro``` before installing using ```sudo apt install reprepro```
# actually server apt repo using reprepro
reprepro includedeb sottish-foldy debtmp/*.deb

clean up old deb files from debtmp after importing
rm -f debtmp/*.deb

sync dists, pool, and public key to turnkey server
rsync -avz --delete dists pool karos.gpg root@https://tklapp.com:/path/to/media/apt/
