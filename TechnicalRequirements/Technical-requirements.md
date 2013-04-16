Below there are the technical requirements to be satisfied for a GlobaLeaks installation.

You should carefully satisfy each of them as described below

## Operating System
While globaleaks is designed to run over multiple operating system, we officially support two specific version of Linux:
* [Ubuntu 12.04 LTS](http://releases.ubuntu.com/precise/)
* [Debian Wheezy](http://www.debian.org/releases/testing/)

You should install globaleaks only on one of those two Linux distribution, for compatibility and reliability purposes.

## Server Sizing
GlobaLeaks does need to have a dedicated server to properly and securely run with enough resources.
Depending on the [[Architecture]] you may need one or two server to be allocated to GlobaLeaks.
The two server architecture require that you use different datacenters for the two hosting.

As a minimum requirement configuration we suggest:
- CPU: Dual core 2.0ghz 
- RAM: 4GB
- HD : 40GB
- 10Mbit/s (shared)

You should consider:
- Hard Disk size depending on your data retention policy and expected traffic
- RAM size also impact the maximum file size that a node can handle in upload

## Email Account
You will need an email account to be used to send Tip related notifications to the Receivers.
This email account need to have available and SMTP server that support SMTPS or SMTP/TLS secure email sending capabilities.

## Linux Skills
You should have some basic Linux skills to setup and maintain globaleaks, with practice in installing packages, upgrading it, running web servers, basic debugging and email log analysis.

Now that you can proceed with the installation by following the [[Installation-Guide]]