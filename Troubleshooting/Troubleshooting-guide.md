Troubleshooting has the goal to enhance your GlobaLeaks administration skill, in order to investigate in the issues that may happen, and supply to us with more detailed report.

## Installation issue
If you encounter installation issue and you are not able to successfully access GlobaLeaks web interface, you should always:
- Be sure to follow strictly the [[Installation Guide]] for installation
- Be sure to match the [[Technical Requirements]] for the hardware and operating system version

If those procedure didn't worked, write us or come on irc.oftc.net #globaleaks looking around for help.

## Log files 

GlobaLeaks does have different kind of log files and logging priority to facilitate the debugging at various level.

The log files are stored in the working dir, under the "log" directory, as follow:
 * globaleaks.log - Main application log
 * twisted.log - Logging/debugging HTTP requests and Twisted related issue
 * jsondump/ - Log of json I/O of each request into this directory

### GlobaLeaks Log

globaleaks.log contain the applicative log of GlobaLeaks. You can choose the working_dir using
the command line option --working-dir, and you can enhance the log verbosity using:

    --loglevel DEBUG
    --loglevel ERROR
    --loglevel INFO
    --loglevel CRITICAL (default option)

This will increase the amount of the event reported.

**Privacy Note**: some log entry of DEBUG and ERROR level, may contain information about the users
and about the file. This option is likely better if used only while troubleshooting and not 
in a stable production.

### Twisted Log

maybe enabled the twisted logging, using via command line the option:

    -t (or --twistd_log)

twistd.log contain the HTTP requests, with HTTP code and time of service. 
Some error information are presented also in twistd.log

twistd.log is now saved in a file, but starting the application without the init script, and
using the option:

    -n (or --nodaemon)

you can run globaleaks in foreground, and start stop easily the application.

### Json I/O Log

Using the option:

    --cyclone-debug=$NUMBER_MAJOR_THAN_ZERO (or -i)

you enable an extremely verbose logging activity, and inside the directory, you can found a
different file for every HTTP path contacted in the REST communications, with their requests
and response logged.

the $NUMBER_MAJOR_THAN_ZERO passed to the option, specify the amount of requestes/responses
that would be logged before the option deactiate.

## Error Reporting (via Email)
GlobaLeaks does support a method to catch all Python/Twisted language exception that represent software bugs, sending that via email as a way to preemptive detect issues.

By default this is enabled on globaleaks 0.2 and send application errors to the GlobaLeaks Project.
Tt's strongly advised to change the email for error reporting from settings.py at the line
error_reporting_email = your_email_address@domain.com
TODO: Add other configuration

## General overview 

TODO: Rewrite this section to make it easy to be understood after trying it via web

From the Administrator panel there are three *overview* option, they permit a general overview
of the database content and node usage. some anomalies may be spotted from this point of
view. The three view are: Tip usage (frequency of access, time to live, etc), Files reference
on the DB and eventually inconsistency with files stored but not recorded on the DB (nothing 
that can happen normally, but if the db is removed from a running node, the files related
would remain stored).


## User Interface troubleshooting (GLClient)
TODO: Write here how to debug GLClient issue and how to report them

