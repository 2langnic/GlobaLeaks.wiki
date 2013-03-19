Basic installation guide of GlobaLeaks from sources on Linux Ubuntu 12.04

=== Install Python and Git ===

<code>apt-get install python-setuptools python-pip git-core </code>

=== Install Globaleaks Platform ===

<code>git clone --recursive https://github.com/globaleaks/GlobaLeaks</code>

As Globaleaks is composed by a Backend and by a Client some dependencies are needed

==== Install GLBackend Dependencies Setup ====

```
$ virtualenv -p python2.7 glenv
$ source glenv/bin/activate
(glenv)$ pip install -r requirements.txt
$ export PYTHONPATH=`pwd`
```

=== Start GlobaLeaks ===

```
cd GlobaLeaks/GLBackend
./bin/startglobaleaks
```

After this the command line output will look like this:

```
root@globaleaks:/data/GlobaLeaks/GLBackend# ./bin/startglobaleaks 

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

==== Install Debian/Ubuntu init.d script ====

To run GlobaLeaks software automagically the following script can be used:

https://raw.github.com/globaleaks/GlobaLeaks/master/contrib/debian/globaleaks.init


To setup it and start GlobaLeaks with default argument follow these guidelines:
```
wget "https://raw.github.com/globaleaks/GlobaLeaks/master/contrib/debian/globaleaks.init"
mv globaleaks.init /etc/init.d/globaleaks
/etc/init.d/globaleaks
```

Some parametes of Globaleaks can be configured inside of the init script, for example:
```
# Start of Configurable Arguments
HOSTSLIST=127.0.0.1,localhost,www.example.org
LISTENINGPORT=8082
GLDIR=/data/globaleaks/dev
GLBACKENDDIR=${GLDIR}/GLBackend
GLCLIENTDIR=${GLDIR}/GLClient
GLENV=${GLDIR}/glenv/bin/activate
GLBACKEND_DAEMON=${GLBACKENDDIR}/bin/startglobaleaks
TMPDIR=${GLDIR}/temp
# End of Configurable Arguments
```

GlobaLeaks can be automatically started at boot time by executing:

```
update-rc.d globaleaks defaults
```

==== Run GlobaLeaks using a Tor Hidden Service ====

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

==== Access GlobaLeaks Hidden Service through Tor2Web proxy ====
If configured as Hidden Service (HS) Globaleaks will be also accessible through Tor2web at the following URI:

```
https://2rwejhgkn3c2z56g.tor2web.org
```