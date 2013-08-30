# Release procedure

This is the procedure to release a GlobaLeaks software version.

Reference Ticket: https://github.com/globaleaks/GlobaLeaks/issues/95

## Security considerations
Opsec is important. Consider it when doing a GlobaLeaks release.

## Package Testing
Before releasing an official package is suggested to test the package using the [Packaging and Testing Guide](https://github.com/globaleaks/GLBackend/wiki/Packaging-and-testing-guide)

## Step by Step GLClient/GLBackend Release Tagging

### REQUIREMENTS - Setup Release Tagging Environment

On the local pc you need to:

    mkdir -p /data/globaleaks
    cd /data/globaleaks

Install GlobaLeaks Client development environment following the procedure at [Setting up development environment](https://github.com/globaleaks/GLClient/wiki/Setting-up-development-environment) .

Install GlobaLeaks Backend development environment following the procedure at [Setting up development environment](https://github.com/globaleaks/GLBackend/wiki/Setting-up-development-environment)

### STEP 0 - Update Translation

You must first update the translation strings from transifex and commit them by running the following commands over the GLClient source code directory:

     cd GLClient
     grunt updateTranslations
     git commit -a
     git push

### STEP 1 - Tag and Sign a GLClient/GLBackend Github release

You must first create new tags for GLClient and GLBackend. Every time either one of these is updated a new incremental tag version must be created. In this example we will use "0.1".

##### STEP 1.1 - Update GLClient

First edit in GLClient version described in package.json and in bower.json changing the release version:

    cd /data/globaleaks/GLClient
    vi package.json

    {
      ...
      "version": "0.1",
      ...
    }


    vi bower.json

    {
      ...
      "version": "0.1",
      ...
    }

Than you have to commit, tag and rebuild it.

You may **commit and tag GLClient** with:
    
    git commit -a -m "commit before new tag message"
    git push origin
    git tag -s v0.1 -m 'globaleaks version 0.1'
    git push origin --tags

And on the build machine rebuild it with:

    cd /data/globaleaks
    ./GlobaLeaks/scripts/build-glclient.sh -v "v0.1"

The hash of the new GLClient build will be shown in the output of the command as well as the new .zip filename as follow:

```
GLClient build is now present in /home/buildbot/GLClient_tmp/glclient_build
GLClient hash:
3e76cb71247fe3b26fb19f9201e0dc2b0f700c30430bfa7cd84cc815  /home/buildbot/GLClient_tmp/glclient_build/glclient-v2.23.1.zip
```

##### STEP 1.2 - Update GLBackend

On your local computer you will need to sign the tag of GLBackend too and commit it.

This must be done also if only GLClient client hash is changed.

First edit in GLBackend the version described in [globaleaks/__init__.py](https://github.com/globaleaks/GLBackend/blob/master/globaleaks/__init__.py) changing the release tag version:

    cd /data/globaleaks/GLBackend
    vi globaleaks/__init__.py

    __version__ = '0.1'

Then you will need to set the GLClient hash in [setup.py](https://github.com/globaleaks/GLBackend/blob/master/setup.py) in the lines:

    def verify_glclient():
        print "[+] Checking GLClient hash..."
        glclient_hash = "$GLCLIENT_HASH"

Then you will need to update the [[Changelog]] file and the GLBackend version [GLBackend/debian/changelog](https://github.com/globaleaks/GLBackend/blob/master/debian/changelog) with a description of all the changes of the software. Be sure to keep both files aligned. The changelog should be structured as following:

    globaleaks ($VERSION_NUMBER) unstable; urgency=low

      * First alpha release of globaleaks

     -- GlobaLeaks software signing key <info@globaleaks.org>  Tue, 16 Apr 2013 12:06:08 +0000


It is important that the $VERSION_NUMBER is always different and that the  "GlobaLeaks software signing key <info@globaleaks.org>" is used in the bottom line.

To complete you may **commit and tag GLBackend** with:

    git commit -a -m "commit before new tag message"
    git push origin
    git tag -s v0.1 -m 'globaleaks version 0.1'
    git push origin --tags

## Step by Step GlobaLeaks Release Packaging

### REQUIREMENTS - Setup Release Packaging Environment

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

### STEP 1 - Build GlobaLeaks Package

Now login to your shiny build machine and run the script inside of the GlobaLeaks repository.

Now run the build script:

    cd /data/globaleaks/
    ./GlobaLeaks/scripts/build-glbackend.sh -v "v0.1"

This will create the build for the tag v0.1.

### STEP 2 - Test GlobaLeaks Package

Actually no test has been defined

### STEP 3 - Add GlobaLeaks Package to repository and sign it

    cd /data/globaleaks/
    ./GlobaLeaks/scripts/sign-release.sh



### GlobaLeaks Release Announcment Procedure
* Prepare email message for announcement
* Send an email to mailing lists
* Send a Tweet (and retweet trough other social accounts)
* Send an irc message to relevant chat/channels and social networks groups