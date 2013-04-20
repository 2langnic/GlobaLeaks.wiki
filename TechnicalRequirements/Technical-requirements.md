Below are the technical requirements to be satisfied for a GlobaLeaks installation.

You should carefully satisfy each of them as described in following sections

## Operating System
While GlobaLeaks is designed to run over multiple operating systems, we officially support two specific version of Linux:
* [Ubuntu 12.04 LTS](http://releases.ubuntu.com/precise/)
* [Debian Wheezy](http://www.debian.org/releases/wheezy/)

You are advised to use one of these two Linux distributions in order to achive better compatibility and reliability purposes.

If for whatever reason you would like to experiment GlobaLeaks on another Linux distribution, be advised that you need at least Python 2.7 and AppArmor support, so you may encounter packaging-related issue.

## Server Sizing
GlobaLeaks does need to have a dedicated server to properly and securely run with enough resources.
Depending on the [[Architecture]] you may need one or two server to be allocated to GlobaLeaks.
The two server architecture require that you use different datacenters for the two hosting.

As minimum confiration requirements we suggest:
- CPU: Dual core 2.0ghz 
- RAM: 4GB
- HD : 40GB
- 10Mbit/s (shared)

The following characteristics must be considered also:
- Hard Disk size depending on your data retention policy and expected traffic
- RAM size also impact the maximum file size that a node can handle in upload

## Email Account
GlobaLeaks make use of email to andle Tip notificatio. To this aim you need an email account to be used to send Tip related notifications to the Receivers.
This email account needs to be available and the respective SMTP server must support SMTPS or SMTP/TLS in order to securely manage sending capabilities.

## Logo Image
You should have someone capable with design and communication to design a logo for your node.
The log should 140x140 pixel in PNG format.

## Linux Skills
To setup and maintain GlobaLeaks you should have some basic Linux skills with practice in installing packages, upgrading it, running web servers, basic debugging and email log analysis.

Now you can proceed with the installation by following the [[Installation-Guide]]