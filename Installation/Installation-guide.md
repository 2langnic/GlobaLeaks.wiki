The following guidelines show how to install and run a GlobaLeaks on a Linux system.

Before starting installing be sure to have read and satisfied the [[Technical Requirements]] .

If you are installing on a Virtual Server, please read [OpenVZ Special Requirement](https://github.com/globaleaks/GlobaLeaks/wiki/Technical-requirements#openvz-special-requirements-nat)

### STEP 1 - Install GlobaLeaks
Firt make sure to have a stable internet connection. Once extracted, globaleaks is going to need the internet in order to download all required python libraries.
GlobaLeaks can be easily installed via its debian package on any of its supported platforms: 
```bash
dpkg -i globaleaks_*.deb  
apt-get install -f  # to fix eventual dependencies.
```

### STEP 2 - Configure GlobaLeaks
Now you can start configuring your freshly installed GlobaLeaks node by reading our [[Configuration Guide]]