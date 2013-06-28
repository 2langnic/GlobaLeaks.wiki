This guide let you customize the GlobaLeaks user interface by changing:
* Text of the interface
* Look and Feel (CSS)

This procedure is not immediate like modifying a single .html file because "GlobaLeaks Client" is a javascript application Optimized for use over Tor Hidden Service, trough a "build process" 

The customization works in two step procedure

1) Customize the GLClient

2) Build your local GLClient

# Customize GLClient

Although not strictly necessary, it is highly recommended for customizing GLClient a development environment for both GLBackend and GLClient. By doing so you will be able to preview in real time your template (without having to build it) on your local system.

To do so read these two links: [Setting up GLBackend development environment](https://github.com/globaleaks/GLBackend/wiki/Setting-up-development-environment) and [Setting up GLClient development environment](https://github.com/globaleaks/GLClient/wiki/Setting-up-development-environment).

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

### Change references to customized pages

Once you have edited these pages you will need to edit the references to such pages. The pages you will have to edit are:

#### app/templates/$MY_TEMPLATE_NAME

```
<div class="span6 submissionDetails" ng-include="'templates/$MY_TEMPLATE_NAME/views/submission/form.html'"></div>
```

#### app/scripts/app.js

In here you will have to change all the references to `templates/default/views/*` to point to `templates/$MY_TEMPLATE_NAME/views/*`.

For example:

```
when('/status/:tip_id', {
    templateUrl: 'templates/default/views/status.html',
    controller: 'StatusCtrl',
 }).
```

Becomes:
```
when('/status/:tip_id', {
    templateUrl: 'templates/$MY_TEMPLATE_NAME/views/status.html',
    controller: 'StatusCtrl',
 }).
```

# Build GLClient

## Automatically

This is the recommended method for customizing your installation of GLCLient. You should run all the following commands on the machine where globaleaks is installed.

First clone the GlobaLeaks repository:

```
git clone https://github.com/globaleaks/GlobaLeaks.git GlobaLeaks
cd GlobaLeaks
```

Then copy your templates directory over to the globaleaks server and put it in a directory (let's say for this example `~/my_custom_template`).

To then update the version of GLClient currently running with the custom one you shall do:

```
./scripts/build-custom-glclient.sh -b ~/my_custom_template/
```

To restore to the factory settings default GLClient installation do

```
./scripts/build-custom-glclient.sh -r
```

## Manually

You will need to have [setup the GLClient development environment](https://github.com/globaleaks/GLClient/wiki/Setting-up-development-environment).

To build a new version of GLClient you will simply need to run from the root of the GLClient repository the following command:

```
grunt build
```

This will place inside of the `build/` directory three files `build/index.html`, `build/scripts.js` and `build/styles.css`. The `build/images` directory does not need to be updated, unless you have added some extra images.

## Update the installed GLClient version

The above files will need to be copied to where GLClient has been installed on your node. This is by default `/usr/share/globaleaks/glclient/`.

When you update to a new version of globaleaks you may have to rebuild GLClient and recopy the built files to the above mentioned path.

# Customize Notification

The notification mail can be customized using the Admin web interface. In exampling, defining a notification email with:

    "Hello %ReceiverName%, you got a new Tip for you in %ContextName%"

The receiver would get an email with %ReceiverName% substituted with its configured name, and %ContextName% with the name of the appropriate context.

The keyword can be freely used inside of the template, multiple times. 

The notification event are three (New Tip, new Comment, or new file uploaded), and different event has available different keywords.

### Shared keyword available to all events

  * %NodeName%
  * %HiddenService%
  * %PublicSite%
  * %ReceiverName%
  * %ReceiverUsername%
  * %ContextName%
  * %EventTime%

### new Tip event

  * %TipTorURL%
  * %TipT2WURL%

### new Comment event

  * %CommentSource%: shall be "Whistleblower" or "Receiver"

### new File event 

  * %FileName%
  * %FileType&: from the content type
  * %FileSize%: expressed in byte