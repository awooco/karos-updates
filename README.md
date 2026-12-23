# karos-updates
* apt repo currently hopefully has the debain 14 testing branch 
* this is the apt repo for karos
* current codename is sottish foldy


# commands to build the apt repo (mostly so i don't forget the commands)
## 1. Build local packages
```bash
mkdir -p pool/main
dpkg-deb --build --root-owner-group src/karos pool/main/karos-config_1.0.1_all.deb
```

## 2. Download `.deb` packages from `packages.txt`
```bash
(cd pool/main && xargs -n 1 -a ../../packages.txt apt download)
```

### Fallback (if older Debian 12 package names are not found on Debian 13+)
```bash
(cd pool/main && sed -e 's/^libgtk-3-0\(/libgtk-3-0t64/' -e 's/^libappindicator3-1\)/libayatana-appindicator3-1/' ../../packages.txt | xargs -n 1 apt download)
```
