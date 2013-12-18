This guide let you customize the GlobaLeaks user interface by changing.
Currently GlobaLeaks offers two customization possibilities:
* Basic Customization Guide (suggested)
* Advanced Customization Guide

# Basic Customization Guide 
The Basic Customization Guide enables you to customize all the most important features of the application like for example:
* texts of the interface;
* the look and feel (CSS, Fonts, Logos, Background);
All this settings are available through the admin panel offered by the application and so represent the safe way to customize the application.

## Advanced Customization Guide
The Advanced Customization Guide enables you to customize every aspect of the GlobaLeaks application features of the application like for example:
* tweaking every settings;
* adding additional text or features by raw edit of the application core.
This procedure is not immediate like modifying a single .html file because "GlobaLeaks Client" is a javascript application Optimized for use over Tor Hidden Service, through a "build process"; So it's suggested to follow this guide only to advanced GlobaLeaks users aware of the possible security risks of the procedure.

The steps needed to accomplish the Advanced Customization Guide are the following:

1) Setup Development Environment from source code (on development server with globaleaks from source code)

2) Customize the GLClient source code (on development server with globaleaks from source code) 

3) Build your local GLClient (on production server with globaleaks from package)

Development environment should be installed on a different serve and it's needed mostly to develop the template because it run GLBackend with GLClient running from sources.
That way you can iteractively modify it and hit Refresh on the browser, without having to go through the GLClient build process.
Then, when you are satisfied with your custom template developed, you can move to your production server and follow the "automatic build procedure" just to build it.

# Customize GLClient

Although not strictly necessary, it is highly recommended for customizing GLClient a development environment for both GLBackend and GLClient. 
By doing so you will be able to preview in real time your template (without having to build it) on your local system. The Sysadmin can provide to the Web Designer access to the template file via FTP/SFTP to facilitate customization workflow.

First you need to [Setup the GlobaLeaks Development Environment](https://github.com/globaleaks/GlobaLeaks/wiki/Setting-up-development-environment) with GlobaLeaks Client running from source code.

Now you will need to create a copy of the default GLClient template. This resides inside of `GLClient/app/templates/default`.

```
cp -R GLClient/app/templates/default GLClient/app/templates/$MY_TEMPLATE_NAME
```

You should then edit `GLClient/app/scripts/themes.js` and put in place of

```
      var selected_theme = 'default';
```

Place

```
      var selected_theme = '$MY_TEMPLATE_NAME';
```

You will then by able to preview your template by running GLBackend with:

```
./bin/globaleaks -z -k9 -d -t -n -l DEBUG
```

And then connecting to `127.0.0.1:8082`.

## Client Styling

All your custom themes should be placed inside of `app/templates/$MY_TEMPLATE_NAME/styles/`. You should create a new .css file there called `app/templates/$MY_TEMPLATE_NAME/styles/$MY_TEMPLATE_NAME.css`.

You should then include this `.css` file in the main GLClient index by editing `app/index.html` and adding the following at the beginning of the file (after all the stylesheet includes).

```
<link rel="stylesheet" href="templates/$MY_TEMPLATE_NAME/styles/app/$MY_TEMPLATE_NAME.css"/>
```

Add as many lines like this as the number of CSS files you have created.

## Client page customization

You are then able to customize the content and structure of certain pages by editing the following files:

#### app/templates/$MY_TEMPLATE_NAME/views/about.html

This will be displayed when visiting `/about`

#### app/templates/$MY_TEMPLATE_NAME/views/home.html

This will be displayed on the submission interface homepage.

#### app/templates/$MY_TEMPLATE_NAME/views/status.html

This will be displayed when a tip is being visualized (`/status/$TIP_ID`)

#### app/templates/$MY_TEMPLATE_NAME/views/submission/form.html

This handles how the submission form fields are visualized.

#### app/templates/$MY_TEMPLATE_NAME/views/submission/main.html

This handles how the submission interface looks like (this page includes the submission form page).

# Build GLClient

## Automatically

This is the recommended method for customizing your installation of GLCLient. You should run all the following commands on the machine where globaleaks is installed.

Copy your templates directory over to the globaleaks server and put it in a directory (let's say for this example `~/my_custom_template`).

To then update the version of GLClient currently running with the custom one you shall do:

```
glclient-build -b ~/my_custom_template/
```

To restore to the factory settings default GLClient installation do

```
glclient-build -r
```

## Manually

You will need to have [setup the GLClient development environment](https://github.com/globaleaks/GLClient/wiki/Setting-up-development-environment).

To build a new version of GLClient you will simply need to run from the root of the GLClient repository the following command:

```
bower update -f
grunt build
```

This will place inside of the `build/` directory three files `build/index.html`, `build/scripts.js` and `build/styles.css`. The `build/images` directory does not need to be updated, unless you have added some extra images.

### Update the installed GLClient version

The above files will need to be copied to where GLClient has been installed on your node. This is by default `/var/globaleaks/custom-glclient/`.

When you update to a new version of globaleaks you may have to rebuild GLClient and recopy the built files to the above mentioned path.

# Customize Notification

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