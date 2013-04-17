The following guide let you configure a GlobaLeaks node by following the procedure and instruction reported below.

At the end of the procedure you will have a working globaleaks installation, capable of receiving submission anonymous that get dispatched to configured receivers.

This version of GlobaLeaks (0.2) is currently released as **alpha quality** software, therefore your feedback and suggestion is extremely important.

### STEP 1 - Access Authentication interface

You should access to the authentication interface to be able to login.

From this interface both admin and receivers users can authenticate with username and password.

You can reach the authentication interface with your browser in two way:
* From the same computer your installed globaleaks:
```
  Example: http://127.0.0.1:8082/#/login
```
* From your Tor Hidden Service hostname with [Tor Browser Bundle](https://www.torproject.org/projects/torbrowser.html.en): 
```
  Example: http://2rwejhgkn3c2z56g.onion/#/login
```

*Note: The interface loading may take a while, due to the High Latency of [Tor Hidden Service](https://www.torproject.org/docs/tor-hidden-service.html.en).*

### STEP 2 - Login as admin
You should login to the admin interface of your GlobaLeaks node. 

Login with the following default credentials:
* Username: **admin**
* Password: **globaleaks**

### STEP 3 - Change your admin password

**Click on Admin Password** . As a first step you should change the default globaleaks password.

Change your password by filling:
* Old Password: **globaleaks**
* New Password: **YourOwnChoosenPassword**

### STEP 4 - Configure GlobaLeaks Basic Data
**Click on Content Settings** . Now you should configure your basic branding information about your node.

Fill the following data:
* **Logo**: You should upload your logo in 140x140 pixel, png format 
  * Select File
  * Click Upload
* **Name**: The name of your Node initiative (will appear in the main page)
* **Description**: The description of your node (will appear in the main page) 
* **Email**: The email of the node maintainer (Currently not used by the software)
* **Tor Hidden Service**: Your Tor Hidden Service hostname (Used in notification email)
* **Tor2web Public Site**: Your Tor2web Public Site (Used in notification email)

### STEP 5 - Configure Email Notification
**Click on Notification Settings** . Now you should configure the email account and related server configuration parameters, that will be used by GlobaLeaks to send out notifications related to Submission to the Receivers.

We suggest you to setup a dedicated email account to send out notifications of GlobaLeaks.

Fill the following data:
* **Username**: The email account your are going to use as a username to authenticated to send email
* **Password**: Password of the email account
* **SMTP Server**: The SMTP server you use to send email with this account
* **SMTP Port**: The port used to send email out (It maybe 465 or 587 depending on server settings)
* **Transport Security**: The Security of SMTP (SMTP/TLS is at tcp port 587, but SMTP/SSL is at 465)

### STEP 6 - Create new Receivers
**Click on Receiver**. Now you should add the Receivers, that are the people handling the Submission from Whistleblowers.

Add the first receiver by filling the following data then click **Add** .
* **Name**: The email account your are going to use as a username to authenticated to send email
* **Email**: Password of the email account
* **Password**: The password that the receiver will use

Now you should add some other detail for the receiver and then click **Save**
* **Picture**: Upload the picture of the receiver (this will be shown on Whistleblower submission interface)
* **Description**: A brief description of the Receiver

### STEP 7 - Create new Context & Submission fields
**Click on Context** . 
Now you are going to create the:
* **Context**: Represent the different topic for which your GlobaLeaks node accept Submissions
* **Submission fields**: Represent the web form inquiry and data you are asking to the Whistleblower


### STEP X - Tweak Advanced Settings
You may need to adjust some advanced settings depending on your needs.

Those you may be most interested in are:
* **Maximum File Size**: The maximum size of the files that can be uploaded (default 30Mb)
* **Data Retention Policy**: After how many days the submissions will get cleaned up and automatically deleted
-deleted (default 15 days)
* **Error Reporting**: Where to send software exception if the software hit an unexpected bug (default info@globaleaks.org)

Read [[Advanced Configuration]] to know how to change that settings.

### STEP X - Customize your node
Now that your GlobaLeaks node is installed and configured, you may need to further customize it.

Please follow the [[Customization Guide]] to adjust the text, css and overall look and feel.

================================================================================================
BELOW OLD PROCEDURE
## Quick configuration GlobaLeaks

### Create your first context

### Create your first receiver

### Configure email

### Test submission

## Node Administration via Web interface
```
http://127.0.0.1:8082/login
```

Defaults credentials to log in are:

**login**: admin
**password**: globaleaks

Once logged in will be presented with the following screen:
![Logged in screenshot XXX move to github or https hosted site](http://www.delirandom.net/__files/globaleaks/once-logon.png)

The menu on the left represents the administrative subsections.

### Content Settings

This is the main GlobaLeaks configuration, the information that is put in this
interface will impact directly the presentation of the pages (title,
description, subtitle, logo).

Note: we are very open to expanding this interface with your need. So don't
hesitate to ask for some extra customization :).

### Receiver Configuration

Here a receiver can be registered, deleted, configured. The essential elements in
this alpha release are:

  * name: will be shown publicly by the node
  * username: a working email address that can be used by the receiver to
    receive notification. This will also be used by the receiver as a username
    for logging in.

  * password: choosen by the admin and communicated to the receiver. The
    receiver will then be able to change their password by logging in.

  * profile picture: (optional) the profile picture for the receiver. This is
    currently only configurable by the node administrator.

### Contexts Configuration

The contexts are central to the GlobaLeaks submission mechanism. A *Context*
identifies the topic of the whistleblowers submission. Examples of a context
could be "Corruption in GreyHawk" or "Whistleblowers of Public Company
Water&Gas".

A Context is composed by:

  * a name: this is used to identify and recognize the context in question.
    Note: there can't be two contexts with the same name

  * a description: this describes under which circumstances the whistleblower
    should select this context, what documents are to be expected from a
    submission to such context. The goal of the description is to avoid
    overloading receivers of such context with information that is not related
    to the context in question.
    You should do your best to describe what you expect to obtain in clear
    words. This is very important as it helps reduce the workload placed on
    receivers.

  * submission fields: is the form to be presented to the whistleblower and
    that they are reuqired to complete in order to complete a submission.
    These fields help the receiver get answers to common questions they wish to
    obtain from whistleblowers. It also assists the whistleblower in
    understanding if the context they have selected is indeed the right one for
    their submission.

### Mail Configuration

A mail server is required to allow your node to send emails to receivers.
Receivers will get a notification every time a new submission is created on the
node.

To configure an email system, the admin has to fill in:

  * SMTP server address (It need to supports SMTP/TLS connection), and an SMTP server port.
  * a username/password pair that will work with the above SMTP server.

Optionally the admin may modify the Notification Template. Such template includes variables.
Here is an example template:

    Hi, in %NodeName%, in %ContextName%

    You (%ReceiverName%) had received in %EventTime%, a Tip!
    1) %TipTorURL%
    2) %TipT2WURL%

    Best Regards,
    Your GlobaLeaks node.

This template will produce an email like the following:

![Notification Received XXX move to https hosted site or gh](http://www.delirandom.net/__files/globaleaks/NotificationReceived.png)

### Advanced Configuration

This allows the admin to:

  * **Change the node password**.
  * Declare the hidden service name and public name (if supported) of the
    node. These value are used in Notification template, for create the direct
    link for the tip.

### Users Overview

This section shows the database informations concerning the users, maybe used to
verify that all of your users are using the node, or detect anomalies.

### Tips Overview

This section shows the activity of the submission. Their status, context, amount
of comments and files. This helps the node admin understand which kind of
activity is happening on the node.

### Command Line Options

A full list and description of GlobaLeaks command line options can be found at: [[Comman-Line-Options]]