Troubleshooting has the goal to enhance your GlobaLeaks administration skill, in order to investigate in the issues that may happen, and supply to us with more detailed report.

## GLBackend troubleshooting 

The resource in GLBackend to investigate in the system are four, someone need to be enable at start

### Understand working_dir/_gldata/glbackend.log

glbackend.log contain the applicative log of GlobaLeaks. You can choose the working_dir using
the command line option --working-dir, and you can enhance the log verbosity using:

    --loglevel DEBUG
    --loglevel ERROR
    --loglevel INFO
    --loglevel CRITICAL (default option)

This will increase the amount of the event reported.

**Privacy Note**: some log entry of DEBUG and ERROR level, may contain information about the users
and about the file. This option is likely better if used only while troubleshooting and not 
in a stable production.

### Enabling working_dir/twistd.log 

maybe enabled the twisted logging, using via command line the option:

    -t (or --twistd_log)

twistd.log contain the HTTP requests, with HTTP code and time of service. 
Some error information are presented also in twistd.log

twistd.log is now saved in a file, but starting the application without the init script, and
using the option:

    -n (or --nodaemon)

you can run globaleaks in foreground, and start stop easily the application.

### Collect I/O in working_dir/_gldata/cyclone_debug

Using the option:

    --cyclone-debug=$NUMBER_MAJOR_THAN_ZERO (or -i)

you enable an extremely verbose logging activity, and inside the directory, you can found a
different file for every HTTP path contacted in the REST communications, with their requests
and response logged.

the $NUMBER_MAJOR_THAN_ZERO passed to the option, specify the amount of requestes/responses
that would be logged before the option deactiate.


### Admin Interface -> Overview

From the Administrator panel there are three *overview* option, they permit a general overview
of the database content and node usage. some anomalies may be spotted from this point of
view. The three view are: Tip usage (frequency of access, time to live, etc), Files reference
on the DB and eventually inconsistency with files stored but not recorded on the DB (nothing 
that can happen normally, but if the db is removed from a running node, the files related
would remain stored).


## GLClient troubleshooting
