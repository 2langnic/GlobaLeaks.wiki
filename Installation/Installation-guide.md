The following guidelines show how to install and run a GlobaLeaks on a Linux system.

Before starting installing be sure to have read and satisfied the [[Technical Requirements]] .

If you are installing on a Virtual Server, please read [OpenVZ Special Requirement](https://github.com/globaleaks/GlobaLeaks/wiki/Technical-requirements#openvz-special-requirements-nat)

### Install GlobaLeaks
GlobaLeaks can be easily installed via its debian package on any of its supported platforms: 
```
echo 'deb http://deb.globaleaks.org $distro_codename/" > /etc/apt/sources.list
apt-get update
apt-get install globaleaks
```
available distro_codenames are: precise, trusty, wheezy, jessie

### Configure GlobaLeaks
Now you can start configuring your freshly installed GlobaLeaks node by reading our [[Configuration Guide]]