This document show all the sequences, procedures and actions that the node admin admin must follow in order to have a successfully installed globaleaks node. GlobaLeaks is on **alpha release, therefore your feedback, expectation or supports is welcomed**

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

Its the main GlobaLeaks configuration, the information put on this interface impact directly with the presentation of the pages (title, description, subtitle, logo). This interface can be expanded based on how the adopters ask to us to enhance appearance flexibility.

### Receivers Configuration

Here an user can be registered, deleted, configured. The essential elements in this alpha release are:

  * name (would be show publicly by the node)
  * username (a working email address usable by the admin, to receive notification)
  * password (choosen by the admin and communicated to the receiver)

Optionally the Admin can setup an image portrait for the user.

### Contexts Configuration

The contexts are the core of the submission mechanism in GlobaLeaks. A *Context describe* a Contextualized kind of material that shall be submitted by the Whistleblower. A Context is something like "Corruption in GreyHawk" or "Whistleblowers of Public Company Water&Gas". A Context is composed by:

  * a Name (can't exist contexts with the same name) used to recognize the Context.
  * a Description (some lines able to make clear which kind of documents are expected, which kind of behaviours are under attention and, if available, some example of good whistleblows). **The goal of the description is to avoid to overload the job of the receivers**, you need to ask yourself, when planning a context: "Am I able to describe what's I want to obtain with clear words ?" If the answer is not, please plan your context better, because the man-time of the receivers is limited and has not to be wasted with every useless stuff that anonymous whistleblowers can supply.
  * the **submission fields** is the sequence of boxes that a whistleblower may or has to fill in order to complete the submission. The details requested in these fields helps in make to a whistleblower clear if the submission attemped fit in fact with the receivers are expecting for.

### Mail Configuration

Mail is  configuration to permit your node to send email to the Receivers (they receive a notification every time a new submission is present to one of them).

To configure an email system, the admin has to fill:

   * SMTP server address (It need to supports SMTP/TLS connection), and SMTP server port
   * username/password concerning you email address account on the SMTP server

Optionally can be modified the Notification Template. They are text with variables like:

    Hi, in %NodeName%, in %ContextName%

    You (%ReceiverName%) had received in %EventTime%, a Tip!
    1) %TipTorURL%
    2) %TipT2WURL%

    Best Regards,
    Your GlobaLeaks node.

And this kind of template, would produce an email like that:

![Notification Received](http://www.delirandom.net/__files/globaleaks/NotificationReceived.png)

### Advanced Configuration

This entry permit the admin to:

  * **Change the node password**.
  * and declare the hidden service name and public name (if supported) of the node. These value are used in Notification template, for create the direct link for the 

### Users Overview

This section show the database informations concerning the users, maybe used to verify that all of your users are using the node, or detect anomalies.

### Tips Overview

This section show the activity of the submission. Their status, context, amount of comments and files. Would help the node admin to understand which kind of activity happen in the node.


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