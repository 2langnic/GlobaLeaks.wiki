This document shows all the sequences, procedures and actions that the node
admin must follow in order to complete a successful globaleaks installation.
This version of GlobaLeaks (0.2) is currently released as **alpha quality**
software, therefore your feedback, expectations and support is encouraged.

## First step: change your admin password

## Quick configuration GlobaLeaks

### Create your first context

### Create your first receiver

### Configure email

### Test submission

## Node Administration via Web interface
```
http://127.0.0.1:8082/login
```

Defaults credentials to log in are:

**login**: admin
**password**: globaleaks

Once logged in will be presented with the following screen:
![Logged in screenshot XXX move to github or https hosted site](http://www.delirandom.net/__files/globaleaks/once-logon.png)

The menu on the left represents the administrative subsections.

### Content Settings

This is the main GlobaLeaks configuration, the information that is put in this
interface will impact directly the presentation of the pages (title,
description, subtitle, logo).

Note: we are very open to expanding this interface with your need. So don't
hesitate to ask for some extra customization :).

### Receiver Configuration

Here a receiver can be registered, deleted, configured. The essential elements in
this alpha release are:

  * name: will be shown publicly by the node
  * username: a working email address that can be used by the receiver to
    receive notification. This will also be used by the receiver as a username
    for logging in.

  * password: choosen by the admin and communicated to the receiver. The
    receiver will then be able to change their password by logging in.

  * profile picture: (optional) the profile picture for the receiver. This is
    currently only configurable by the node administrator.

### Contexts Configuration

The contexts are central to the GlobaLeaks submission mechanism. A *Context*
identifies the topic of the whistleblowers submission. Examples of a context
could be "Corruption in GreyHawk" or "Whistleblowers of Public Company
Water&Gas".

A Context is composed by:

  * a name: this is used to identify and recognize the context in question.
    Note: there can't be two contexts with the same name

  * a description: this describes under which circumstances the whistleblower
    should select this context, what documents are to be expected from a
    submission to such context. The goal of the description is to avoid
    overloading receivers of such context with information that is not related
    to the context in question.
    You should do your best to describe what you expect to obtain in clear
    words. This is very important as it helps reduce the workload placed on
    receivers.

  * submission fields: is the form to be presented to the whistleblower and
    that they are reuqired to complete in order to complete a submission.
    These fields help the receiver get answers to common questions they wish to
    obtain from whistleblowers. It also assists the whistleblower in
    understanding if the context they have selected is indeed the right one for
    their submission.

### Mail Configuration

A mail server is required to allow your node to send emails to receivers.
Receivers will get a notification every time a new submission is created on the
node.

To configure an email system, the admin has to fill in:

  * SMTP server address (It need to supports SMTP/TLS connection), and an SMTP server port.
  * a username/password pair that will work with the above SMTP server.

Optionally the admin may modify the Notification Template. Such template includes variables.
Here is an example template:

    Hi, in %NodeName%, in %ContextName%

    You (%ReceiverName%) had received in %EventTime%, a Tip!
    1) %TipTorURL%
    2) %TipT2WURL%

    Best Regards,
    Your GlobaLeaks node.

This template will produce an email like the following:

![Notification Received XXX move to https hosted site or gh](http://www.delirandom.net/__files/globaleaks/NotificationReceived.png)

### Advanced Configuration

This allows the admin to:

  * **Change the node password**.
  * Declare the hidden service name and public name (if supported) of the
    node. These value are used in Notification template, for create the direct
    link for the tip.

### Users Overview

This section shows the database informations concerning the users, maybe used to
verify that all of your users are using the node, or detect anomalies.

### Tips Overview

This section shows the activity of the submission. Their status, context, amount
of comments and files. This helps the node admin understand which kind of
activity is happening on the node.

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