In order to upgrade GlobaLeaks the following commands should (in general) work:

    apt-get update && apt-get install globaleaks

Upgrading versions before 2.60.42 will need the following commads to be executed:
(replace $DISTRO_VERSION with one between precise, trusty, wheezy or jessie depending on your ubuntu/debian version)

    echo "deb http://deb.globaleaks.org $DISTRO_VERSION/" > /etc/apt/sources.list
    apt-get update && apt-get install globaleaks

To safely backup a GlobaLeaks installation, being able to restore it after upgrade if something went wrong, before upgrading type the following commands:

    tar zcvfp /tmp/globaleaks-data-backup-pre-upgrade.tar.gz /var/globaleaks/ /etc/default/globaleaks
    tar zcvfp /tmp/globaleaks-package-backup-pre-upgrade.tar.gz /var/cache/apt/archives/globaleaks*   
