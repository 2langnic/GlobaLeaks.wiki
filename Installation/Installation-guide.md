The following guidelines show how to install and run a GlobaLeaks on a Linux system.

Before starting installing be sure to have read and satisfied the [[Technical Requirements]] .


NOTICE OF 16 APRIL 2013: THIS GUIDE IS OUTDATED AND IS GOING TO BE REWORKED (Delivery to be done with Debian Package in progress)

## Install Python and Git

<code>apt-get install python-setuptools python-pip git-core libjpeg-dev python-dev</code>

## Install and Run Globaleaks Platform
To Install and Run Globaleaks you need to:
 * a GlobaLeaks directory must be created;
 * the GlobaLeaks git repository must be cloned;
 * GLBackend debendencies must be installed

To this aim the following commands can be issued:
```
$ git clone --recursive https://github.com/globaleaks/GlobaLeaks
$ cd GlobaLeaks
$ virtualenv -p python2.7 glenv
$ source glenv/bin/activate
(glenv)$ pip install -r GLBackend/requirements.txt
$ export PYTHONPATH=`pwd`
```

### Automatic Script for Secure Globaleaks Deployment

Actually we are also deploying and testing an automatic script to allow secure GlobaLeaks deployment in automatic fashion. Users feedback is welcome.

Included in GlobaLeaks main tree, the script can be download at https://raw.github.com/globaleaks/GlobaLeaks/master/install.sh

### Start GlobaLeaks

```
cd GlobaLeaks/GLBackend
./bin/globaleaks
```

After this the command line output will look like this:

```
root@globaleaks:/data/GlobaLeaks/GLBackend# ./bin/globaleaks 

Welcome to GlobaLeaks
Please handle with extreme care.Actually, you should not even be running this thing. WTF are you doing?
Starting GlobaLeaks
2013-03-19 22:43:43+0100 [-] Log opened.
2013-03-19 22:43:43+0100 [-] twistd 12.3.0 (/usr/bin/python 2.7.3) starting up.
2013-03-19 22:43:43+0100 [-] reactor class: twisted.internet.epollreactor.EPollReactor.
2013-03-19 22:43:43+0100 [-] Node already configured
2013-03-19 22:43:43+0100 [-] Running start.
2013-03-19 22:43:43+0100 [-] Application starting on 8082
2013-03-19 22:43:43+0100 [-] Starting factory <cyclone.web.Application instance at 0x26c4440>
2013-03-19 22:43:43+0100 [-] GLBackend is now running
2013-03-19 22:43:43+0100 [-] Visit http://127.0.0.1:8082 to interact with me
2013-03-19 22:43:43+0100 [-] Visit http://localhost:8082 to interact with me
```

### Install Debian/Ubuntu init.d script

With Globlaekas is provided a Debian/Ubuntu init.d script that automagically permits to start/stop/restart it.

Included in GlobaLeaks main tree, the script can be download at https://raw.github.com/globaleaks/GlobaLeaks/master/contrib/debian/globaleaks.init

For its configuration please refer to the following guidelines: [[Linux Init Script]]

## Run GlobaLeaks using a Tor Hidden Service

GlobaLeaks interface can be exposed on a Tor Hidden Service (HS).

To install Tor software:
```
apt-get install tor
```

To configure Tor HS you must write a torrc file inside /etc/tor/torrc as following:
```
HiddenServiceDir /usr/local/var/lib/globalekshs/
HiddenServicePort 80 127.0.0.1:8082
```

Than you will have to start Tor by creating some working dirs and using its init script:

```
mkdir /usr/local/var/lib/globaleakshs/
/etc/init.d/tor start
```

After executing these command a Tor HS will be instantiated and it's url will be readable running:

```
cat /usr/local/var/lib/globaleakshs/hostname
2rwejhgkn3c2z56g.onion
```

Tor can be automatically started at boot time by executing:

```
update-rc.d tor defaults
```

The GlobaLeaks installation will be then accessible at the following URI:
```
http://2rwejhgkn3c2z56g.onion
```

## Access GlobaLeaks Hidden Service through Tor2Web proxy
If configured as Hidden Service (HS) Globaleaks will be also accessible through Tor2web at the following URI:

```
https://2rwejhgkn3c2z56g.tor2web.org
```


### STEP X - Start configuring globaleaks

Now you can start configuring your freshly installed GlobaLeaks node by reading our [[Configuration Guide]]