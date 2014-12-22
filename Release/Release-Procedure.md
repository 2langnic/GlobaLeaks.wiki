# Release procedure

This is the procedure to release a GlobaLeaks software version.

### REQUIREMENTS - Setup Release Packaging Environment

On the remote pc you need to:
```bash
$ git clone https://github.com/globaleaks/GlobaLeaks.git
$ apt-get install mini-dinstall dput
```
Configure dput

    $ cat ~/.dput.cf

    [globaleaks]
    method = scp
    fqdn = deb.globaleaks.org
    login = your_username
    incoming = /data/deb/mini-dinstall/incoming
    allowed_distributions = (jessie|wheezy|trusty|precise)

Configure mini-dinstall

    $ cat ~/.mini-dinstall.conf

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

## Step by Step Release Tagging

### Update Translation

You must first update the translation strings from transifex and commit them by running the following commands over the client source code directory:

     $ cd client
     $ grunt updateTranslations
     $ git commit -a
     $ git push

### Tag and Sign the Release

You must first create new tags in the GlobaLeaks tree. Every time either one of these is updated a new incremental tag version must be created. In this example we will use "0.1".

##### Update the client

First edit the client version described in package.json and in bower.json changing the release version:

    $ emacs client/package.json

    {
      ...
      "version": "0.1",
      ...
    }


    $ emacs bower.json

    {
      ...
      "version": "0.1",
      ...
    }

Than you have to commit, tag and rebuild it.

##### Update the backend

First edit the version described in [globaleaks/\_\_init\_\_.py](https://github.com/globaleaks/GlobaLeaks/blob/master/backend/globaleaks/__init__.py) changing the release tag version:

```bash
    $ emacs backend/globaleaks/__init__.py
```
    __version__ = '0.1'

##### Update debian/changelog

Then you will need to update also `debian/changelog`:
```bash
$ export DEBFULLNAME="GlobaLeaks software signing key"
$ export DEBEMAIL="info@globaleaks.org"
$ dch-i
```


##### Add a git tag

To complete you must **commit and tag GlobaLeaks** with:

    $ git commit -a -m "commit before new tag message"
    $ git push origin
    $ git tag -s v0.1 -m 'globaleaks version 0.1' $signing_user
    $ git push origin --tags

### Build GlobaLeaks for each supported platform

GlobaLeaks can be built just like any other debian package. Refer to Debian's [New Maintainer Guide](https://www.debian.org/doc/manuals/maint-guide/) for any trouble.

For each packaging development branch (as of now, `debian` for Debian Jessie, and `debian-pip` for Debian 7, Ubuntu 12.04 and Ubuntu 14.04), run
```bash
$ git checkout my_branch
$ git merge master
```
to fetch all new code changes, and in particular the tagged commit containing version changes.
At this point, you are ready to build the package:

```bash
$ sudo mk-build-deps -i  # to install build dependencies
$ debuild  # to build the debian package
```

Note that `dpkg` is supposed to run also the unittests via `python setup.py test`.
At any moment, you can exclude (or include, resp.) this by uncommenting (or commenting) the line
```bash
export PYBUILD_DISABLE=test
```
in your `debian/rules` file.

### Upload to deb.globaleaks.org

Simply as

```bash
$ dput globaleaks ../globaleaks_${version}_all.changes

```


### Generate GlobaLeaks images

After generating a `GlobaLeaks` package, you can build the new images.
Don't forget to test it manually too!

```bash
$ cd appliance/platform-version/
$ /path/to/packer build -var deb=/path/to/globaleaks_*.deb template.json
```

### GlobaLeaks Release Announcment Procedure
* Prepare email message for announcement
* Send an email to mailing lists
* Send a Tweet (and retweet trough other social accounts)
* Send an irc message to relevant chat/channels and social networks groups