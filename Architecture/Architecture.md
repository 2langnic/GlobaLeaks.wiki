Last update: 02/May/013

### Glossary

The following text makes use of `Globaleaks Glossary <https://github.com/globaleaks/GlobaLeaks/wiki/Glossary>`_.

# High level overview

## GlobaLeaks Node

This is the machine that is running GLBackend software. Such machine will be exposed to the internet as a Tor Hidden Service and all outgoing connections will be proxyed over Tor. This means that this server will have location anonymity.

It will be the responsibility of such machine to process the incoming submissions from whistleblowers and notify the receivers of said submissions.

The submitted data will be stored on this node for a configurable amount of time.

## Tor2web Node

A user of GlobaLeaks interested in being anonymous will access it through its Tor Hidden Service address. The person running a GlobaLeaks node can optionally setup their own Tor2web instance or use the publicly available tor2web nodes.

If you decide to run your own instance you will need to acquire an SSL certificate.

The user of GlobaLeaks that accesses it through a tor2web node will not be anonymous, unless they are protecting themselves through other means. This means that the Tor2web node knows the IP address of the client.

## Public Website

This is the public website of the initiative. It will be through such website that the Whistleblower will discover of the initiative, get directions on how to stay safe and get delivered a copy of GLClient software.

# GlobaLeaks Components

### GlobaLeaks

Globaleaks (GL) is a project aimed at creating a technology that
enables anyone, even not technically skilled, to setup a
whistleblowing platform. Concepts at the basis of GL are flexibility, security and privacy.

GL should be flexible enough to fit most use cases and must be able to be extended and upgraded by means of pluggable additions called Plugins.

GlobaLeaks is made up of two main software components: GLBackend and GLClient. Such components are respectively the server side aspect and the client interface to the backend.

### GLBackend

This component exposes an HTTP API interface that enables communication between Wistleblowers and Receivers.

Here is where we have the logic for handling new submissions from Whistleblowers, the notification of such submission to the Receivers and the interaction between Receivers and Whistleblowers.

The Node Administrator is also able to configure their GlobaLeaks node via such HTTP API.

GLBackend will expose such server as a Tor Hidden Service and will communicate only through Tor, guaranteeing such service location anonymity.

GLBackend is the server side software of GL. It exposes a REST interface that allows any
application to interact with it.
The functionality of Submission, Tip page, Administrative services, overview services, Notification settings.
GLBackend should be flexible enough to properly run also if some components are removed (e.g., if a Notification or Delivery component is disabled).

### GLClient

This is the client interface to GlobaLeaks. It is a client side web application that talks to GLBackend by means of HTTP requests. This is the default user interface for Whistleblowers, Receivers and Node Administrators to interact with GlobaLeaks.

# GlobaLeaks Composing elements

### Node

An instance of the GLBackend is called Node.  
In a Node, three different user roles exist and three Users type exist: the WhistleBlowers, Receivers and NodeAdmin.

Node code flow

Node aims are the following: it exposes a RESTfull interface, it waits for Submissions of some material by some user and it further notifies the submission to configured recipients.
Users who submit materials are called Whistleblowers while recipients are called Receivers.
A submission is composed by Fields and Folders.
When a submission is received, multiple Tips are instantiated, one for each Receiver. The GLBackend does also generate an additional private Tip for the Whitleblower.
Tips have a limited living time, and during that time, the submitted Files are stored by the Node.

### Contexts

