GlobaLeaks has received an architectural audit during the very early stage of the development of GlobaLeaks 2 conducted by [iSecPartners](https://isecpartners.com/). 
The audit has been done in Q1 2013 and was sponsored by the [Open Technology Fund (RFA)](https://www.opentechfund.org/). 

The Penetration Test focused on two main pillars:
* Review of the Technical Architecture
* Review of Threat Model
* Review of Application Security Design and Details

Those Security Audit yielded to a strong improvement of the following specification documents:
* [Threat Model](https://docs.google.com/document/d/1niYFyEar1FUmStC03OidYAIfVJf18ErUFwSWCmWBhcA/pub)
* [Application Security Design and Details](https://docs.google.com/document/d/1SMSiAry7x5XY9nY8GAejJD75NWg7bp7M1PwXSiwy62U/pub) 

Those two documents represent the foundation of the GlobaLeaks Security Architecture.

The audit report is not publicly available due to non disclosure agreement constraint by iSecPartners.
To overcome this issue, the GlobaLeaks Team is available for a private review of the report over video conference.

### Open Issue

We still have one open issue from the penetration test that will need some new feature (Email Digest) to be implemented in order to fix it properly:
* [Prevent timing correlation attack on notification, by adding a random delay](https://github.com/globaleaks/GlobaLeaks/issues/264)

The GlobaLeaks team would like to thank iSecPartners for the audit and Open Technology Fund for sponsoring this audit.