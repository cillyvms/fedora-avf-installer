# fedora-avf-installer
fedora-avf-installer replaces the default Debian image shipped with Android's Terminal app with a complete Fedora install

> [!CAUTION]
> This branch has work-in-progress implementation of booting from upstream Fedora kernels instead of the 
> default image provided Debian kernel. It most likely won't boot in the terminal app due to it being much slower
> to boot than the default kernel and the app timing out.

# Usage
Download the script and run it to perform the install. The script will guide you through the installation process.
```sh
curl -L https://raw.githubusercontent.com/cillyvms/fedora-avf-installer/refs/heads/main/install.sh -o install.sh
sudo bash install.sh
```
