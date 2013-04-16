# Release procedure

This is the procedure to release a software version

Reference Ticket: https://github.com/globaleaks/GlobaLeaks/issues/95

## Security consideration
TODO: write here security consideration about release process

## Step by Step Release
TODO: write here the steps to be done for the release of a new updated version

### STEP 1 - Tag Github release
TODO: Describe how to tag GLC and GLB release

### STEP 2 - Setup Development Environment
Install GlobaLeaks Client development environment following the procedure at [Setting up development environment](https://github.com/globaleaks/GLClient/wiki/Setting-up-development-environment) .

Install GlobaLeaks Backend development environment following the procedure at [Setting up development environment](https://github.com/globaleaks/GLBackend/wiki/Setting-up-development-environment)

### STEP 3 - Install GLBackend Build Environment
git clone https://github.com/globaleaks/GlobaLeaks.git

TODO: Next Step

### STEP X - Build GlobaLeaks Package

TODO: How to build the package

### STEP X - Create debian package
cmdline

### STEP X - Digitally sign with PGP the package
cmdline

### STEP X - Publish the file to deb.globaleaks.org
cmdline

### STEP X - Update Changelog
You should update the [[Changelog]] file with a description of all the changes of the software

### STEP X - Communicate new release
* Prepare email message for announcement
* Send an email to mailing lists
* Send a Tweet (and retweet trough other social accounts)
* Send an irc message to relevant chat/channels and social networks groups