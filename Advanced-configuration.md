This section let advanced users to tweak deeply how globaleaks works.

## Advanced Settings
There are advanced settings that can be tweaked by creating modifying the file settings.py, that by default is stored in TODO: Where is settings.py? by default?

### Error Reporting
You can modify error reporting as documented on [Troubleshooting guide](https://github.com/globaleaks/GlobaLeaks/wiki/Troubleshooting-guide#error-reporting-via-email)


## Command Line Options

### Options
Below all the Command Line Options to start globaleaks

```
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

```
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
