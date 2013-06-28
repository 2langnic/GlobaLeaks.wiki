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