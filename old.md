# this where the old commands go to since i dont want to remove them and they are unchanged by the text so ignore it lol


## 2. Download `.deb` packages from `packages.txt` ONLY USE IT INCASE DEBIAN APT DOES NOT INCLUDE IT IT WILL MAKE CONFLICTS!!!
```bash
(cd pool/main && xargs -n 1 -a ../../packages.txt apt download)
```