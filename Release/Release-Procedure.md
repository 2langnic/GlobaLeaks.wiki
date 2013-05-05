# Release procedure

This is the procedure to release a software version

Reference Ticket: https://github.com/globaleaks/GlobaLeaks/issues/95

## Pre-requisites

You should have setup a build machine with the following installed pre-requisites:

### STEP 1 - Setup GLClient/GLBackend Release Tagging Environment
On the local pc you need to:

    mkdir -p /data/globaleaks
    cd /data/globaleaks

Install GlobaLeaks Client development environment following the procedure at [Setting up development environment](https://github.com/globaleaks/GLClient/wiki/Setting-up-development-environment) .

Install GlobaLeaks Backend development environment following the procedure at [Setting up development environment](https://github.com/globaleaks/GLBackend/wiki/Setting-up-development-environment)

### STEP 2 - Setup GLobaLeaks Release Packaging Environment
On the remote pc you need to:

    mkdir -p /data/globaleaks
    cd /data/globaleaks

    git clone https://github.com/globaleaks/GlobaLeaks.git

    apt-get install mini-dinstall dput

Configure dput

    cat ~/.dput.cf

    [local]
    method = local
    incoming = /data/deb/mini-dinstall/incoming

Configure mini-dinstall

    cat ~/.mini-dinstall.conf

    [DEFAULT]
    architectures = all, i386
    archivedir = /data/deb/
    archive_style = flat
    poll_time = 10
    extra_keyrings = .gnupg/pubring.gpg
    verify_sigs = 0
    mail_to = info@globaleaks.org
    generate_release = 1
    release_origin = Hermes
    release_codename = unstable
    release_label = GlobaLeaks Debian Repository

    [unstable]
    release_suite = main

## Security consideration
Opsec is important. Consider it when doing a globaleaks release.

## Step by Step Release
TODO: write here the steps to be done for the release of a new updated version

### STEP 1 - Tag Github release

You must first create new tags for GLBackend and GLClient. Every time either one of these is updated a new release version must be created.

First edit in GLBackend the **version described in setup.py**. This version string will be the new release tag name. You should edit the value of the `version` keyword argument to `setup()`. In this example we will use "0.2".

##### STEP 1.1 - Update GLClient

If you have updated GLClient, you will need to first need to tag it and rebuild it.

You may **tag and sign GLClient** with:

    cd /data/globaleaks/GLClient
    git tag -s v0.2 -m 'globaleaks version 0.2'
    git push origin --tags

And on the build machine rebuild it with:

    cd /data/globaleaks
    ./GlobaLeaks/scripts/build-glclient.sh $NEW_GLCLIENT_TAG

The hash of the new GLClient build will be shown in the output of the command as well as the new .zip filename.

You will then take the above hash and place it inside of the `setup.py` of GLBackend, in the lines:
```
glclient_path = 'glclient-$NEW_GLCLIENT_TAG'

def verify_glclient():
     print "[+] Checking GLClient hash..."
     glclient_hash = "$GLCLIENT_HASH"
```
##### STEP 1.2 - Update GLBackend

If you have updated GLBackend, you will need to first need to tag it and rebuild it also.

You may **tag and sign GLBackend** with:

    cd /data/globaleaks/GLBackend
    git tag -s v0.2 -m 'globaleaks version 0.2'
    git push origin --tags

### STEP 2 - Update Changelog
You should update the [[Changelog]] file with a description of all the changes of the software. The changelog should be structured as following:

```
globaleaks ($VERSION_NUMBER) unstable; urgency=low

  * First alpha release of globaleaks

 -- GlobaLeaks software signing key <info@globaleaks.org>  Tue, 16 Apr 2013 12:06:08 +0000
```

It is important that the $VERSION_NUMBER is always different and that the  "GlobaLeaks software signing key <info@globaleaks.org>" is used in the bottom line.

If this is not done, then debian will get angry. Be sure to update both the [[Changelog]] file and the changelog file located in `GLBackend/debian/changelog`.

### STEP 3 - Build GlobaLeaks Package

Now login to your shiny build machine and run the script inside of the GlobaLeaks repository.

Now run the build script:

    cd /data/globaleaks/
    ./GLobaLeaks/build-glbackend.sh v0.2

This will create the build for the tag v0.2.

### STEP 4 - Communicate new release
* Prepare email message for announcement
* Send an email to mailing lists
* Send a Tweet (and retweet trough other social accounts)
* Send an irc message to relevant chat/channels and social networks groups