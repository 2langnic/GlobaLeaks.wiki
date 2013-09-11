Below are the technical requirements to be satisfied by a GlobaLeaks installation.

You should carefully satisfy each of them, as described in following sections

## Operating System
While GlobaLeaks is designed to run over multiple operating systems, we officially support now a specific version of Linux:
* [Ubuntu 12.04 LTS](http://releases.ubuntu.com/precise/)
In the near future, we hope to be able to support other linux flavours.

You are advised to use one of these Linux distributions in order to achive better compatibility and reliability purposes.

If for whatever reason you would like to experiment GlobaLeaks on another Linux distribution, be advised that you need at least Python 2.7 and AppArmor support, so you may encounter packaging-related issue.

## Physical management

GlobaLeaks server, to guarantee its security properties, has to run in a physical server instead a virtual server. Security properties are not feature perceived by the system users, therefore if your goal is provide a demo or a test service, a virtual environment its enough. When the system goes in production, you have to move in a physical server (you can always migrate your GlobaLeaks installation)

## OpenVZ Special Requirements (NAT)
GlobaLeaks uses iptables to enforce [network sandboxing](https://github.com/globaleaks/GlobaLeaks/wiki/Operating-system-security#network-firewall) and so require to have full iptables support, with NAT.

Otherwise globaleaks will not install, failing to startup enabling network firewall.

Ask your Virtual Server provider to enable iptables/NAT support or if you manage the OpenVZ host [do it yourself](http://thelinuxnoob.com/linux/enable-nat-module-for-vps-can%E2%80%99t-initialize-iptables-table-nat%E2%80%99-table-does-not-exist/)

If you need to install it anyway and you know what you are doing:
* before installing: set TRAVIS variable as "export TRAVIS=true"
* after installing: edit /etc/default/globaleaks and set NETWORK_SANDBOXING=0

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
GlobaLeaks make use of email to handle Tip notification. To this aim you need an email account to be used to send Tip related notifications to the Receivers.
This email account needs to be available and the respective SMTP server must support SMTPS or SMTP/TLS in order to securely manage sending capabilities.

## Logo Image
You should have someone capable with design and communication to design a logo for your node.
The log should 140x140 pixel in PNG format.

## Linux Skills
To setup and maintain GlobaLeaks you should have some basic Linux skills with practice in installing packages, upgrading it, running web servers, basic debugging and email log analysis.

Now you can proceed with the installation by following the [[Installation-Guide]]