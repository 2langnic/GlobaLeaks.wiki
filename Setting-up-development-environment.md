This guide refers to Ubuntu 12.04 (Precise).

This guide will help you to set up the environment for developing GLBackend and GLClient. 

In this guide (evolving during the development) you will find updated information to get engaged in the development of GLBackend and GLClient.

### Requirements
We assume that
* A little practice with Linux;
* [Python](http://python.org/download/) version 2.7 already available on your system;
* Build-essential and python-dev packages are installed on the system;
* [Python Virtualenv](http://pypi.python.org/pypi/virtualenv) up and configured;
* GLBackend and GLClient are installed in a directory: e.g. /data/globaleaks.
* [Grunt](http://gruntjs.com/) as a Javascript Dependency Manager for GLClient
* [NodeJS](http://nodejs.org/) for Javascript Build


### Fetch GLClient and GLBackend software

In this example we use /data/globaleaks as container directory of the projects, but every directory in your system would fit well:

    sudo apt-get install git
    sudo mkdir -p /data/globaleaks
    sudo chmod 777 /data/globaleaks
    cd /data/globaleaks
    git clone https://github.com/globaleaks/GLBackend.git
    git clone https://github.com/globaleaks/GLClient.git

### Setup GLClient Javascript dependencies

This procedure apply only to Ubuntu 12.04

    sudo apt-get install python-software-properties
    sudo add-apt-repository ppa:chris-lea/node.js
    sudo apt-get update
    sudo apt-get install git nodejs

NOTE: Preliminar dependencies may differ from distributions, a reference guide to install nodeJS [can be found here](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager#ubuntu)

### Setup GLClient Javascript dependencies
    
    cd /data/globaleaks/GLClient
    sudo npm install -g grunt-cli bower
    bower update -f

### Setup GLBackend Python Virtual Environment

**virtualenv** is the way to develop python application.
This permit to install python package not in the system environment, but in a specific project dir. Using virtualenv is helpful to avoid eventually conflicts with other package versions and requirements.

Set up a virtualenv called _glenv_ and install GLBackend's dependencies with the following commands:

    cd /data/globaleaks/
    sudo apt-get install python-dev build-essential python-virtualenv python-pip libssl-dev
    virtualenv -p python2.7 glenv
    source glenv/bin/activate
    pip install -r GLBackend/requirements.txt
    export PYTHONPATH=`pwd`

### Starting GlobaLeaks on Development Environment

Usually the init script provided by the [GlobaLeaks package](https://github.com/globaleaks/GlobaLeaks) works in system path like /var/globaleaks to store instance files, and /usr/share/globaleaks to store static file like the javascript+html client served by the GLBackend service.

In this environment, you can't rely on these path, therefore you need to specify that the path are changed. This can be done with the options "-z" (development mode) that look for the GLClient in the path ../GLClient relative the GLBackend root directory, then:

    cd /data/globaleaks/
    source glenv/bin/activate
    cd /data/globaleaks/GLBackend
    bin/globaleaks -z -d -n

If you want to run globaleaks over the server ethernet IP address, useful if you are running it into a VM and would like to access it, you need to add the "-a" and "-i" options as follow (assuming the IP of the VM running globaleaks is 172.16.225.238):

    bin/globaleaks -z -d -n -i 172.16.225.238 -a 172.16.225.238

This cause the creation of the directory /data/globaleaks/GLBackend/workingdir that contain all the data of your testing globaleaks instance (static file served, database files, logs and uploaded files)

**Other useful options**

  * -l DEBUG: enable verbose debug logging
  * -t: enable twisted logging
  * -n: do not run in background, ^C kill the process
  * -d: disable Tor usage for send notification.

When is stated, you will see the URL exposed by the service:

    2013-04-30 15:50:44+0200 Visit http://127.0.0.1:8082 to interact with me
    2013-04-30 15:50:44+0200 Visit http://localhost:8082 to interact with me

Read well the available options with

    bin/globaleaks -h 

and eventually modify the settings.py file, to hack on static variable.

    vim globaleaks/settings.py 

### GLBackend Unit testing 
Globaleaks, following twisted's unit-testing workflow, uses [trial](http://twistedmatrix.com/documents/current/core/howto/trial.html), which should be already present on your environment after installing twisted.

Check that everything is ok running the unit tests:

    cd /data/globaleaks/
    source glenv/bin/activate
    cd /data/globaleaks/GLBackend
    trial globaleaks

In case of error, please consider solving it and then reporting to https://github.com/globaleaks/globaleaks /issues

### Code
Congratulations! You are now ready to contribute to the Globaleaks project.

You now may continue to [[Code Structure]] to get a basic idea of how the code is organized and why. If you've some issue, please check the [Troubleshooting Guide](https://github.com/globaleaks/GlobaLeaks/wiki/Troubleshooting-guide)