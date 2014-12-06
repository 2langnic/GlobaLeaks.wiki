The following guidelines show how to build a GlobaLeaks instance.

Before starting installing be sure to have read and satisfied the [[Technical Requirements]] .

### STEP 1 - Build a GlobaLeaks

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