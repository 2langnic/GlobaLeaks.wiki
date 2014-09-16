This section show how advanced users could tweak advanced globaleaks settings by explaining:
* [Init Script Settings](https://github.com/globaleaks/GlobaLeaks/wiki/Advanced-configuration#init-script-settings)
* [Command Line Arguments](https://github.com/globaleaks/GlobaLeaks/wiki/Advanced-configuration#command-line-arguments)
* [GlobaLeaks Widget](https://github.com/globaleaks/GlobaLeaks/wiki/Advanced-configuration#globaleaks-widget)
* [Cover Traffic Widget](https://github.com/globaleaks/GlobaLeaks/wiki/Advanced-configuration#globaleaks-widget)

## Init Script Settings
### Data Settings
Where all the globaleaks data (database, files, logs, Tor HS key) will be written.

```
# WORKING_DIR
#   must be configured with the daemon working directory
WORKING_DIR=/var/globaleaks/
```

### System Settings
Many system settings related to the environment and technical parameters with which globaleaks is run.

```
# USER = [user_name]
#   permits to configure the USER privileges of the globaleaks process
USER=globaleaks

# GROUP = [group_name]
#   permits to configure the GROUP privileges of the globaleaks process
GROUP=globaleaks

# LISTENINGPORT = [port_number]
#   permits to configure a port at which globaleaks process will bind to
LISTENING_PORT=8082
```

### Virtualhost

Virtual hosts from which globaleaks respond to (other than TorHS) .

To be used if you are exposing GlobaLeaks to the LAN (for example on local IP such as 192.168.x.x).

Please keep in mind to tweak also firewall configuration.

```
# HOST = [ip_address, hostname, other_hostname]
#   permits to configure a list of hosts at which globaleaks will be reachable
HOSTS_LIST=127.0.0.1,localhost
```


### Network Sandboxing
Enable or disable network sandboxing (to prevent leaks outside Tor)

```
# NETWORKSANDBOX = 0/1
#   permits to enable network sandboxing; requires iptables
NETWORK_SANDBOXING=1
```

### Firewall
Enable a strict firewall to allow, by default, only connection from localhost to localhost (Tor).

To be used if you are exposing GlobaLeaks to the LAN (for example on local IP such as 192.168.x.x).

Please keep in mind to tweak also Virtualhost configuration.

If you need to open up your node to be reachable from an internal network or internet, you should tweak at the same time ALLOWED_DST_IP, ALLOWED_SRC_IP, HOSTS_LIST .

```
# ALLOWED_DST_IP = ( ip_address1,  ip_address2, ... )
#   permits to configure a list of ip address used for outbound connections
ALLOWED_SRC_IP=( 127.0.0.1 )

# ALLOWED_SRC_IP = ( ip_address1,  ip_address2, ... )
#   permits to configure a list of ip address used for inbound connections
ALLOWED_DST_IP=( 127.0.0.1 )
```

### Tor integration
Technical parameters for strict integration with Tor.

```
# TORSOCKSPORT = [port_number]
#   permits to configure a Tor Sock Port for outbound connections
TORSOCKSPORT=9050

# TORTRANSPORT = [port_number]
#   permits to configure a Tor Trans Port for outbound connections
TORTRANSPORT=9040

# TORDNSPORT = [port_number]
#   permits to configure a Tor DNS Port for outbound connections
TORDNSPORT=5353
```

## Tor and Internet exposition 
Parameter usable to specify the Tor Hidden Service (enabled by default)

```
# TOR_DIR
#   this contain the Tor hidden service directory
TOR_DIR=/var/globaleaks/torhs/
```

This parameter specify where the Tor hidden service hostname is fetch. The hidden service address is refreshed every time this address change (and update the database value, used in notification URLs). 
If the public website (commonly the tor2web version of the HS) is not configured, is generated a Tor2Web URL using the proxy services of **onion.to**

If the public website is already configured, is never replaced. Therefore a dedicated public site can be configured without being replaced.

## Command Line Arguments

GlobaLeaks can be started with many different settings, several useful for debugging while others useful to override particular way of using it.

### Options
Below all the Command Line Options to start GlobaLeaks

    Options:
      -h,                             show this help message and exit
      --help

      -n,                             don't daemonize
      --nodaemon

      -l LOGLEVEL,                    set log level
      --loglevel=LOGLEVEL

      -s,                             enable storm debugging    
      --storm

      -j HTTP_LOG,                    enable HTTP I/O logging
      --http-log=HTTP_LOG

      -i IP                           IP address(s) used for listening                     
      --ip=IP

      -p PORT                         TCP port used for listening
      --port=PORT

      -a HOST_LIST                    set the list comma separated of hostname acceptable
      --accept-host=HOST_LIST         by the HTTP server. If some hosts
                                      are specified, defaults are not more included in the
                                      allowed list)

      -o SOCKS_HOST                   set Socks host to use for Tor
      --socks-host=SOCKS_HOST 

      -P SOCKS_PORT                   set Socks port to use for Tor
      --socks-port=SOCKS_PORT

      -d                              enable Tor Socks for notifications
      --disable-tor-socks

      -D TOR_DIR                      Tor directory, acquire hidden service and set onion.to
      --tor-dir=TOR_DIR               proxy

      -H HIDDEN_SERVICE               hidden service (http:// needed)
      --hidden-service=HIDDEN_SERVICE

      -T PUBLIC_WEBSITE               public website url (https:// needed)
      --tor2web=PUBLIC_WEBSITE

      -u USER                         set the user to run as
      --user=USER

      -g GROUP                        set the group to run as
      --group=GROUP

      -w WORKING_PATH                 set the glbackend working directory
      --working-path=WORKING_PATH

      -c                              start a clean globaleks install
      --start-clean

      -k KILL                         send specified signal to the running globaleaks process (if exists)
      --kill=KILL

      -C GLC_PATH                     specify GLClient path
      --glcpath=GLC_PATH

      -R RAMDISK                      optionally specify a path used by GnuGP operations
      --ram-disk=RAMDISK

      -v                              show the version of the software
      --version

### Default Settings

| Commandline   | Default  | Note
| ------------- |:-------------:| -------------:|
| --nodaemon   | False | To avoid globaleaks going in background |
| --loglevel | None | Log Level NONE, CRITICAL, ERROR, INFO, DEBUG |
| --storm | False | Enable database debug |
| --http-log | -1 (disabled) | Enable dump of HTTP I/O |
| --ip | 127.0.0.1 | IP to which GlobaLeaks answers |
| --port | 8082 | PORT to which GlobaLeaks answers |
| --accept-host | 127.0.0.1,localhost | Web Virtualhost to which GlobaLeaks answers |
| --socks-host | 127.0.0.1 | Socks Server hostname for Tor Anonymity |
| --socks-port | 9050 | Socks Server port for Tor Anonymity |
| --disable-tor-socks | None | Disable use of Tor for Anonymity |
| --tor-dir | /var/globaleaks/torhs | Set tor directory from which acquire hidden service and set onion.to                         proxy |
| --hidden-service | None | Specify Hidden Service to use |
| --public-service | None | Specify Tor2web URL to use |
| --working-path | /var/globaleaks | Data directory where globaleaks will write db, files and logs |
| --user | if not specified runs as current user | Run globaleaks as this specific user | 
| --group | if not specified runs as current user | Run globaleaks as this specific group |
| --start-clean | None | Cleanup globalaeks installation |
| --kill | if not specified sends 0 signal | Kill running globaleaks |
| --ram-disk | None | Optionally specify a path used by GnuGP operations

## GlobaLeaks widget
On various circumstances it would be necessary to open globaleaks from an existing website and on such situations it would be interesting to exploit iframe capabilities in order to prevent user access to be logged into browsers history. To this aim the following widget has been designed.
The idea at the base is really simple; to make use of it you need to embed a simple javascript on your page and then include (and style as you prefer) a link that when clicked will run GlobaLeaks inside an iframed page.

The code snippet to deploy is:
```
<script type="text/javascript">
function globaleaks(url) {
    document.body.style.margin = "0";
    document.body.style.padding = "0";
    document.body.style.height = "100%";
    document.body.style.border =  "none";
    document.body.innerHTML='' +
        '<iframe src="' + url + '" height="100%" width="100%" frameBorder="0" style="overflow-y: auto; overflow-x: hidden;">' +
        '    Your browser does not support inline frames.' +
        '</iframe>';
}
</script>
```

Then from the existing initiative site you would be able to include a link like the following:
```
<a href="javascript:globaleaks('https://www.globaleaks.org')">Blow the Whistle!</a>
```

## Cover traffic widget

It is possible to generate cover traffic to your GlobaLeaks node by embedding a widget on various websites.

It shall be loaded as an IFRAME and every viewer of your side will load it and perform random delayed and with random payload size requests to your tor2web node.

The code snippet to deploy it is: 

```
<iframe src="https://myleaksite.tor2web.org/antanistaticmap/decoy.html"></iframe>
```