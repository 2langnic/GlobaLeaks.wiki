## Lavabit

url: http://lavabit.com/

protocols supported: web gui (Squirrel mail), IMAP, SMTP, POP3

### Tests

   * account creation (over Tor): yes (18/11/2012)

   * receives email: yes (18/11/2012)

   * sending of email via web GUI (over Tor): yes (18/11/2012)
  
   * sending of email via SMTPS (over Tor): **not tested**

   * receive email via IMAP (over Tor): **not tested**

   * receive email via POP (over Tor): **not tested**

### Quotas

   * Incoming Message Limit: 1024 messages/day

   * Outgoing Message Limit: 256 messages/day

### Notes

Message Size Limit: 32 MB 	64 MB
Storage: 	128 MB 	1,024 MB

The bigger storage version is on the account supported by ads.

## Vmail

url: https://www.vmail.me

protocols supported: web GUI (roundcube), IMAP, POP, SMTP

ports: 993 (IMAP) 995 (POP) 465 (SMTP)


### Tests

   * account creation (over Tor): yes (18/11/2012)

   * receives email: server error (18/11/2012)

   * sending of email via web GUI (over Tor): server error (18/11/2012)

   * sending of email via SMTPS (over Tor): **not tested**

   * receive email via IMAP (over Tor): **not tested**

   * receive email via POP (over Tor): **not tested**

### Notes

Protocol	IMAP or POP & SMTP
Server	vmail.me
Authentication method	Normal password
Connection security	SSL/TLS


Unable to test: 
DATABASE ERROR: CONNECTION FAILED!

Unable to connect to the database!
Please contact your server-administrator.


## Email.is

url: http://email.is/

protocols supported: web GUI, IMAP, POP, SMTP


### Tests

   * account creation (over Tor): yes, requires email confirmation (guerrilla email works) (18/11/2012)

   * receives email: no (possible breakage of web GUI) (18/11/2012)

   * sending of email via web GUI (over Tor): yes (18/11/2012)

   * sending of email with attachments from GUI (over Tor): does not work (18/11/2012)

   * sending of email via SMTPS (over Tor): **not tested**

   * receive email via IMAP (over Tor): **not tested**

   * receive email via POP (over Tor): **not tested**


Requires confirmation email, takes guerrilla email as confirmation address.

Inbound email test: ok
Outbound email test: ok
Attachments: does not work from web gui


## privatdemail

url: https://mail.privatdemail.net/cgi-bin/en/newuser.cgi

### Tests

   * account creation (over Tor): **not tested**, requires email confirmation (18/11/2012)

   * receives email: **not tested**

   * sending of email via web GUI (over Tor): **not tested**

   * sending of email with attachments from GUI (over Tor): **not tested**

   * sending of email via SMTPS (over Tor): **not tested**

   * receive email via IMAP (over Tor): **not tested**

   * receive email via POP (over Tor): **not tested**


## Guerrilla Mail

url: https://www.guerrillamail.com
protocols supported: web GUI, HTTP based API

Provides an API for creation of temporary email addresses and checking of email:
https://www.guerrillamail.com/GuerrillaMailAPI.html