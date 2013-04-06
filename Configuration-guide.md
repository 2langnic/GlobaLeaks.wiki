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
/bin/startglobaleaks --help

Options:
  -h, --help            show this help message and exit
  -n, --nodaemon        don't daemonize [default: False]
  -s, --storm           enable storm debugging [default: False]
  -p PORT, --port=PORT  TCP port used for listening (default: 8082)
  -l LOGLEVEL, --loglevel=LOGLEVEL
                        set log level: [default: CRITICAL]
  -i IO, --io=IO        enable JSON I/O logging limiting number of
                        Request/Response (-1=disabled, 0=unlimited) [default:
                        -1]
  -a HOST_LIST, --accept-host=HOST_LIST
                        specify a list comma separated of hostname acceptable
                        by the HTTP server[127.0.0.1,localhost] If some hosts
                        are specified, defaults are not more included in the
                        allowed list)
  -o SOCKS_HOST, --socks-host=SOCKS_HOST
                        Socks host to use for Tor [default: 127.0.0.1]
  -P SOCKS_PORT, --socks-port=SOCKS_PORT
                        Socks port to use for Tor [default: 9050]
  -d, --disable-tor-socks
                        use tor socks for notification [default: False]
  -u USER, --user=USER  the user to run as. [default: current_user]
  -g GROUP, --group=GROUP
                        the group to run as. [default: current_user]
  -w WORKING_PATH, --working-path=WORKING_PATH
                        define the glbackend working directory [default:
                        /data/devel/GlobaLeaks/GLBackend/working_dir]
  -c, --start-clean     start a clean globaleks install [default: False]
  -k KILL, --kill=KILL  signal to send to the current twisted.pid process (if
                        exists), [default: don't kill]
```

## Default settings
## Init scripts