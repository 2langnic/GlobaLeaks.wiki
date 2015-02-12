# GlobaLeaks
GlobaLeaks is a project aimed at creating a secure and anonymous Whistleblowing platform.

You can read our [Guidelines for Whistleblowing Initiatives](https://docs.google.com/document/d/1Y5h_lSZq-MsefH1LkEjHN5uOfEccyyI4oJgd7tm2Iho/pub) for GlobaLeaks adopters as a non technical user to plan and organize your whistleblowing initiative.

Here the you can access the [Changelog](https://raw.githubusercontent.com/globaleaks/GlobaLeaks/master/CHANGELOG) detailing Feature improvements and bugfixes.

We want to help organization willing to setup a Whistleblowing Initiative for good purposes, we do recommend to follow our [GlobaLeaks Fast Track Program](https://docs.google.com/document/d/1uUQXCpM-9Oc0o5ICD8jAEhSABa2tnx0XQNnmoU0E5mM/pub) to follow a workflow of work together to get your GlobaLeaks quickly up & running.

GlobaLeaks is an Open Source software released under Free [Affero GPL License](https://github.com/globaleaks/GlobaLeaks/blob/master/LICENSE).

GlobaLeaks makes use of a plethora of selected Open Source Software. For the list of software used in GlobaLeaks refer to [[Open Source Software]].

If you need help write send your inquiry to the GlobaLeaks Mailing List [globaleaks-talk@lists.globaleaks.org](http://lists.globaleaks.org/listinfo/globaleaks-talk), chat on irc.oftc.net #globaleaks or [Contact Us Directly](http://logioshermes.org/home/about-mission/) if you want to talk privately.

For Bitcoin donation send you BTC to 1D1pTHEjRiGg1UEZxZRj46yMjapxhc6PZp .

# GlobaLeaks Documentation
The following sections represent GlobaLeaks documentation:

* [Glossary](https://docs.google.com/a/evilaliv3.org/document/d/1niYFyEar1FUmStC03OidYAIfVJf18ErUFwSWCmWBhcA/pub) section describes GlobaLeaks jargon
* [Architecture](https://docs.google.com/a/evilaliv3.org/document/d/1SMSiAry7x5XY9nY8GAejJD75NWg7bp7M1PwXSiwy62U/pub) section defines GlobaLeaks security architecture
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
 * [[Integration Guide]] on how to integrate GlobaLeaks within third party websites

## Software Security
Listed in the following are the documents relevant to the GlobaLeaks security and anonymity protection:

* [Threat Model](https://docs.google.com/document/d/1niYFyEar1FUmStC03OidYAIfVJf18ErUFwSWCmWBhcA/pub) of GlobaLeaks with overall security consideration
* [Application Security Design and Details](https://docs.google.com/document/d/1SMSiAry7x5XY9nY8GAejJD75NWg7bp7M1PwXSiwy62U/pub) of GlobaLeaks
* [Operating System Security](https://github.com/globaleaks/GlobaLeaks/wiki/Operating-system-security) features that are applied by GlobaLeaks
* [Encryption](https://github.com/globaleaks/GlobaLeaks/wiki/Encryption) features to protect data in GlobaLeaks
* [Penetration Tests](https://github.com/globaleaks/GlobaLeaks/wiki/Penetration-Tests) and Security Audits that has been done on GlobaLeaks
* [Security Awareness](https://github.com/globaleaks/GlobaLeaks/wiki/Security-Awareness) and privacy warning on the user interface

## Software Development

The first thing to look at, in order to understand the jargon used across the
project, is the [Glossary](https://github.com/globaleaks/GlobaLeaks/wiki/Glossary).
To get a deeper understanding of GlobaLeaks' architecture you should read the
[Architecture Document](https://github.com/globaleaks/GlobaLeaks/wiki/Architecture).
For a general understanding of the project at large, you can read the [GlobaLeaks Project Plan](https://docs.google.com/document/d/1vJDGwebP8GOavZ6EniAnKeAwBBc6lHkMJ-ux1AHxCc8/pub)

To setup the build environment you need follow the [Setting Up GlobaLeaks Software Development](https://github.com/globaleaks/GlobaLeaks/wiki/Setting-up-development-environment)

### Software Translation

GlobaLeaks software is currently translated in [more than 20 languages](https://www.transifex.com/projects/p/globaleaks/).

The work on translation is performed in collaboration with the [Localization Lab](http://www.localizationlab.org) and with help of the [Transifex](https://www.transifex.com/projects/p/globaleaks/) volunteers community.

To read more on how translation is performed and you you could help on this side visit the [Localization Lab guidelines](http://www.localizationlab.org/translator-getting-started-guide).

### Unit-Testing
GlobaLeaks codebase is keept continously under Unit Testing thanks to the [Travis CI](https://travis-ci.org/), [Coveralls](https://coveralls.io/) and [Landscape](https://landscape.io) cloud services.

| Branch | Build Status | Code Coverage | Code Quality
| ------------- |:-------------:|:-------------:|:-------------:|
| [master](https://github.com/globaleaks/GlobaLeaks/tree/master) | [![Build Status](https://travis-ci.org/globaleaks/GlobaLeaks.png?branch=master)](http://travis-ci.org/globaleaks/GlobaLeaks) | [![Coverage Status](https://coveralls.io/repos/globaleaks/GlobaLeaks/badge.png?branch=master)](https://coveralls.io/r/globaleaks/GLBackend?branch=master) | [![Code Health](https://landscape.io/github/globaleaks/GlobaLeaks/master/landscape.svg)](https://landscape.io/github/globaleaks/GlobaLeaks/master)
| [devel](https://github.com/globaleaks/GlobaLeaks/tree/devel) | [![Build Status](https://travis-ci.org/globaleaks/GlobaLeaks.png?branch=devel)](http://travis-ci.org/globaleaks/GlobaLeaks) | [![Coverage Status](https://coveralls.io/repos/globaleaks/GlobaLeaks/badge.png?branch=devel)](https://coveralls.io/r/globaleaks/GLBackend?branch=devel) | [![Code Health](https://landscape.io/github/globaleaks/GlobaLeaks/devel/landscape.svg)](https://landscape.io/github/globaleaks/GlobaLeaks/devel)

### Release Procedure 
 * [[Release Procedure]] on how to prepare and release a GlobaLeaks version.

### Release Archive
GlobaLeaks releases are currently archived on our official deb repository: [deb.globaleaks.org](https://deb.globaleaks.org/)

## Infrastructure

In GlobaLeaks we make use of a set of Cloud Services and of an own Linux Server to manage various stuff related to the project.

This section describe our own infrastructure. Please note that we do not accept leaks or submission and this infrastructure is only used for the project development.

 * [[Cloud Services]] that keep running GlobaLeaks stuff
 * [[Dedicated Servers]] that keep running GlobaLeaks stuff

## Grant Reporting

### Radio Free Asia Freedom 2 Connect Grant

At the [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Radio-Free-Asia-Freedom-2-Connect-Grant-Reporting) are collected the monthly reports of the state of advancement during the period financed by the Freedom 2 Connect Grant (June 2012 to April 2013)

### Open Tech Fund Grant

At the [following page](https://github.com/globaleaks/GlobaLeaks/wiki/OTF-Reporting) are collected the monthly reports of the state of advancement during the period financed by the OTF Grant (July 2014 to January 2016; actually ongoing)