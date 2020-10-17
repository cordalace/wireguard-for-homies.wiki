# Precompiled binaries

```bash
#!/bin/sh

ARCH=amd64
VERSION=0.1.2

gpg --keyserver hkp://keyserver.ubuntu.com --recv-keys 003395554F4817F48BB6B8012CF4355E21AAF085 && \
wget https://github.com/cordalace/wireguard-for-homies/releases/download/v${VERSION}/wireguard-for-homies_${VERSION}_linux_${ARCH}.tar.gz && \
wget https://github.com/cordalace/wireguard-for-homies/releases/download/v${VERSION}/wireguard-for-homies-${VERSION}-checksums.txt && \
wget https://github.com/cordalace/wireguard-for-homies/releases/download/v${VERSION}/wireguard-for-homies-${VERSION}-checksums.txt.sig && \
gpg --batch --verify wireguard-for-homies-${VERSION}-checksums.txt.sig wireguard-for-homies-${VERSION}-checksums.txt && \
cat wireguard-for-homies-${VERSION}-checksums.txt | grep ${ARCH} | sha256sum -c && \
tar xzf wireguard-for-homies_${VERSION}_linux_${ARCH}.tar.gz && \
cp wireguard-for-homies /usr/local/bin
```