# Node Administration via web interface

This document show all the sequences, procedures and actions that the node admin admin must follow in order to have a successfully installed globaleaks node.

## Starting GlobaLeaks

```
aaa
```

## Node Administration via web interface

connect to http://127.0.0.1:8082/

## Command line options

Some assumed default values, can be changed with command line options:

```
Options:
  -h, --help            show this help message and exit
  -n, --nodaemon        don't daemonize
  -s, --storm           enable storm debugging
  -p PORT, --port=PORT  TCP port used for listening
  -l LOGLEVEL, --loglevel=LOGLEVEL set log level
  -i IO, --io=IO        enable JSON I/O logging limiting number of
                        Request/Response (-1=disabled, 0=unlimited)
  -a HOST_LIST, --accept-host=HOST_LIST
                        specify a list comma separated of hostname acceptable
                        by the HTTP server[127.0.0.1,localhost] If some hosts
                        are specified, defaults are not more included in the
                        allowed list)
  -o SOCKS_HOST, --socks-host=SOCKS_HOST
                        Socks host to use for Tor
  -P SOCKS_PORT, --socks-port=SOCKS_PORT
                        Socks port to use for Tor
  -d, --disable-tor-socks
                        use tor socks for notification
  -u USER, --user=USER  the user to run as
  -g GROUP, --group=GROUP
                        the group to run as
  -w WORKING_PATH, --working-path=WORKING_PATH
                        define the glbackend working directory
  -c, --start-clean     start a clean globaleks install
  -k KILL, --kill=KILL  signal to send to the current twisted.pid process (if exists)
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