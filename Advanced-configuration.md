This section let advanced users to tweak deeply how globaleaks works.

## Advanced Settings

Certain settings


## Command Line Options

## Default Value
Command Line Options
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
## Command Line Options (Default Settings)

| Commandline   | Default  |
| ------------- |:-------------:| 
| --nodaemon   | False | 
| --storm      | False      |  
| --port | 8082      |   
| --loglevel | NONE      |  
| --jsondump | -1 (disabled)     |  
| --accept-host | 127.0.0.1,localhost      |  
| --socks-host | 127.0.0.1      |  
| --socks-port | 9050      |  
| --disable-tor-socks | TODO:CHECK      |  
| --user | if not specified runs as current user      |  
| --group | if not specified runs as current user      |  
| --working-path | TODO      |  
| --start-clean | Cleanup data of globaleaks installation      |  
| --kill | if not specified sends 0 signal      |  
