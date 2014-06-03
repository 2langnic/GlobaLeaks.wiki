GlobaLeaks has received a first source code audit conducted by [LeastAuthority](https://leastauthority.com/). The audit has been done in Q1 2014 and was sponsored by the [Open Technology Fund (RFA)](https://www.opentechfund.org/). 
The penetration test yielded an overall of 11 issues along with several additional design and implementation suggestions.

The complete report is available at: [LeastAuthority-GlobaLeaks-Pentest-Report.pdf](https://drive.google.com/file/d/0B6tQ4kKC2rLzWU93ck5WTUFDSmc/edit?usp=sharing)

A Blog Post about it is available on [Least Authority Website](https://leastauthority.com/blog/least_authority_performs_security_audit_for_globaleaks.html) .

All of the security issues identified has been properly fixed, discussing with LeastAuthority the approach being used to solve the problems.

In the following we list all issues with their status and reference to GitHub commits if available.

### Fixed issues

* [Issue A. Plaintext is Written to Disk Before Encryption](https://github.com/globaleaks/GlobaLeaks/issues/821)
* [Issue B. SHA256 of Plaintext File is Saved when Encryption is Enabled](https://github.com/globaleaks/GlobaLeaks/issues/822)
* [Issue C. Receipts are Too Short](https://github.com/globaleaks/GlobaLeaks/issues/823)
* [Issue D. A Receiver Can Suppress File Encryption With No Warning to Others](https://github.com/globaleaks/GlobaLeaks/issues/824)
* [Issue F. Tip Files Can Be Downloaded Without Authenticating](https://github.com/globaleaks/GlobaLeaks/issues/826)
* [Issue G. Unescaped Characters Put Into Content-Disposition Header](https://github.com/globaleaks/GlobaLeaks/issues/832)
* [Issue H. Plaintext File Kept on Server when Whistleblower Does Not Finish  Submitting Tip](https://github.com/globaleaks/GlobaLeaks/issues/828)
* [Issue I. User Input Written to Logs ](https://github.com/globaleaks/GlobaLeaks/issues/829)
* [Issue J: Attacker May Be Able To Extract Secrets Through Side-Channel Attacks](https://github.com/globaleaks/GlobaLeaks/issues/857)
* [Issue K: Secrets Generated with Non-CSPRNG](https://github.com/globaleaks/GlobaLeaks/issues/831)

### Open issues

* [Issue E. Parallel Requests Bypass Exponentially Increasing Login Delay](https://github.com/globaleaks/GlobaLeaks/issues/825)


The GlobaLeaks team would like to thank LeastAuthority for the audit and Open Technology Fund for sponsoring this event.