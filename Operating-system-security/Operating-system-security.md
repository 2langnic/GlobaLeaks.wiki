GlobaLeaks does implement several security features that are enforced trough the Operating System (Linux).


### Reduced Privileges
GlobaLeaks does run under a dedicated user and group "globaleaks" and is able to read/write by default only in /var/globaleaks/ directory where all the data managed by the application.

This is implemented by [Debian packaging](https://github.com/globaleaks/GlobaLeaks/blob/debian/debian/globaleaks.postinst) configuration.

### Network Firewall
GlobaLeaks have a very strict firewall rules that only allow inbound and outbound connections from 127.0.0.1 (where Tor is running with Tor Hidden Service).

This is implemented with iptables, part of [/etc/init.d/globaleaks](https://github.com/globaleaks/GlobaLeaks/blob/debian/debian/globaleaks.init) startup script.

### Network Sandboxing
GlobaLeaks does automatically apply network sandboxing to all outbound communications that get automatically "torrified" (sent trough Tor), being outbound tcp connections or dns query for name resolution.

This is implemented with iptables, part of [/etc/init.d/globaleaks](https://github.com/globaleaks/GlobaLeaks/blob/debian/debian/globaleaks.init) startup script.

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

A tag is created upon release on `GlobaLeaks.git`. These tags are signed with
the personal PGP key of the developer signing the release.

#### debian repository signing

The debian repository is then signed using the method described in the [securing debian howto](http://www.debian.org/doc/manuals/securing-debian-howto/ch7.en.html#s-deb-pack-sign).

The PGP key being used is the following:

```
pub   4096R/24045008 2013-04-16 [expires: 2016-04-07]
      Key fingerprint = B353 922A E445 7748 559E  7778 32E6 7926 2404 5008
uid                  GlobaLeaks software signing key <info@globaleaks.org>
sub   4096R/9D111F84 2013-04-16 [expires: 2016-04-07]
```
