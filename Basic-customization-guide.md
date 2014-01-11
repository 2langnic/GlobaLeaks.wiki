The Basic Customization Guide enables you to customize all the most important features of the application like for example:
* texts of the interface;
* the look and feel (CSS, Fonts, Logos, Background);
All this settings are available through the admin panel offered by the application and so represent the safe way to customize the application.

This is the safe and suggested guide to customize GlobaLeaks.

## Node Title Customization

## Node Description Customization

## CSS Customization

## Translations Customization

## Notification Templates Customization

The notification mail can be customized using the Admin web interface. In exampling, defining a notification email with:

    "Hello %ReceiverName%, you got a new Tip for you in %ContextName%"

The receiver would get an email with %ReceiverName% substituted with its configured name, and %ContextName% with the name of the appropriate context.

The keyword can be freely used inside of the template, multiple times. 

The notification event are three (New Tip, new Comment, or new file uploaded), and different event has available different keywords.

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