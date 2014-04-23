In order to upgrade GlobaLeaks the following commands should (in general) work:

    apt-get update && apt-get install globaleaks

When an upgrade of the pip python dependency is needed, globaleaks will tell you to execute the following command:

    rm -rf /tmp/pip-build-root/
    pip install -r /usr/share/globaleaks/glbackend/requirements.txt

Upgrading versions before 2.60 will need the following commads to be executed:    

    gpg --refresh-keys --keyserver pgp.mit.edu
    gpg --export --armor 24045008 | apt-key add -
    apt-get update && apt-get install globaleaks
    rm -rf /tmp/pip-build-root/
    pip install -r /usr/share/globaleaks/glbackend/requirements.txt
    /etc/init.d/globaleaks restart

To safely backup a GlobaLeaks installation, being able to restore it after upgrade if something went wrong,  before upgrading type the following commands:

    tar zcvf /tmp/globaleaks-data-backup-pre-upgrade.tar.gz /var/globaleaks/ /etc/default/globaleaks
    tar zcvf /tmp/globaleaks-package-backup-pre-upgrade.tar.gz /var/cache/apt/archives/globaleaks*   
