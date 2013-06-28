## 0.2.0.12 (May 22, 2013)
* added requirements.txt to MANIFEST.in
* addedd versioning in exception mail
* password strength checker: https://github.com/globaleaks/GlobaLeaks/issues/114

***

## 0.2.0.11 (May 21, 2013)
* fixed cleaning when internalfile.file_path equals a corresponding receiverfile.file_path.
* some cleaning in file import, logs and verbosity
* aligned setup.py with requirements.txt (the first now uses the latter)
* notification fixes as per https://github.com/globaleaks/GlobaLeaks/issues/223
* fixed unitTest of hidden service format

* new password asked twice for Admin and Receiver https://github.com/globaleaks/GlobaLeaks/issues/165
* notification fixes in reference to https://github.com/globaleaks/GlobaLeaks/issues/223
* solved a bug that prevented selection of contexts on submission page
* fixed public site regexp: T2W suggested but not enforced

***

## 0.2.0.9 (May 17, 2013)
* receiverfiles are now correctly marked as notified.
* Fixed readme warning
* Configuration check moved to GLB (as per https://github.com/globaleaks/GlobaLeaks/issues/230)
* added tests for storm foreign keys support on delete on cascade. fixed some tests.
* disable WAL that seems to not work over openvz (simfs)

* moved to GLB the configuration check https://github.com/globaleaks/GlobaLeaks/issues/230
* a link to the login page is needed from the homepage
* approached issue https://github.com/globaleaks/GlobaLeaks/issues/209 with ng-cloak
* approached https://github.com/globaleaks/GlobaLeaks/issues/218 https://github.com/globaleaks/GlobaLeaks/issues/215 and cleanings

***

## 0.2.0.7 (May 15, 2013)
add glclient hash

***

## 0.2.0.5 (May 15, 2013)
removed a testing line

***

## 0.2.0.4 (May 15, 2013)
* glbackend version is now written into __init__.py and imported from other python scripts.
* patch to zstorm to enable foreign keys and wal (https://code.launchpad.net/~evilaliv3/storm/storm)
* ESMTP Errors are now logged using log.err()
* minor safety corrections to debian postinst

* Update home.html
* Update privacybox.html
* Delete cookies using $.removeCookie()

***

## 0.2.0.3 (May 10, 2013)
* Fixed reciver-> receiver issue  
* Debug log more readable
* Fixed bug in admin file upload
* Fixed notification.py: public site notification
* Fixed unhandled exception ( https://github.com/globaleaks/GlobaLeaks/issues/212)
* Fixed versions in setup.py, changelog and init

***

## 0.2.0 (May 9, 2013) 

First release of GlobaLeaks 0.2 Alpha.

- **Whistleblowing**
    - Secure submission of files and form fields
    - Whistleblower can log-in with Submission's Receipt at a later stage to add new material
    - Receivers get notification of new tip available and access them securely
    - Multiple Context support to collect Tips on different topic
    - Multiple and Selectable Receivers to let Whistleblower choose to who submit to
- **Security and Anonymity**
    - Secure Linux Installation
    - Anonymous publishing communications over Tor Hidden Service with no ability to know Whistleblower's IP
    - Outbound communications anonymized trough Tor
    - Prevent leaks with strict network sandboxing
    - Strict data-retention policy with self-cleaning of submission data at expiry
    - Privacy enforced logging (no ip address or sensitive data)
- **Management** 
    - Web Administration interface over Tor Hidden Service
     - Add/Modify/Remove/Assign Multiple Context
     - Add/Modify/Remove Multiple Receiver
     - Configure Tor Hidden Service
     - User, System, Tip Overview to check operation status
     - Configure email account to be used for notification
     - Customize email notification templates
- **Misc**
  - Distributed as a Debian package (Easier installation / maintenance)
  - Advanced configurations on settings file
  - Notification of receiver of new tip/comment via email
  - Whistleblower and Receivers can see all receiver's activity (access/download of tip)
  - Whistleblower can send submission to a specific receiver
  - Unhanded Stack exception are sent via email to Node Admin (as an automatic error reporting system)

- **Limitations**
   - User interface need graphical improvements and usability review
   - User interface customization need to be improved to support "upgrade" without manual procedures
   - Interface is english language only (internationalization is upcoming in beta)
   - The maximum file size that can be uploaded is limited by the server RAM size (need optimization)
   - Not all the "Security Features" (described in Threat model) are still implemented (expected for Beta)
   - Email notifications and files are not PGP encrypted
   - Source code audit still not done (upcoming for beta)
   - Some settings have still to be tweaked modifying python file (settings.py) and not trough UI