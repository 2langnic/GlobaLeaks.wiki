The following guidelines show how to install and run a GlobaLeaks on a Linux system.

Before starting installing be sure to have read and satisfied the [[Technical Requirements]] .

If you are installing on a Virtual Server, please read [OpenVZ Special Requirement](https://github.com/globaleaks/GlobaLeaks/wiki/Technical-requirements#openvz-special-requirements-nat)

WARNING: If you are reading this guide BEFORE 15th of December (major release), the right Installation Guide is at [This Link](https://github.com/globaleaks/GlobaLeaks/wiki/Installation-guide/77de3fc2a105cda17a085e99d48097a4c84ef09e)

### Install GlobaLeaks
Firt make sure to have a stable internet connection. Once extracted, globaleaks is going to need the internet in order to download all required python libraries.
GlobaLeaks can be easily installed via its debian package on any of its supported platforms: 
```bash
dpkg -i globaleaks_*.deb  
apt-get install -f  # to fix eventual dependencies.
```

### Configure GlobaLeaks
Now you can start configuring your freshly installed GlobaLeaks node by reading our [[Configuration Guide]]