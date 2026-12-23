# karos-updates
* apt repo currently hopefully has the debain 14 testing branch 
* this is the apt repo for karos
* current codename is sottish foldy


# commands to build the apt repo (mostly so i don't forget the commands)
## 1. Build local packages
```bash
mkdir -p pool/main
dpkg-deb --build --root-owner-group src1/karos pool/main/karos-config_1.1_all.deb
```
## 2. Build system packages
```bash
mkdir -p pool/main
dpkg-deb --build --root-owner-group src2/karos pool/main/karos-system_1.1_all.deb
```


## 2. Download `.deb` packages from `packages.txt`
```bash
(cd pool/main && xargs -n 1 -a ../../packages.txt apt download)
```

## packages.gz file build
```
dpkg-scanpackages --multiversion . > Packages
gzip -k -f Packages
apt-ftparchive release . > Release
gpg --default-key "replace-this-with-private-key --clearsign -o InRelease Release
```