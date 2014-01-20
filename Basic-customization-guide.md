The Basic Customization Guide enables you to customize all the most important features of the application like for example:
* texts of the interface;
* the look and feel (CSS, Fonts, Logos, Background);
All this settings are available through the admin panel offered by the application and so represent the safe way to customize the application.

This is the safe and suggested guide to customize GlobaLeaks.

## Node Info Customization

On page [http://[...]/#/admin/content](http://[...]/#/admin/content), on tab "Main Configuration" it's possible to customize the following options:

* Initiative logo
* Node name
* Node Subtitle
* Node Description
* Node Footer
* Node Presentation
* Tor Hidden Service
* Tor2web Public Site

## Look and Feel Customization

On page [http://[...]/#/admin/content](http://[...]/#/admin/content), on tab "Theme Customization" it's possible to customize the look and feel by uploading a custom CSS.

The file uploaded permits to override all the default Globaleaks's CSS directives.

On the same page it's possible to upload a custom file "Load Custom File", in order to load custom  files  (e.g., a custom favicon.ico, a robots.txt or a background.png).

Uploaded files will be accessible in the /static path (e.g., static/file.ext).

### Background Customization Example
This CSS example shows how to customize the Background of the application.
Upload a background image through the "Load Custom File button"; let's suppose 'background.png'.

Let's create a file styles.css as follow:

    body
    {
       background-image:url('/static/background.jpg');
       background-color: #EBEBEB;
       background-repeat: repeat;
       background-position: top center;
       background-attachment: fixed;
    }   

## Translations Customization

On age [http://[...]/#/admin/content](http://[...]/#/admin/content), on tab "Translation Customization" it's possible to enable current translation languages and eventually load custom translations.

GlobaLeaks is currently translated in a lot of languages thanks to the [Transifex community Effort](https://www.transifex.com/projects/p/globaleaks/).

Translations are added to the Globaleaks package upon a new language reach more than 50% of translated sentences; if your language is missing the best you can do is to [help translating](https://www.transifex.com/projects/p/globaleaks/) it!

## Notification Templates Customization

On page [http://[...]/#/admin/content](http://[...]/#/admin/content), on tabs "Plaintext Notification Templates" and "Encrypted Notification Templates" its possible to configure mail templates for plaintext and encrypted notification respectively.

For example, by defining a notification email with:

    "Hello %ReceiverName%, you got a new Tip for you in %ContextName%"

the receiver would get an email with %ReceiverName% substituted with its configured name, and %ContextName% with the name of the appropriate context.

The keyword can be freely used inside of the template and also multiple times. 

The notification event are three (New Tip, new Comment, or new File uploaded), and each different  event has available some different keywords as exposed in the following:

### Shared keyword available to all events

  * %EventTime%
  * %NodeName%
  * %HiddenService%
  * %PublicSite%
  * %ReceiverName%
  * %ReceiverUsername%
  * %ContextName%
  * %TipFields%

### new Tip event

  * %TipTorURL%
  * %TipT2WURL%

### new Comment event

  * %CommentSource%: shall be "Whistleblower" or "Receiver"

### new File event 

  * %FileName%
  * %FileType%: from the content type
  * %FileSize%: expressed in byte