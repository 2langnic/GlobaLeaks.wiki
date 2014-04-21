GlobaLeaks does implement several security features that are enforced trough the Operating System (Linux).


### Reduced Privileges
GlobaLeaks does run under a dedicated user and group "globaleaks" and is able to read/write by default only in /var/globaleaks/ directory where all the data managed by the application.

This is implemented by [Debian packaging](https://github.com/globaleaks/GLBackend/blob/master/debian/postinst) configuration.

### Network Firewall
GlobaLeaks have a very strict firewall rules that only allow inbound and outbound connections from 127.0.0.1 (where Tor is running with Tor Hidden Service). 

This is implemented with iptables, part of [/etc/init.d/globaleaks](https://github.com/globaleaks/GLBackend/blob/master/debian/globaleaks.init) startup script.

### Network Sandboxing
GlobaLeaks does automatically apply network sandboxing to all outbound communications that get automatically "torrified" (sent trough Tor), being outbound tcp connections or dns query for name resolution.

This is implemented with iptables, part of [/etc/init.d/globaleaks](https://github.com/globaleaks/GLBackend/blob/master/debian/globaleaks.init) startup script.

### Filesystem Sandboxing
GlobaLeaks is strictly sandboxed by the use of AppArmor, preventing the application from reading/writing outside what it's strictly required to run and preventing to run other applications. 
Even in case of application break-in, this will make extremely difficult for the attacker to do anything on the system.

This feature is better detailed [here](https://github.com/globaleaks/GlobaLeaks/issues/126) .

### Package Signing
GlobaLeaks is distributed with a Debian Package that's digitally signed with [GlobaLeaks Signing Key](http://pgp.mit.edu:11371/pks/lookup?op=vindex&search=0x32E6792624045008) .
This allow to securely install and upgrade globaleaks. The [[Installation Guide]] does explain how to do it.

### Source Code Signing

Every software release is signed in two ways:

#### git tag signing

A tag is created upon release on both GLClient and GLBackend:

https://github.com/globaleaks/GLClient/releases

https://github.com/globaleaks/GLBackend/releases

These tags are signed with the personal PGP key of the developer signing the release.

This can be one of the below people:

```
pub   4096R/150FE210 2011-10-23 [expires: 2014-05-04]
      Key fingerprint = 46E5 EF37 DE26 4EA6 8DCF  53EA E3A2 1297 150F E210
uid                  Arturo Filastò <art@torproject.org>
uid                  Arturo Filastò <arturo.filasto@logioshermes.org>
uid                  Arturo Filastò <arturo@filasto.net>
uid                  Arturo Filastò <art@fuffa.org>
uid                  Arturo Filastò <art@globaleaks.org>
sub   4096R/F423B27C 2011-10-23 [expires: 2014-05-04]
```

```
pub   1024D/0xC6765430 2009-08-25 [expires: 2014-05-31]
      Key fingerprint = 341F 1A8C E2B4 F4F4 174D  7C21 B842 093D C676 5430
uid                    vecna <vecna@s0ftpj.org>
uid                    Claudio Agosti <claudio.agosti@logioshermes.org>
uid                    vecna (a Random GlobaLeks Developer) <vecna@globaleaks.org>
uid                    vecna <vecna@delirandom.net>
uid                    Planck's constant (6.626068) <vecna@winstonsmith.org>
uid                    Claudio <vecna@sikurezza.org>
sub   3360g/0x70D50BBA 2012-10-10 [expires: 2014-05-31]
sub   3072g/0xE8157737 2009-08-25 [expires: 2014-05-31]
```

```
pub   1024D/D9A950DE 2009-05-10 [expires: 2015-04-01]
      Key fingerprint = C1ED 5C8F DB6A 1C74 A807  5695 91EC 9BB8 D9A9 50DE
uid                  Giovanni 'evilaliv3' Pellerano <giovanni.pellerano@evilaliv3.org>
uid                  Giovanni 'evilaliv3' Pellerano <evilaliv3@globaleaks.org>
uid                  Giovanni 'evilaliv3' Pellerano <giovanni.pellerano@logioshermes.org>
sub   4096g/50A7F150 2009-05-10 [expires: 2015-04-01]
```

#### debian repository signing

The debian repository is then signed using the method described in the [securing debian howto](http://www.debian.org/doc/manuals/securing-debian-howto/ch7.en.html#s-deb-pack-sign).

The PGP key being used is the following:

```
pub   4096R/24045008 2013-04-16 [expires: 2016-04-07]
      Key fingerprint = B353 922A E445 7748 559E  7778 32E6 7926 2404 5008
uid                  GlobaLeaks software signing key <info@globaleaks.org>
sub   4096R/9D111F84 2013-04-16 [expires: 2016-04-07]
```

### Python Dependency Downloading
GlobaLeaks does require to download a set of Python Dependencies and [PIP](http://www.pip-installer.org/en/latest/), the application used to download it, is known to have security weakness in the older version shipped in many Linux distribution.

In order to download the dependency securely, GlobaLeaks does install new version of PIP securely (by checking the integrity of the file hash), then using this secure PIP version to download dependencies.

This is implemented by Debian [install script](https://github.com/globaleaks/GlobaLeaks/blob/master/scripts/install-debian.sh).