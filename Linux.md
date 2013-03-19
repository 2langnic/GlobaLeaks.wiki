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

<code>cd GlobaLeaks/GLBackend</code>