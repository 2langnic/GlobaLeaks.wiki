Basic installation guide of GlobaLeaks from sources on Linux Ubuntu 12.04

=== Install Python and Git ===

<code>apt-get install python-setuptools python-pip git-core </code>

=== Install Globaleaks Platform ===

<code>git clone --recursive https://github.com/globaleaks/GlobaLeaks</code>

As Globaleaks is composed by a Backend and by a Client some dependencies are needed

==== Install GLBackend Dependencies Setup ====

```
$ virtualenv -p python2.7 glenv
$ source glenv/bin/activate
(glenv)$ pip install -r requirements.txt
$ export PYTHONPATH=`pwd`
```

=== Start GlobaLeaks ===

```
cd GlobaLeaks/GLBackend
./bin/startglobaleaks
```

After this the command line output will look like this:

```
root@globaleaks:/data/GlobaLeaks/GLBackend# ./bin/startglobaleaks 

MMMMMMMMM.$$$$$$$$$$$$$$$Z.DNNNNNNNNNNNNNNN .NNNNNNNNNNNNNNNZ.NNNNNNNNNNNNNNNN M
MMMMMMMM Z$ZZZZZZZZZZZZZ$..NNNNNNNNNNNNNNN7.NNNNNNNNNNNNNNNN.NNNNNNNNNNNNNNNNM.M
MMMMMMM.,Z$ZZZZZZZZZZZZZ=.NNNNNNNNNNNNNNNM.NNNNNNNNNNNNNNNN.DNNNNNNNNNNNNNNNNM.M
MMMMMM+.ZZZZZZZZZZZZZZZZ.MNNNNNNNNNNNNNNM.NNNNNNNNNNNNNNNN ,NNNNNNNNNNNNNNNNNM.M
MMMMMN.$ZZZZZZZZZZZZZZ$.NNNNNNNNNNNNNNNN.:NNNNNNNNNNNNNNM=.NNNNNNNNNNNNNNNNNNM.M
MMMMM.Z$ZZZZZ$ZZZZZZZ$.ZNNNNNNNNNNNNNNN..NNNNNNNNNNNNNNN$.NNNNNNNNNNNNNNNNNNNM.M
MMMM.IZZZZZ~.+ZZZZZZ$..MNNNNM..NNNNNNN8.NNNNNN..NNNNNNNN.MNNNNN..MNNNNNNNNNNNM.M
MMM..ZZZZZZZZZZZZZZ$I.NNNNNNNNNNNNNNNN.NNNNNNNNNNNNNNNM.8NNNNNNNNNNNNNNNNNNNNM.M
MMO.ZZZZZZZZZZZZZZZZ.MNNNNNNNNNNNNNNN.DNNNNNNNNNNNNNNN.=NNNNNNNNNNNNNNNNNNNNNM M
MM.ZZZZZZZZZZZZZZZZ.NNNNNNNNNNNNNNNN.~NNNNNNNNNNNNNNN~.NNNNNNNNNNNNNNNNNNNNNNM.M
M.$$$$Z$ZZZZZZZZZ$.,NNNNNNNNNNNNNNN= NNNNNNNNNNNNNNN8.NNNNNNNNNNNNNNNNNNNNNNNM M
   .. Z$ZZZZZZZZZ......,NNNNNNNNNN$......NNNNNNNNNNM......NNNNNNNNNNNNNNNNNNNM M
MMMMM ZZZZZZZZZZZZZZZ$..NNNNNNNNNNNNNNN: +NNNNNNNNNNNNNN8.:MNNNNNNNNNNNNNNNNNM M
MMMM.?ZZZZZZZZZZZ$$=.?   :.MNNNNNNNN8.~. .$.INNNNNNNNN.,   ..:MNNNNNNNNNNNNNNM M
MMMM.$Z$ZZZZZZZZZZZ       ..NNNNNNNN  . .   .MNNNNNNN.        ?NNNNNNNNNNNNNNM M
MMM . .Z$ZZZZZZ$Z7.        .NNNNNNM.         MNNNNNN.         ?NNNNNNNNNNNNNNM M
MMM . ..ZZZZZZZZ$      .   .M:NNNN.         .N7?NNN:          ?N:MNNNNNNNNNNNM M
MM:.. ..7ZZZZZZZ$             .MNN.         ..  MNN:    .     =. =NNNNNNNNNNNM M
MM... ..$ZZZZZZZ$             7NNN.   . .     ..NNN:            .NNNNNNNNNNNNM M
M8.::~ZZZZZZZZZZ$           ..MNNN.           .NNNN:            ONNNNNNNNNNNNM M
M.$ZZZZZZZZZZZZZ$ . .     . .NNNNN.   . .     .NNNN:            NNNNNNNNNNNNNM M
M.ZZZZZZZZZZZZZZ$ . .       .NNNNN.         ..NNNNN:          .NNNNNNNNNNNNNNM M

                 ____ _       _           _                 _                   
               / ____| |     | |         | |               | |                  
              | |  __| | ___ | |__   __ _| |      ___  __ _| | _____            
              | | |_ | |/ _ \| '_ \ / _\`| |     / _ \/ _\`| |/ / __|           
              | |__| | | (_) | |_) | (_| | |____|  __/ (_| |   <\__ \           
               \_____|_|\___/|_.__/ \__,_|______|\___|\__,_|_|\_\___/           


Welcome to GlobaLeaks
Please handle with extreme care.Actually, you should not even be running this thing. WTF are you doing?
Starting GlobaLeaks
2013-03-19 22:43:43+0100 [-] Log opened.
2013-03-19 22:43:43+0100 [-] twistd 12.3.0 (/usr/bin/python 2.7.3) starting up.
2013-03-19 22:43:43+0100 [-] reactor class: twisted.internet.epollreactor.EPollReactor.
2013-03-19 22:43:43+0100 [-] Node already configured
2013-03-19 22:43:43+0100 [-] Running start.
2013-03-19 22:43:43+0100 [-] Application starting on 8082
2013-03-19 22:43:43+0100 [-] Starting factory <cyclone.web.Application instance at 0x26c4440>
2013-03-19 22:43:43+0100 [-] GLBackend is now running
2013-03-19 22:43:43+0100 [-] Visit http://127.0.0.1:8082 to interact with me
2013-03-19 22:43:43+0100 [-] Visit http://localhost:8082 to interact with me
```