A Node can be configured with one or more Context. Every Context has different internal configurations, associated statistics, and a list of receivers. A Context represents the logical description of the topic managed by the Receiver corpus. Usually the NodeAdmin chooses a Context (e.g., "corruption in New York city" or "enviromental pollution in Shanghai city"), provides a description that identifies the initiative, configures the expected data format (a combo like: "headline-description-location-date", defines if a submissions requires a file attachment, and configures the Receiver list. The NodeAdmin also sets some properties for the Context, like the Notification method available to Receivers, the expiration time for the Tip, and the kind of data/files expected.

# User Roles and Types

### Whistleblower

Also know as **source**, is a person running a GLClient and having some data to submit in an appropriate Context. A Whistleblower
performs a Submission by compiling a Form including all the required data and eventually
attaching some evidence files. Once the Submission is completed, the Whistleblower receives a
Receipt that he could use to access the Submission to further modify and update it. The
interface provided by the GLBackend to the Whistleblower to update and modify the submission
is called Tip, and it enables the Whistleblower to interact (anonymously) with its Receivers
by permitting communication by means of Submission\'s Comments.

### NodeAdmin

The NodeAdmin is responsible for the maintainence and control of the Node.

It manage the service in the Linux system where it run, and manage the application using the Node Administrative interface.

### Receiver

Receiver is the final recipient of the submission process. He would be either someone competent and skilled about whistleblowing or just an interested person in the context; it depends on the respective initiative working model.

A Receiver receives a communication about the presence of a new Tip available on the Node and ready to be consulted. This communication is called Notification, and if the Tip is locally delivered, the Receiver using GLClient can read the Tip.
Through his personal Tip, a Receiver is enabled to comment submitted material. The Comments are available in the Tip, for the whistleblower and for the Receivers related to the tip, this action may helps collaborative review and feedback exchange about the submitted infos. 

A Receiver uses GLClient to access the Node and their Preferences page. 

We believe it's important to choose Receiver recognized for their knowledge in the Context.


# Working Flow

**short description**:

A WhistleBlower select a Context, start a Submission. Fill the Fields and upload Files. If
complete the Submission, has a Receipt back.

A completed Submission is transformed in a Tip. All the Receiver assigned to the Context 
receive a Notificaton about the new Tip, and accessing to the Tip permit to download the
Files. Receivers can write comments in the Tip, visibile to all the elements accessing 
to the same Tip.

The Receipt works like a password, permitting to the Whistleblower to access to the Tip, an
upload new Files, writing and reading Comments.


### Submission

This interface enables a client to load a submission onto the
GL node. Through this component the client application learns
what fields are supported by a Node and its properties.

The submission system has anti-spam features allowing to configure a CAPTCHA protection
that is activated once a certain submission/time threshold is reached.

Every context has defined some input fields (like a WEB FORM input), are the fields expected to be filled in the submission procedure, and those fields aim to extract at best the whistleblower's information.

### Receipt

Is a secret possessed by the Whistleblower that enables him to access the Tip. It is needed 
whenever the Whistleblower wants to modify or update the submission material or anonymously interact with Receivers. Receipt is automatically generated by the Node upon Submission and rendered to the Wistleblower.

A Receipt is generated with safe random source and the format is specify by a *reverse
regular expression*.

### Fields

This is the contextual data associated with a submission.
Fields are provided through an API that enables GLClients to render them with a name and a description. Clients can optionally provide an additional Field with a submission identifier client-side generated during the Folder upload phase.

### Tip

This is the page that keeps track of a Whistelblower's submission. It enables
both Receivers and Whistleblowers to access a submission that is present in
a Node. This interface will return the list of Fields with their values.

This interface allows the Receiver to comment the submission fields and to download the uploaded files by the Whistleblower. Every Receiver has one personal Tip, expressed by a "GlobaLeaks unique string" (GUS), a random token generated by the Node and possessed by the Receiver. The GUS enables its possessor to access and identify himself to the Node. Tips expire after a certain defined time; this time is configurable in the Context.

### Comments

Each Tip also has a comment board that allows secure communication between Receivers and the Whistleblowers. Receivers can use this to get extra information on the submission and ask the Whistelblower to upload new material.

Comments contain the name of the Author (Receiver name, or the more generic "Whistleblower")

# Node Setting

An Administrator configure using the web interface, Node texts, capabilities, contexts, receivers and Notification settings.

### Notification

Notification is the procedure of notifying a Receiver that a new Tip is available.
The update of the Tip status may also be notified (new comment, new folder, tip soon to expire,
etc).
Notification by default is an email sent by GLBackend, so to support this, the node
administrator need to configure a SMTP server with a username and password in the notification module.
Every notification module may support different communication systems.

# GLClient

The UI should be a separated component that is able to hook up the GLBackend.
The main UI will be developed in JavaScript and it will allow for Whistleblowing to securely submit data. 

The client automatically handles mandatory Fields checking and submission, acting as interface between the User and the Node.

Localized texts are provided by the Node and the language is then selected in the client side.
