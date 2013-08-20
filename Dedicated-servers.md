GlobaLeaks Project run several servers as a facility to help software development and project activities.

This page describe our architecture and has to be kept up to date with the latests changes.
We have now 6 servers for globaleaks stuff

### Public Wikis - publicsites.globaleaks.org
Public wikis and websites
It host https://www.tor2web.org , http://leakdirectory.org, http://wiki.tor2web.org, http://wiki.globaleaks.org
Have multiple IPs for SSL websites

* IPv4: 194.150.168.120/29
* IPv6: 2001:4ce8:cfff:2120::120/125
* ECDSA key fingerprint is 4f:40:cf:b4:93:2a:a6:6f:47:90:29:11:f6:0a:43:77
* HD: 20G
* RAM: 2GB
* SSH: 22

### Public Demo - demo.globaleaks.org
It host demo.globaleaks.org with a demo system of globaleaks, linked from the main website.

* IPv4: 194.150.168.64 
* IPv6 2001:4ce8:cfff:2064::64/128
* ECDSA key fingerprint is 1d:03:fb:2c:c3:bd:d4:eb:ac:96:b5:e4:fd:65:c8:3e
* HD: 10G
* RAM: 256MB + 512SWAP
* SSH: 22


### Development Demo dev.globaleaks.org
It host development demo dev.globaleaks.org with latests code commit (TO BE RESTORED)

* IPv4: 194.150.168.90 
* IPv6: 2001:4ce8:cfff:2090::90/128
* ECDSA key fingerprint is 3e:bf:95:d9:a1:e2:58:d1:d7:da:b1:42:15:0b:ab:47
* HD: 10G
* RAM: 256MB + 512SWAP
* SSH: 22

### Adopter's Demo adopters.globaleaks.org
Several unattended demo of globaleaks for early adopters.

It has a wildcard on *.demo.globaleaks.org
Have multiple IPs for adopter's demo

* IPv4: 194.150.168.116/30
* IPV6: 2001:4ce8:cfff:2116::116-119
* ECDSA key fingerprint is e1:61:b6:3e:b2:0b:ba:12:c7:44:d7:dd:06:a4:14:a0
* HD: 20G
* RAM: 256MB + 512SWAP
* SSH: 22

### Public Website & Debian Repository abracadabra.globaleaks.org
Public website (pulled from Git) and Debian repository where we upload globaleaks's packages.

It host https://globaleaks.org and http://deb.globaleaks.org .

* IPv4: 91.143.88.122
* IPv6: 2a02:180:a:25:300::1
* HD: 20G
* RAM: 2GB
* SSH: 22

### Physical Server for test VM - virtual.globaleaks.org
Physical Server with virtualization software to facilitate testing of VM images during sw development

* IPv4: 65.112.221.76 (also .77 .78 .79 .80)
* RSA key fingerprint is c7:c3:fb:02:e5:d0:41:92:73:8c:b1:09:18:bf:b9:fe
* HD: 80GB
* RAM: 4GB
* SSH: 22076
* OS: Debian 7.1 Kernel 3.2.46
* Hypervisor: xen-pvm 4.1.4
* Virtualization management daemon: Ganeti 2.5.2
* Virtual machines administrative web GUI: ganeti-webmgr 0.10

[Notes about this server](Notes-about-virtual.globaleaks.org-server)

We would like to thanks [AS 250](http://as250.net), [Moritz Blatz](http://http://www.headstrong.de/) and [Luca of Grid32](http://grid32.com) for kindly sponsoring us servers for free.