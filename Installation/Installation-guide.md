The following guidelines show how to install and run a GlobaLeaks on a Linux system.

Before starting installing be sure to have read and satisfied the [[Technical Requirements]] .

If you are installing on a Virtual Server, please read [OpenVZ Special Requirement](https://github.com/globaleaks/GlobaLeaks/wiki/Technical-requirements#openvz-special-requirements-nat)

### STEP 1 - Install Tor
You must install Tor to properly expose GlobaLeaks as a Tor Hidden Service (HS)

To install it read the procedure for [Tor Debian](https://www.torproject.org/docs/debian) installation howto or shortly (replacing DISTRIBUTION with your Debian distribution):
```
apt-get update
apt-get install python-software-properties
add-apt-repository 'deb http://deb.torproject.org/torproject.org precise main'
gpg --keyserver x-hkp://pool.sks-keyservers.net --recv-keys 0x886DDD89
gpg --export A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89 | apt-key add -
apt-get update
apt-get install tor tor-geoipdb curl
update-rc.d tor defaults # Set tor to automatically start on-boot
```

### STEP 2 - Install GlobaLeaks
Now you are going to install globaleaks, all of the operations must be run as root.

If you are running Ubuntu 12.04 the install procedure is very simple. You will just have to run a script that will securely upgrade your version of pip (to 1.3) and install the required python dependencies via pip.
```
# Run the GlobaLeaks Ubuntu 12.04 install script
apt-get install curl
curl https://raw.githubusercontent.com/globaleaks/GlobaLeaks/master/scripts/install-ubuntu-12_04.sh >> install-ubuntu-12_04.sh
chmod +x install-ubuntu-12_04.sh
./install-ubuntu-12_04.sh
```
Now GlobaLeaks is installed and all it's own data (db, files, logs) are written in **/var/globaleaks** directory.

### STEP 3 - Configure Tor
You must configure Tor to make GlobaLeaks working properly

Add configuration to support our Network Sandboxing configuration:
```
echo "VirtualAddrNetwork 10.23.47.0/10" >> /etc/tor/torrc
echo "AutomapHostsOnResolve 1" >> /etc/tor/torrc
echo "TransPort 9040" >> /etc/tor/torrc
echo "TransListenAddress 127.0.0.1" >> /etc/tor/torrc
echo "DNSPort 5353" >> /etc/tor/torrc
echo "DNSListenAddress 127.0.0.1" >> /etc/tor/torrc
```
This step will enable Tor listening on:
* **9050/tcp** for Socks (where globaleaks will use Socks Client to anonymize connections)
* **9040/tcp** for TransPort (where iptables's driven network sandbox will redirect all possible connection leaks of globaleaks)
* **5353/udp** for DNS query (where iptables's driven network sandbox will redirect all dns query of globaleaks)
 
### STEP 4 - Create Your Hidden Service

To configure Tor HS you must:
* Add to /etc/tor/torrc two additional configuration line 
```
echo "HiddenServiceDir /var/globaleaks/torhs/" >> /etc/tor/torrc
echo "HiddenServicePort 80 127.0.0.1:8082" >> /etc/tor/torrc
```
* Restart Tor
```
/etc/init.d/apparmor restart
/etc/init.d/tor restart
```
* Read a file containing your Tor HS hostname (that's a Tor generated files upon restart)
```
cat /var/globaleaks/torhs/hostname
2rwejhgkn3c2z56g.onion
```

* Write it down your Tor Hidden Service hostname

You need to write down your **Tor Hidden Service hostname**

This URL will let your globaleaks to became immediately accessible from Tor and Internet (without the strict need to have a registered public IP or a public hostname)

 * From Tor Darknet (Access with [Tor Browser Bundle](https://www.torproject.org/projects/torbrowser.html.en) directly on .onion address)

    Example: http://2rwejhgkn3c2z56g.onion

 * From Internet (with [Tor2web](http://tor2web.org) Proxy)

    Example: http://2rwejhgkn3c2z56g.tor2web.org (or your own or .tor2web.fi or .tor2web.blutmagie.de)

### STEP 5 - Start GlobaLeaks
Now start GlobaLeaks and check in the output that the application is starting properly.
```
/etc/init.d/globaleaks start
```

Please note that starting up globaleaks, will enforce with iptables:
* **network sandboxing** for user "globaleaks (all process's connections established by software running as user "globaleaks" are forced to go trough Tor)
* **firewall rules** for listening port of globaleaks 8082/tcp

### STEP 6 - Configure GlobaLeaks
Now you can start configuring your freshly installed GlobaLeaks node by reading our [[Configuration Guide]]

### STEP 7 - Setup GlobaLeaks to run automatically
When all the previous steps are fine and you are confident with the configuration, GlobaLeaks can be configured to start automatically on boot

```
update-rc.d globaleaks defaults # Set globaleaks to automatically start on-boot
```