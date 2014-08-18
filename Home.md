# GlobaLeaks
GlobaLeaks is a project aimed at creating a secure and anonymous Whistleblowing platform.

You can read our [Guidelines for Whistleblowing Initiatives](https://docs.google.com/document/d/1Y5h_lSZq-MsefH1LkEjHN5uOfEccyyI4oJgd7tm2Iho/pub) for GlobaLeaks adopters as a non technical user to plan and organize your whistleblowing initiative.

It's possible to read about the functional and technical [[Architecture]] of GlobaLeaks.

Here the you can access the [[Changelog]] detailing Feature improvements and bugfixes.

We want to help organization willing to setup a Whistleblowing Initiative for good purposes, we do recommend to follow our [GlobaLeaks Fast Track Program](https://docs.google.com/document/d/1uUQXCpM-9Oc0o5ICD8jAEhSABa2tnx0XQNnmoU0E5mM/pub) to follow a workflow of work together to get your GlobaLeaks quickly up & running.

GlobaLeaks is an Open Source software released under Free [Affero GPL License](https://github.com/globaleaks/GlobaLeaks/blob/master/LICENSE).

GlobaLeaks makes use of a plethora of selected Open Source Software. For the list of software used in GlobaLeaks refer to [[Open Source Software]].

If you need help write send your inquiry to the GlobaLeaks Mailing List [globaleaks-talk@lists.globaleaks.org](http://lists.globaleaks.org/listinfo/globaleaks-talk), chat on irc.oftc.net #globaleaks or [Contact Us Directly](http://logioshermes.org/home/about-mission/) if you want to talk privately.

For Bitcoin donation send you BTC to 1D1pTHEjRiGg1UEZxZRj46yMjapxhc6PZp .

# GlobaLeaks Documentation
The following sections represent GlobaLeaks documentation:

* [Glossary](https://docs.google.com/a/evilaliv3.org/document/d/1niYFyEar1FUmStC03OidYAIfVJf18ErUFwSWCmWBhcA/pub) section describes GlobaLeaks jargon
* [Architecture](https://docs.google.com/a/evilaliv3.org/document/d/1SMSiAry7x5XY9nY8GAejJD75NWg7bp7M1PwXSiwy62U/pub) section defines GlobaLeaks security architecture
* [API](http://docs.globaleaks.apiary.io/) section defines the API shared between GLBackend and GLClient
* [Setup Guide](https://github.com/globaleaks/GlobaLeaks/wiki#setup_guide) section provides setup guidelines
* [Software Security](https://github.com/globaleaks/GlobaLeaks/wiki#software-security) section provides description of Globaleaks security features
* [Software Development](https://github.com/globaleaks/GlobaLeaks/wiki#software-development) section documents Globaleaks Software development
* [Infrastructure](https://github.com/globaleaks/GlobaLeaks/wiki#infrastructure) section describes our own development architecture

## Setup Guide
The following documents are the technical and operational corpus for setting up a GlobaLeaks based Whistleblowing Site by someone with basic Linux knowledge:
 * [[Technical Requirements]] to setup GlobaLeaks
 * [[Installation Guide]] on how securely setup GlobaLeaks
 * [[Configuration Guide]] on how to configure GlobaLeaks
 * [[Customization Guide]] on how to customize GlobaLeaks's interfaces to adjust for your whistleblowing site
 * [[Troubleshooting Guide]] on how to debug GlobaLeaks if something doesn't work
 * [[Advanced Configuration]] on how to tweak deeply how GlobaLeaks works (settings.py, commandline, init script)
 * [[Upgrade Guide]] on how to properly upgrade a GlobaLeaks system

## Software Security
Listed in the following are the documents relevant to the GlobaLeaks security and anonymity protection:

* [Threat Model](https://docs.google.com/document/d/1niYFyEar1FUmStC03OidYAIfVJf18ErUFwSWCmWBhcA/pub) of GlobaLeaks with overall security consideration
* [Application Security Design and Details](https://docs.google.com/document/d/1SMSiAry7x5XY9nY8GAejJD75NWg7bp7M1PwXSiwy62U/pub) of GlobaLeaks
* [Operating System Security](https://github.com/globaleaks/GlobaLeaks/wiki/Operating-system-security) features that are applied by GlobaLeaks
* [Encryption](https://github.com/globaleaks/GlobaLeaks/wiki/Encryption) features to protect data in GlobaLeaks
* [Penetration Tests](https://github.com/globaleaks/GlobaLeaks/wiki/Penetration-Tests) and Security Audits that has been done on GlobaLeaks
* [Security Awareness](https://github.com/globaleaks/GlobaLeaks/wiki/Security-Awareness) and privacy warning on the user interface

## Software Development
GlobaLeaks development is split into two repositories: [GLBackend](https://github.com/globaleaks/GLBackend.git) and [GLClient](https://github.com/globaleaks/GLClient.git).

The first thing to look at, in order to understand the jargon used across the
project, is the [Glossary](https://github.com/globaleaks/GlobaLeaks/wiki/Glossary).
To get a deeper understanding of GlobaLeaks' architecture you should read the
[Architecture Document](https://github.com/globaleaks/GlobaLeaks/wiki/Architecture).
For a general understanding of the project at large, you can read the [GlobaLeaks Project Plan](https://docs.google.com/document/d/1vJDGwebP8GOavZ6EniAnKeAwBBc6lHkMJ-ux1AHxCc8/pub)

To setup the build environment you need follow the [Setting Up GlobaLeaks Software Development](https://github.com/globaleaks/GlobaLeaks/wiki/Setting-up-development-environment)

You can subscribe to the following mailing lists to stay in touch:
 * [GlobaLeaks Development](http://lists.globaleaks.org/info/dev) for development
 * [GlobaLeaks Commits](http://lists.globaleaks.org/listinfo/globaleaks-commits) to receive notification of all code commits across all repositories

### GLBackend
 * [GLBackend documentation wiki](https://github.com/globaleaks/GLBackend/wiki)
   * [Setting up a development environment](https://github.com/globaleaks/GLBackend/wiki/Setting-up-development-environment)
   * [Code structure](https://github.com/globaleaks/GLBackend/wiki/Code-structure)
   * [Code styling guidelines](https://github.com/globaleaks/GLBackend/wiki/Code-styling-guidelines)

### GLClient
 * [GLClient documentation wiki](https://github.com/globaleaks/GLClient/wiki)
   * [Setting up a development environment](https://github.com/globaleaks/GLClient/wiki/Setting-up-development-environment)
   * [Code structure](https://github.com/globaleaks/GLClient/wiki/Code-structure)
   * [Code styling guidelines](https://github.com/globaleaks/GLClient/wiki/Code-styling-guidelines)

### Unit-Testing
GlobaLeaks codebase is keept continously under Unit Testing thanks to the [Travis CI](https://travis-ci.org/) and [Coveralls](https://coveralls.io/) cloud services.

| Repository | Master Branch | Devel Branch
| ------------- |:-------------:|:-------------:|
| [GLBackend](https://github.com/globaleaks/GLBackend) | [![Build Status](https://travis-ci.org/globaleaks/GLBackend.png?branch=master)](http://travis-ci.org/globaleaks/GLBackend) [![Coverage Status](https://coveralls.io/repos/globaleaks/GLBackend/badge.png?branch=master)](https://coveralls.io/r/globaleaks/GLBackend?branch=master) | [![Build Status](https://travis-ci.org/globaleaks/GLBackend.png?branch=devel)](http://travis-ci.org/globaleaks/GLBackend) [![Coverage Status](https://coveralls.io/repos/globaleaks/GLBackend/badge.png?branch=devel)](https://coveralls.io/r/globaleaks/GLBackend?branch=devel) |
| [GLClient](https://github.com/globaleaks/GLClient) | [![Build Status](https://travis-ci.org/globaleaks/GLClient.png?branch=master)](http://travis-ci.org/globaleaks/GLClient) [![Coverage Status](https://coveralls.io/repos/globaleaks/GLClient/badge.png?branch=master)](https://coveralls.io/r/globaleaks/GLClient?branch=master) | [![Build Status](https://travis-ci.org/globaleaks/GLClient.png?branch=devel)](http://travis-ci.org/globaleaks/GLClient) [![Coverage Status](https://coveralls.io/repos/globaleaks/GLClient/badge.png?branch=devel)](https://coveralls.io/r/globaleaks/GLClient?branch=devel)|

### Release Procedure 
 * [[Release Procedure]] on how to prepare and release a GlobaLeaks version.

## Infrastructure

In GlobaLeaks we make use of a set of Cloud Services and of an own Linux Server to manage various stuff related to the project.

This section describe our own infrastructure. Please note that we do not accept leaks or submission and this infrastructure is only used for the project development.

 * [[Cloud Services]] that keep running GlobaLeaks stuff
 * [[Dedicated Servers]] that keep running GlobaLeaks stuff