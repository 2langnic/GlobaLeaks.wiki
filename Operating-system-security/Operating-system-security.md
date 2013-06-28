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
TODO: Explain git tag signing policy used for sw release

### Python Dependency Downloading
GlobaLeaks does require to download a set of Python Dependencies and [PIP](http://www.pip-installer.org/en/latest/), the application used to download it, is known to have security weakness in the older version shipped in many Linux distribution.

In order to download the dependency securely, GlobaLeaks does install new version of PIP securely (by checking the integrity of the file hash), then using this secure PIP version to download dependencies.

This is implemented by Debian [install script](https://github.com/globaleaks/GlobaLeaks/blob/master/scripts/install-debian.sh).