# Release procedure

This is the procedure to release a GlobaLeaks software version.

Reference Ticket: https://github.com/globaleaks/GlobaLeaks/issues/95

## Security considerations
Opsec is important. Consider it when doing a GlobaLeaks release.

## Step by Step GLClient/GLBackend Release Tagging

### STEP 0 - Update Translation

You must first update the translation strings from transifex and commit them by running the following commands over the GLClient source code directory:

     cd GLClient
     grunt updateTranslations
     git commit -a
     git push

### STEP 1 - Tag and Sign the Release

You must first create new tags in the GlobaLeaks tree. Every time either one of these is updated a new incremental tag version must be created. In this example we will use "0.1".

##### STEP 1.1 - Update the client

First edit in GLClient version described in package.json and in bower.json changing the release version:

    cd client
    emacs package.json

    {
      ...
      "version": "0.1",
      ...
    }


    emacs bower.json

    {
      ...
      "version": "0.1",
      ...
    }

Than you have to commit, tag and rebuild it.

##### STEP 1.2 - Update GLBackend

On your local computer you will need to sign the tag of GLBackend too and commit it.

First edit in GLBackend the version described in [globaleaks/__init__.py](https://github.com/globaleaks/GLBackend/blob/master/globaleaks/__init__.py) changing the release tag version:

```bash
    cd backend
    emacs globaleaks/__init__.py
```
    __version__ = '0.1'

### STEP 1.3 - Update debian/changelog

Then you will need to update also debian's [[Changelog]] file:
```bash 
 $ dch -i 
```


### STEP 1.4 - Add a git tag

To complete you may **commit and tag GlobaLeaks** with:

    git commit -a -m "commit before new tag message"
    git push origin
    git tag -s v0.1 -m 'globaleaks version 0.1' $signing_user
    git push origin --tags

## Step by Step GlobaLeaks Release Packaging

### REQUIREMENTS - Setup Release Packaging Environment

On the remote pc you need to:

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

### STEP 1 - Build GlobaLeaks

GlobaLeaks can be built just like any other debian package. Refer to Debian's [New Maintainer Guide](https://www.debian.org/doc/manuals/maint-guide/) for any trouble. 

```bash
sudo mk-build-deps -i  # to install build dependencies
debuild  -us -uc   # to build the debian package (without signature)
```

### STEP 2 - Generate a GlobaLeaks image

This step assumes you have packer installed and available on your `$PATH`. 
```bash
$ cd appliance/platform-version/
$ /path/to/packer build -var deb=/path/to/globaleaks_*.deb template.json
```

### GlobaLeaks Release Announcment Procedure
* Prepare email message for announcement
* Send an email to mailing lists
* Send a Tweet (and retweet trough other social accounts)
* Send an irc message to relevant chat/channels and social networks groups