In order to upgrade GlobaLeaks the following commands should (in general) work:

    apt-get update && apt-get install globaleaks

Upgrading versions before 2.60 will need the following commads to be executed:    

    gpg --refresh-keys --keyserver pgp.mit.edu
    gpg --export --armor 24045008 | apt-key add -
    apt-get update && apt-get install globaleaks
    rm -rf /tmp/pip-build-root/
    pip install -r /usr/share/globaleaks/glbackend/requirements.txt
    /etc/init.d/globaleaks restart