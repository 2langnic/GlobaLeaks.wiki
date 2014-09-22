The following guidelines show how to install and run a GlobaLeaks on a Linux system.

Before starting installing be sure to have read and satisfied the [[Technical Requirements]] .

If you are installing on a Virtual Server, please read [OpenVZ Special Requirement](https://github.com/globaleaks/GlobaLeaks/wiki/Technical-requirements#openvz-special-requirements-nat)

### STEP 1 - Install GlobaLeaks
Now you are going to install globaleaks, all of the operations must be run as root.

If you are running Ubuntu 12.04 or 14.04 the install procedure is very simple. You will just have to run a script that will securely upgrade your version of pip (to 1.3) and install the required python dependencies via pip.
```
# Run the GlobaLeaks Ubuntu 12.04/14.04 install script
wget https://raw.githubusercontent.com/globaleaks/GlobaLeaks/master/scripts/install.sh
chmod +x install.sh
./install.sh
```
Now GlobaLeaks is installed and all it's own data (db, files, logs) are written in **/var/globaleaks** directory.

### STEP 2 - Configure Tor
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
 
### STEP 3 - Create Your Hidden Service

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

### STEP 4 - Start GlobaLeaks
Now start GlobaLeaks and check in the output that the application is starting properly.
```
/etc/init.d/globaleaks start
```

Please note that starting up globaleaks, will enforce with iptables:
* **network sandboxing** for user "globaleaks (all process's connections established by software running as user "globaleaks" are forced to go trough Tor)
* **firewall rules** for listening port of globaleaks 8082/tcp

### STEP 5 - Configure GlobaLeaks
Now you can start configuring your freshly installed GlobaLeaks node by reading our [[Configuration Guide]]