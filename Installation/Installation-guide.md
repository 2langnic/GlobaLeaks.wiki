The following guidelines show how to install and run a GlobaLeaks on a Linux system.

Before starting installing be sure to have read and satisfied the [[Technical Requirements]] .

### STEP X - Install Tor
You must install Tor to properly expose GlobaLeaks as a Tor Hidden Service (HS)

To install it read the procedure for [Tor Debian](https://www.torproject.org/docs/debian) installation howto or shortly (replacing DISTRIBUTION with your Debian distribution):

```
echo "deb http://deb.torproject.org/torproject.org <DISTRIBUTION> main" >> /etc/apt/sources.list
gpg --keyserver x-hkp://pool.sks-keyservers.net --recv-keys 0x886DDD89
gpg --export A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89 | sudo apt-key add -
apt-get update
apt-get install tor tor-geoipdb torsocks
update-rc.d tor defaults # Set tor to automatically start on-boot
```

### STEP X - Install GlobaLeaks
Now you are going to install globaleaks, all of the operations must be run as root.

The installation procedure is anonymized trough Tor.

A user **globaleaks** will be created automatically on the system.

To install it follow the procedure below:
```
echo "deb http://deb.globaleaks.org/ unstable/" >> /etc/apt/sources.list
torsocks gpg --keyserver x-hkp://pool.sks-keyservers.net --recv-keys 0x24045008
torsocks gpg --export gpg --export B353922AE4457748559E777832E6792624045008 | sudo apt-key add -
torsocks apt-get update
torsocks apt-get install globaleaks
update-rc.d globaleaks defaults # Set globaleaks to automatically start on-boot
```

Now GlobaLeaks is installed and all it's own data (db, files, logs) are written in **/var/globaleaks** directory.

### STEP X - Configure Tor
You must configure Tor to make GlobaLeaks working properly

Add configuration to support our Network Sandboxing configuration:
```
wget -O /tmp/torrc https://github.com/globaleaks/GLBackend/raw/master/staticdata/torrc
TODO: Replace the command below with filesystem and remove the one above 
cat /tmp/torrc >> /etc/tor/torrc
```
This step will enable Tor listening on:
* **9050/tcp** for Socks (where globaleaks will use Socks Client to anonymize connections)
* **9040/tcp** for TransPort (where iptables's driven network sandbox will redirect all possible connection leaks of globaleaks)
* **5353/udp** for DNS query (where iptables's driven network sandbox will redirect all dns query of globaleaks)
 
### STEP X - Create Your Tor Hidden Service

To configure Tor HS you must:
* Add to /etc/tor/torrc two additional configuration line 
```
echo "HiddenServiceDir /var/globaleaks/torhs/" >> /etc/tor/torrc
echo "HiddenServicePort 80 127.0.0.1:8082" >> /etc/tor/torrc
```

* Create directory to hold TorHS key
```
chgrp debian-tor /var/globaleaks/torhs/
chmod g+rwx /var/globaleaks/torhs/
```

* Restart Tor
```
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
```
Example: http://2rwejhgkn3c2z56g.onion
```
 * From Internet (with [Tor2web](http://tor2web.org) Proxy)
```
Example: http://2rwejhgkn3c2z56g.tor2web.org
```

### STEP X - Start globaleaks
Now start globaleaks and check in the output that the application is starting properly.
```
/etc/init.d/globaleaks start
```

Please note that starting up globaleaks, will enforce with iptables:
* **network sandboxing** for user "globaleaks (all process's connections established by software running as user "globaleaks" are forced to go trough Tor)
* **firewall rules** for listening port of globaleaks 8082/tcp

### STEP X - Start configuring globaleaks
Now you can start configuring your freshly installed GlobaLeaks node by reading our [[Configuration Guide]]


For its configuration please refer to the following guidelines: [[Linux Init Script]]