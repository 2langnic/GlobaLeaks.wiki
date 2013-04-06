# Node Administration via web interface

This document show all the sequences, procedures and actions that the node admin admin must follow in order to have a successfully installed globaleaks node.

## Starting GlobaLeaks
```
./bin/startglobaleaks
```

## Node Administration via web interface
```
http://127.0.0.1:8082/login
```

## Command line options

Some assumed default values, can be changed with command line options:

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

  -i IO                       enable JSON I/O logging limiting number of
  --io=IO                     Request/Response (-1=disabled, 0=unlimited)

  -a HOST_LIST                set a list comma separated of hostname acceptable
  --accept-host=HOST_LIST     by thehe HTTP server. If some hosts
                              are specified, defaults are not more included in the
                              allowed list)

  -o SOCKS_HOST               set Socks host to use for Tor
  --socks-host=SOCKS_HOST 

  -P SOCKS_PORT               set Socks port to use for Tor
  --socks-port=SOCKS_PORT

  -d                          enable Tor Socks for notification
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
## Default settings
```
Options Default Values:
  -n, --nodaemon        [default: False]
  -s, --storm           [default: False]
  -p PORT, --port=PORT  [default: 8082]
  -l LOGLEVEL, --loglevel=LOGLEVEL [default: -1]
  -a HOST_LIST, --accept-host=HOST_LIST [127.0.0.1,localhost]
  -o SOCKS_HOST, --socks-host=SOCKS_HOST [default: 127.0.0.1]
  -P SOCKS_PORT, --socks-port=SOCKS_PORT [default: 9050]
  -d, --disable-tor-socks [default: False]
  -u USER, --user=USER  [default: current_user]
  -g GROUP, --group=GROUP [default: current_user]
  -w WORKING_PATH, --working-path=WORKING_PATH [default: /data/devel/GlobaLeaks/GLBackend/working_dir]
  -c, --start-clean     [default: False]
  -k KILL, --kill=KILL  [default: don't kill]
```
## Init scripts