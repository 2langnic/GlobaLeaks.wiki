This document show all the sequences, procedures and actions that the node admin admin must follow in order to have a successfully installed globaleaks node.

## Starting GlobaLeaks
```
./bin/globaleaks
```

## Node Administration via Web interface
```
http://127.0.0.1:8082/login
```

Defaults credentials to log on are:
login: admin
password: globaleaks

Once logged you will see a screenshot like this:
![Once logon screenshot](http://www.delirandom.net/__files/globaleaks/once-logon.png)

The menu on the left represents the administative subsections.

### Content Settings
### Receivers Configuration
### Contexts Configuration
### Mail Configuration
### Advanced Configuration

### Users Overview
### Tips Overview

## Command Line Options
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
```
## Command Line Options (Default Settings)
```
  -n                          False
  --nodaemon

  -s,                         False
  --storm

  -p PORT                     8082
  --port=PORT

  -l LOGLEVEL,                -1
  --loglevel=LOGLEVEL

  -i IO                       CRITICAL
  --io=IO

  -a HOST_LIST                127.0.0.1,localhost
  --accept-host=HOST_LIST


  -o SOCKS_HOST               127.0.0.1
  --socks-host=SOCKS_HOST 

  -P SOCKS_PORT               9050
  --socks-port=SOCKS_PORT

  -d                          True
  --disable-tor-socks

  -u USER                     [if not specified runs as current user]
  --user=USER

  -g GROUP                    [if not specified runs as current user]
  --group=GROUP

  -w WORKING_PATH             /GLBackend/working_dir
  --working-path=WORKING_PATH

  -c                          [if not specified restores previos globaleaks installation]
  --start-clean

  -k KILL                     [if not specified sends 0 signal]
  --kill=KILL
```