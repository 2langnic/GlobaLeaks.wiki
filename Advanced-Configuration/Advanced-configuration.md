This section show how advanced users could tweak advanced globaleaks settings by explaining:
* settings.py file
* command line arguments
* init script

## Advanced Settings
There are advanced settings that can be tweaked by modifying the file settings.py of the software that's stored by default in 

### Editing warning
Currently to edit advanced settings you should do something "hackish", by tweaking directly the code of settings.py and rebuilding a package of globaleaks (that maybe tricky too).

Additionally consider that with command line is possible to override some settings, as explained below.

We are working on making all [Advanced Configuration configurable from UI](https://github.com/globaleaks/GlobaLeaks/issues/143) in upcoming release.

### Find your settings.py
Settings.py contain the configuration.
This file sit in different places depending on the linux distribution. To find out where globaleaks settings.py has been installed execute:

    find /usr/share -name settings.py

That is the file you should edit to change default values for GlobaLeaks advanced settings

After editing settings.py the following command need to be executed:

    python -mcompileall /path/of/file/settings.py

### Maximum file size
This is the maximum file size that user is allowed to upload.
By default the maximum file size allowed is 30Mb .

    self.max_file_size = (30 * 1024 * 1024) # 30 Mb

### Data Retention Policy
GlobaLeaks by default does automatic cleanup of all data that cross trough it's system.

This means that all data associated with a Submission stored in a Tip will be deleted when it will expire.

The expiration date of a Tip is very important to define for how much time you are going to keep those data live in your globaleaks node.

By default this is configured to automatically delete all submissions's data older than 15 days.

You can tweak this value by indicating the amount of days with this setting:

    self.tip_seconds_of_life = (3600 * 24) * 15

Additionally you can further finely tune after how much time you want to delete submission that has been created by whistleblower, but still not confirmed/finalzed. By default this value is 3 days.

    self.submission_seconds_of_life = (3600 * 24) * 3

### Tor2web Access Policy
A GlobaLeaks node, by running over Tor Hidden Service, is reachable also trough Tor2web by all it's different users.

GlobaLeaks allow setting up a fine tuned Tor2web access policy to enable or disable access by various users of the system (whistleblower, receiver, admin).

The access policy can be setup by modifying the settings as follow:

    # transport security defaults
    self.tor2web_permitted_ops = {
        'admin': True,
        'submission': True,
        'tip': True,
        'receiver': True,
        'unauth': True
    }

* admin: Access admin interface
* submission: Whistleblower submissions
* tip: Access to Tip (both Whistleblower and Receiver)
* receiver: Access Receiver Preferences and Tip List
* unauth: Access main page and submission page with no ability to apply for it.

Additionally please notes that in order to install [Tor2web](https://github.com/globaleaks/tor2web-3.0) you should configure it in [Translation Mode](https://github.com/globaleaks/Tor2web-3.0/wiki/Configuring-Tor2web#translation-mode)

### Bruteforce detection
Globaleaks does implement early brute force detection features, that log brute force attempt to Receiver and report into the log files. This feature will be improved with [Password Lockout](https://github.com/globaleaks/GlobaLeaks/issues/48) upcoming feature.

    self.failed_login_alarm = 5

### Error Reporting
You can modify error reporting as documented on [Troubleshooting guide](https://github.com/globaleaks/GlobaLeaks/wiki/Troubleshooting-guide#error-reporting-via-email)

## Command Line Options

GlobaLeaks can be started with many different settings, several useful for debugging while others useful to override particular way of using it.

### Options
Below all the Command Line Options to start globaleaks

    Options:
      -h                          show this help message and exit
      --help

      -n                          don't daemonize
      --nodaemon

      -s,                         enable storm debugging    
      --storm

      -p PORT                     set TCP port used for listening
      --port=PORT

      -l LOGLEVEL,                set log level
      --loglevel=LOGLEVEL

      -i IO                       enable JSON I/O logging and limits number of
      --io=IO                     logged Requests/Responses (-1=disabled, 0=unlimited)

      -a HOST_LIST                set the list comma separated of hostname acceptable
      --accept-host=HOST_LIST     by thehe HTTP server. If some hosts
                                  are specified, defaults are not more included in the
                                  allowed list)

      -o SOCKS_HOST               set Socks host to use for Tor
      --socks-host=SOCKS_HOST 

      -P SOCKS_PORT               set Socks port to use for Tor
      --socks-port=SOCKS_PORT

      -d                          enable Tor Socks for notifications
      --disable-tor-socks

      -u USER                     set the user to run as
      --user=USER

      -g GROUP                    set the group to run as
      --group=GROUP

      -w WORKING_PATH             set the glbackend working directory
      --working-path=WORKING_PATH

      -c                          start a clean globaleks install
      --start-clean

      -k KILL                     send specified signal to the current twisted.pid process (if exists)
      --kill=KILL

      -v                          show the version of the software
      --version

### Default Settings

| Commandline   | Default  | Note
| ------------- |:-------------:| -------------:| 
| --working-path | TODO:      |  Data directory where globaleaks will write db, files and logs |
| --port | 8082      |   Port where globaleaks should listen |
| --loglevel | NONE      |  Log Level NONE, CRITICAL, ERROR, INFO, DEBUG |
| --jsondump | -1 (disabled)     |  Enable dump of JSON I/O |
| --accept-host | 127.0.0.1,localhost      |  Web Virtualhost to which GlobaLeaks answer ||
| --socks-host | 127.0.0.1      |  Socks Server hostname for Tor Anonymity ||
| --socks-port | 9050      |  Socks Server port for Tor Anonymity ||
| --disable-tor-socks | N/A      |  Disable use of Tor for Anonymity |
| --user | if not specified runs as current user      |  Run globaleaks as this specific user | 
| --group | if not specified runs as current user      |  Run globaleaks as this specific group |
| --start-clean | N/A      | Cleanup globalaeks installation |
| --kill | if not specified sends 0 signal      | Kill running globaleaks |
| --nodaemon   | False | To avoid globaleaks going in background |
| --storm      | False      |  TODO: What does it do |


## Init Settings
The globaleaks init script is configurable in several parameters depending on your setup requirements.

You can edit them directly in /etc/init.d/globaleaks , in near future we should split those info to a dedicated config file.

In particular init let you customize:

### Data Settings
Where all the globaleaks data (database, files, logs, torhs key) will be written.

```
# WORKING_DIR
#   must be configured with the daemon working directory
WORKING_DIR=/var/globaleaks/
```

### Systems Settings
Many systems settings related to the environment and technical parameters with which globaleaks is run.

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


## Cover traffic widget

It is possible to generate cover traffic to your GlobaLeaks node by embedding a widget on various websites.

It shall be loaded as an IFRAME and every viewer of your side will load it and perform random delayed and with random payload size requests to your tor2web node.

The code snippet to deploy it is: 

```
<iframe src="https://myleaksite.tor2web.org/antanistaticmap/decoy.html"></iframe>
```