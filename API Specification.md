*THIS PAGE IS OUTDATED! PLEASE DO NOT EDIT IT AND DO NOT CONSIDER IT AS A REFERENCE!*

# Summary

This is a breif summary of the REST API specification, the intended audice is a web developer
or a web security analyst.

### Requisite readings

[GlobaLeaks Architecture](https://github.com/globaleaks/GlobaLeaks/wiki/Architecture)

# API HTTP Path 

### Public accessible API

  * /node/
  * /contexts/
  * /receivers/

These APIs export public data used by the GLClient to fill the fields with the Node settings.

  * /authentication/

This API permit to authenticate an user (wb, admin or receiver).

  * /submission
  * /submission/<submission_ID>
  * /submission/<submission_ID>/file

These APIs permit to create a new submission, upload files on it.

### Receivers only accessible API

  * /receiver/preferences
  * /receiver/tips

### Tip API

Accessible both to Receiver and Whistleblower

  * /tip/<tip_ID>
  * /tip/<tip_ID>/comments
  * /tip/<tip_ID>/receivers
  * /tip/<tip_ID>/upload
  * /tip/<tip_ID>/download

### Admin API

  * /admin/node
  * /admin/context
  * /admin/context/<context_ID>
  * /admin/receiver
  * /admin/receiver/<receiver_ID>
  * /admin/notification
  * /admin/staticfiles
  * /admin/staticfiles/<filename>
  * /admin/overview/tips
  * /admin/overview/users
  * /admin/overview/files


# API Description

### Formats

  * ID: all the ID (context, submission, receiver), are UUID format, this is the matching
    regexp ([a-f0-9]{8}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{12})

  * Errors: every API may return an HTTP error with an appropriate error code, HTTP error
    code, and message. The message may or may not be shown to the user, because Client can
    handle localization.



### Public accessible API
### Receivers only accessible API
### Tip API
### Admin API

U1 `/node/`

Returns information on the GlobaLeaks node. This includes submission paramters and how information should be presented by the client side application.

U2 `/submission`

This creates an empty submission and returns the Id to be used when referencing it as a whistleblower.
Id is a random 64bit integer (GET)

U3 `/submission/<submission_id>/status`

Returns the currently submitted fields and material filenames and size, this is the only interface giving back the complete submission status (GET, POST)
Awaits for the group matrix selection, awaits for the fields.

U4 `/submission/<submission_id>/finalize`

Completes the submission in progress, **give to the server the receipt secret** and confirm the receipt (or answer with a part of them). settings dependent.  (POST)

U5 `/submission/<submission_id>/files`

upload a file to the selected submission_id (REST depends from JQueryFileUpload integration, probabily GET, POST, DELETE, PUT)

### API shared between WhistleBlowers and Receiver (require auth)

T1 `/tip/<string auth t_id>`

Returns the content of the submission with the specified Id.
Inside of the request headers, if supported, the password for accessing the tip can be passed.
This returns a session token that is then used for all future requests to be authenticated.
Supports GET (all status data), POST (delete, if available as option)

T2 `/tip/<uniq_Tip_$ID>/comment`

Both WB and Receiver can write a comment in a Tip (POST only)

### Tip subsection API (WhistleBlower only)

T3 `/tip/<uniq_Tip_$ID>/files`

Add a new folder files in the associated submission, (update the Tip for all the
receiver, in regards of the modules supports)
The material is published when 'finalized'.
(GET, POST)

T4 `/tip/<string t_id>/finalize`

Used to add a description in the uploaded files.
This action make the new uploaded data available for download.
If this action is missed, the material can be published after a timeout expiring
at midnight (MAY BE REVIEWED) (POST only)

### Tip subsection (API Receivers only)

T5 `/tip/<string t_id>/download`

This interface can be disabled by delivery configuration.

used to download the material from the
submission. if a download limit has been configured, can be requested
only if relative download count is < max_downloads (POST only).

Paramters inside the POST specify which Material Set and the requested
mode (compressed, encrypted)

T6 `/tip/<string t_id>/pertinence`

This interface can be disabled by administrative settings.
express a pertinence value (-1 or +1, True/False) (POST only)

## Receiver API

R1 `/receiver/<string t_id>/overview`

Brief summary of all related Tip, and brief view of personal settings
customizable by the receiver.

R2 `/receiver/<string t_id>/<string module_name>`

Flexible interface handled by every module configurabile by receiver

## Admin API

A1 `/admin/node/`

For configuring the *public* details of the node, the private details are
set in the specific resources

A2 `/admin/contexts/`

List, delete, update or create contexts (GET, POST), obtain all the
context_$ID, properties, description.

A3 `/admin/receivers/<group_$ID>/`

Having the context_$ID of a certain context, the admin can perform
CRUD operation over the receiver list. Adding receiver, change properties,
delete and update.

A4 `/admin/modules/<context_$ID>/<string module_type>/`

as defined in [issue #15](https://github.com/globaleaks/GLBackend/issues/15), there
are various flexible section of GLBackend configurable and choosable by the
administrator. Here would be listed, selected and configured. Every module
is a python file present in the running code, update the modules list would require
a remote access.


# Description syntax adopted in this document

In the REST specification, the JSON element are express in python cohernt embeddable list and tuple.
When this format is used:

     'listOfkeys': [
                 { 'label1': 'value-one', 'label2' : 'SpecialType-two' },
                 { }
                ]
      'simplekey': 'type'

Mean that key address an array of elements. The format of the element is reported only once, and the
possible presence of other elements is represented by " { } " before the array closure.

# Data Object involved

The simplex involved datatype used in this REST specification are:

    'Int': a numeric positive value
    'string': would be converted in unicode
    'Bool': True|False

    { 'key' : 'value' }, a tuple
    [ 'elem1', 'elem2', 'elem3' ] an array of elements

Exists also some complex datatype, detailed in a separated page: [recurring data types](https://github.com/globaleaks/GlobaLeaks/wiki/recurring-data-types), its defines the following data structures:

  * fileDict
  * folderDict
  * receiverDescriptionDict
  * nodePropertiesDict
  * adminStatisticsDict
  * publicStatisticsDict
  * formFieldsDict
  * moduleDataDict
  * contextDescriptionDict
  * commentDescriptionDict
  * tipIndexDict
  * tipSubIndex
  * tipDetailsDict
  * localizationDict

All of them are frequently addressed in this API specification.

### Addictional resources:

[Rest specification, issue #3 GLBackend](https://github.com/globaleaks/GLBackend/issues/3)

## GLBackend REST specification format

`/EXAMPLE/of/RESOURCES/`

    short description of the resource

    :GET
        * Request:
        * Response:

        all the elements not explicited in a resource, has to be intended
        with this behaviour:

        * Response:
          Status Code: 501 (Not implemented)

    :POST
        * Request:
        * Response:
        * Error handling and error codes

    :DELETE
    :PUT
        PUT and DELETE has been implemented in some operations, and
        use a POST (with create or delete boolean parameter) as fallback.


## POST fallback in complete CRUD operation

CRUD operations (Create|Update|Retrieval|Delete) is a common word meaning that a resource supports all four HTTP method (POST = update, PUT = create, GET = retrieval, DELETE = delete) and then a different HTTP method used upon a resource, a different behavior is triggered.

This lexical standard help in avoid complexity, and is frequently used in the administrative API, where the user has the privileges and the duty of get information and perform every kind of operations in them.

POST and GET are commonly the supported methods, and may happen that intermediary proxy do not support DELETE or PUT operations. HTTPS proxy performing man in the middle exists, and for this reason we're using a POST fallback whenever PUT or DELETE operation would not be permitted. Below is show how the method is wrapped by POST:

     :FORBIDDENMETHOD
     * Request:
       {
          'generic': 'dummy'
          'whatever': 'somedummy'
       }

     :POST
     * Request:
       {
          'method': 'forbiddenmethod'
          'generic': 'dummy'
          'whatever': 'somedummy'
       }

The GLBackend detecting the 'method' keyword, strip them and call the resource as intended by 'forbiddenmethod'.
The keyword 'method' in the API is intended as reserved, and is used only when an implemented complete CRUD need a fallback over the POST method.

# Resources details

U1 `/node/`

Returns information on the GlobaLeaks node. This includes submission paramters and how information should be presented by the client side application.

Follow the resource describing Node (uniq instance, opened to all)

    :GET
        Returns a json object containing all the information of the node.
        * Response:
            Status Code: 200 (OK)
            {
              'name': 'string',
              'statistics': '$nodeStatisticsDict',
              'node_properties': '$nodePropertiesDict',
              'contexts': [ '$contextDescriptionDict', { }, ],
              'description': '$localizationDict',
              'public_site': 'string',
              'hidden_service': 'string',
              'url_schema': 'string'
             }

U2 `/submission`

    :GET
        This creates an empty submission and returns the ID
        to be used when referencing it as a whistleblower.
        sessionID is defined in recurringtypes, and is a 50byte random string.
        * Response:
          Status Code: 200 (OK)
          {
              'submission_id': 'sessionID',
              'creation_time': 'Time'
          }
          Status code: 201 (Created)

**common behaviour in /submission/<submission_$ID>**

Error handling

    If submission_$ID is invalid
        Status Code: 204 (No Content)
        { 'error_code': 'Int', 'error_message': 'submission ID is invalid' }

    If configuration REQUIRE anonymous upload, and the WB is not anonymous
        Status Code: 415 (Unsupported Media Type)
        { 'error_code': 'Int', 'error_message': 'Anonymity required to perform a submission' }

U3 `/submission/<submission_$ID>/status`

This interface represent the state of the submission. Will show the
current uploaded data, choosen group, and file uploaded.

permit to update fields content and group selection.

    :GET
        Returns the currently submitted fields, selected group, and uploaded files.
        * Response:
          {
            'fields': [ '$formFieldsDict' ],
            'receivers_selected': [ '$receiverDescriptionDict' ],
            'creation_time': 'Time'
          }

    :POST
        * Request:
          {
            'fields': [ '$formFieldsDict' ]
            'receiver_selected': [ 'receiverID', 'receiverID' ]
          }

        * Response:
          Status Code: 202 (accepted)

        * Error handling:
          As per "common behaviour in /submission/<submission_$ID/*"
          If receiver ID is invalid:
            { 'error_code': 'Int', 'error_message': 'receiver selected ID is invalid' }
          a receiver ID is invalid if: 
            . receiver do not match in the context
          If the property of "receiver selection" is not set, the receiver_selected value
          is IGNORED.

U4 `/submission/<submission_$ID>/finalize`

    uploaded files are collected in a folder. The various uploaded file are part of a Folder, and the 
    WB may set a name and a description for that folder.

    :POST
        checks if all the 'Required' fields are present, then
        completes the submission in progress and returns a receipt.
        The WB may propose a receipt (because is a personal secret
        like a password, afterall)

        * Request (optional, see "Rensponse Variant" below):
          {
            'proposed-receipt': 'string'
            'folder_name': 'string'
            'folder_description': 'string'
          }

        * Response (HTTP code 412, Precondition Failed):
          If one of the fileDict is not complete, the finalize can't be performed.
          { 'error_code': 'Int', 'error_message': 'The upload appears not yet complete' }

        * Response (HTTP code 200):
          If the receipt is acceptable with the node requisite (minimum length
          respected, lowecase/uppercase, and other detail that need to be setup
          during the context configuration), i saved as authenticative secret for
          the WB Tip, is echoed back to the client Status Code: 201 (Created)

          Status Code: 200 (OK)
          { 'receipt': 'string (with receipt EQUAL to proposed-receipt)' }

        * Response (HTTP code 201):
          If the receipt do not fit node prerequisite, or is missing,
          the submission is finalized, and the server create a receipt.
          The client print back the receipt to the WB.

          Status Code: 201 (Created)
          { 'receipt': 'string' }

        Both response finalize the submission and the only difference is in the HTTP
        return code. This has been discussed (or would be discussed)
        [issue #19, Receipt, proposal of expansion](https://github.com/globaleaks/GLBackend/issues/19)

        * Error handling:
          As per "common behaviour in /submission/<submission_$ID/*"

          If the field check fail
          Status Code: 406 (Not Acceptable)
          { 'error_code': 'Int', 'error_message': 'fields requirement not respected' }

U5 `/submission/<submission_$ID>/files`,

    This interface supports resume.
    This interface expose the JQuery FileUploader and the REST/protocol
    implemented on it.
    FileUploader has a dedicated REST interface to handle start|stop|delete.
    Need to be studied in a separate way.

    The uploaded files are shown in /status/ with the appropriate
    '$fileDict' description structure.

**At the moment is under research:**
https://docs.google.com/a/apps.globaleaks.org/document/d/17GXsnczhI8LgTNj438oWPRbsoz_Hs3TTSnK7NzY86S4/edit?pli=1

    :GET
        need to return the uploaded files for the session, in fileDict. fileDict
        contain also the actual size and if the file is completed or not.
        differents fileDict may exists for the same session_id, and the filename works
        as unique idetified (then, may not be uploaded two different file with the same filename)
    :PUT
        sent the fileDict information and the chunks of the file. Appending of previously started
        upload is linked to the incomplete file, looking for the same filename.
    :DELETE
        delete a file, from a filename, and the temporary fileDict informations
    :POST
        update a filedict struct, based on the filename.


T1 `/tip/<uniq_Tip_$ID>` (shared between Receiver and WhistleBlower)

    :GET
        Permit either to WB authorized by Receipt, or to Receivers.
        Both actors have a single, authorized and univoke "t_id".

        Returns the content of the submission with the specified ID.
        Inside of the request headers, if supported, the password for accessing
        the tip can be passed. This returns a session cookie that is then
        used for all future requests to be authenticated.

        * Response: 
          The response is composed by the complex element tipDetailDict alone:
          {
            "tip": "$tipSubIndex"
            "tip_data": [ $formFieldsDict ]
            "folder": [ $folderDict ]
            "comment": [ $commentDescriptionDict ]
            "receiver_selected": [ $receiverDescriptionDict ]
           }
         Status Code: 200 (OK)

        * Error handling:
          If Tip $ID invalid
          Status Code: 204 (No Content)
          { 'error_code': 'Int', 'error_message': 'requested Tip ID is expired or invalid' }

    :POST
        Used to delete a Tip. Two different kind of removal can exists actually,
        the "personal-delete" remove the Tip of the receiver (or of the whistleblower,
        and "submission-delete" remote all the Tip relative to a specific submission.
        (remove options are present if the users has sufficient priviledges, depends
        on the configuration settings)

        * Request:
        {
            'personal-delete': 'Bool'
            'submission-delete': 'Bool'
            'escalate': 'Bool'
        }

        * Response:
          If the user has right permissions and the node support that requests:
          Status Code: 200 (OK)

          If the user has not permission:
          Status Code: 403 (Operation Forbidden)
          { 'error_code': 'Int', 'error_message': 'Operation forbidden' }


T2 `/tip/<uniq_Tip_$ID>/comment` (shared between Receiver and WhistleBlowe)

    Permit either to WB authorized by Receipt, or to Receivers.
    adds a new comment to the submission.

    :POST
        * Request:
            {
                'comment': '$commentDescriptionDict'
            }

        * Response:
          Status Code: 200 (OK)

        * Error Response, happen when comment are disable:
          Status Code: 204 (No Content)
          { 'error_code': 'Int', 'error_message': 'Operation forbidden' }

        * Error handling
          as per `GET /tip/<uniq_Tip_$ID>/`


T3 `/tip/<uniq_Tip_$ID>/files` (WhistleBlower)

    perform update operations. If a Material Set has been started, the file is appended
    in the same pack. A Material Set is closed when the `finalize` is called.

    This interface is implemented using (jQueryFileUploader) in the same way of U5

       * Error handling:
         As per jQueryFileUploader
         and as per `/tip/<uniq:_Tip_$ID>/`


T4 `/tip/<uniq_Tip_$ID>/finalize` (WhistleBlowing)

    Used to complete the files upload, completing the Folder with a name and a description. Has the same effect and check ofs of U4.

    :POST
        * Request:
        { 'folder_name': 'string',
          'folder_description': 'string'
        }

        * Response:
          HTTP code 200
        * Error handling as per `/tip/<uniq_Tip_$ID>/finalize`


T5 `/tip/<uniq_Tip_$ID>/download` (Receiver - **Delivery module dependent**)

    This REST interface would be likely present, and in future would be moved
    in a separate documentation of optional REST interfaces. Is implemented by
    the module 'delivery_local' (default module for delivery), has the property
    to permit a limited amount of download, an then invalidate itself.

    Used to download the material from the
    submission. Can only be requested if the user is a Receiver and the download_counter
    is less than the configured threshold of maximum_download.
    download counter stay in the single fileDict (maybe in further version, file would be
    downloaded separately)

    :GET
        * Request:
             { 'fID': 'folderID' }

        * Response:
             download the file 
             Status Code: 200 (OK)


T6 `/tip/<uniq_Tip_$ID>/pertinence` (Receiver only)

    Optional (shall not be supported by configuration settings)
    express a vote on pertinence of a certain submission.
    This can only be done by a receiver that has not yet voted.

    :POST
        * Request:
          { 'pertinence-vote': 'Bool' }

        * Response:
          Status Code: 202 (Accepted)
        _ Error handling as per `/tip/<string t_id>/`


# Receiver API

R1 `/receiver/<uniq_Tip_$ID>/`

This interface expose all the receiver related info, require one valid Tip authentication.
This interface returns all the options available for the receiver (notification and delivery)
and contain the require field (empty or compiled)

depends from the node administator choose and delivery/notification extension, the capability
to be configured by the user.

(tmp note: overview is the replacement of the previous release "Bouquet")
note, this access model imply that a receiver can configured their preferences only having a
Tip opened for him. This default behaviour would be overrided by modules.

    :GET
       * Response:
         Stauts Code: 200 (OK)
         {
             'tips': '$tipIndexDict', 
             'notification_method': [ '$moduleDataDict', { } ],
             'delivery_method': [ '$moduleDataDict', { }  ],
             'receiver_properties': '$receiverDescriptionDict'
         }

    :(GET and POST)
        * Error code:
        _ If t_id is invalid
          Status Code: 204 (No Content)
          { 'error_code': 'Int', 'error_message': 'requested Tip ID is expired or invalid' }

R2 `/receiver/<string t_id>/<string module_type>`

Every module need a way to specify a personal interface where receive preferences, this would be
used in Notification and Delivery modules.

    The REST concept is the CRUD used in A2,A3,A4

    <module_type> for the receiver, may assume only two meaning, in lowercase:
    'notification'
    'delivery'

    :GET
        * Response:
          Status Code: 200 (OK)
          {
              'modules': [ '$moduleDataDict', {} ]
          }

    :POST
        * Request:
          {
              'method': 'string',
              'module': '$moduleDataDict'
          }

    :PUT
        * Request:
          {
              'module': '$moduleDataDict'
          }

    :DELETE
        * Request:
          {
              'module': '$moduleDataDict'
          }

# Admin API

A1 `/admin/node`

    The Get interface is thinked as first blob of data able to present the node,
    therefore not all the information are specific of this resource (like
    contexts description or statististics), but for reduce the amount of request
    performed by the client, has been collapsed into.

    :GET
        Returns a json object containing all the information of the node.
        * Response:
            Status Code: 200 (OK)
            {
              'name': 'string',
              'admin_statistics': '$adminStatisticsDict',
              'public_stats': '$publicStatisticsDict,
              'node_properties': '$nodePropertiesDict',
              'contexts': [ '$contextDescriptionDict', { }, ],
              'node_description': '$localizationDict',
              'public_site': 'string',
              'hidden_service': 'string',
              'url_schema': 'string'
             }

    :POST
        Changes the node public node configuration settings
        * Request:
            {
              'name': 'string',
              'admin_statistics_ratio', 'int',
              'public_statistics_ratio', 'int',
              'description': '$localizationDict',
              'public_site': 'string',
              'hidden_service': 'string',
              'url_schema': 'string'
              'do_leakdirectory_update': 'Bool',
              'new_admin_password': 'string',
             }

    The two "_ratio" variables, mean the minutes interval for collect statistics,
    because the stats are collection of the node status made over periodic time,
    here shall be configured.

    This interface does not return an error, except as wrong authentication,
    need to be readed: http://twistedmatrix.com/documents/10.1.0/web/howto/web-in-60/http-auth.html


A2 `/admin/contexts/`

    List, create, delete and update all the contexts in the Node.

    :GET
        Returns a json object containing all the contexts information.
        * Response:
          Status Code: 200 (OK)
        {
          'contexts': [ '$contextDescriptionDict', { } ]
        }

    :POST
        * Request:
          Implements the fallback if PUT and DELETE method do not work
        {
          'method' : 'string',
          'context': '$contexDescriptionDict',
        }

    :DELETE
        Remove an existing context, same effect of POST with delete = True
        {
          'context': '$contexDescriptionDict'
        }

    :PUT
        Create a new context, same effect of POST with create = True
        {
          'context': '$contexDescriptionDict'
        }

        * Response:
          As per **common behaviour in Admin resorces**

A3 `/admin/receivers/<context_$ID>/`

    All the operations, in case of wrong group_$ID, return:
        Error Code 400 (Bad Request)
        { 'error_code': 'Int', 'error_message': Invalid group ID' }

    :GET
        Returns a json object containing all the receivers information,
        coherently to the module requested.

        * Response:
          Status Code 200 (OK)
            {
               'receivers' : [ '$receiverDescriptionDict', { } ]
            }

          In this case, the remote ticketing system module, has not a single receiver
          confiugured.
          This module is configured to describe a specific group, and when the users
          of this group need to be contacted, the module relay. the properties are
          UnSet because not used (the submission is dispatch in a remote system).

    :POST
        * Request:
          update or create a new receiver (if permitted) in the associated module,
          works as fallback if PUT or DELETE method are not usable.
            {
              'method': 'string',
              'receiver': '$receiverDescriptionDict'
            }

    :DELETE
        delete an available receiver, in the selected module/group,
        same effect of POST with delete = True
        * Request:
            {
              'receiver': '$receiverDescriptionDict'
            }

    :PUT
        create a new receiver (if available), in the selected module/group
        same effect of POST with create = True
        * Request
            {
              'receiver': '$receiverDescriptionDict'
            }

       * Response:
          As per **common behaviour in Admin resorces**

          If something goes wrong due to the interal checks of the module:
            Error Code 501 (Not Implemented)
            { 'error_code': 'Int', 'error_message' : 'module error details' }


A4 `/admin/modules/<context_$ID>/<string module_type>`

These interface permit to list, configure, enable and disasble all the
available modules.
The modules are flexible implementation extending a specific part of GLBackend,

    <string module_type> for the administrator, may assume three meaning, in lowercase:
    'notification'
    'delivery'
    'inputfilter'

    :GET
        * Response:
        {
          'modules_available': [ '$moduleDataDict', { } ]
        }

    :POST
        * Request:
        {
          'module_settings': [ '$moduleDataDict', { } ]
        }

        * Response:
          the same as GET

          'status' if is True mean that the module would be activated,
          else, is False, mean that the module would be deactivated.
          The previous status of the module is not checked, but during
          the activation some module dependend check may fail, in those
          cases:

            Error Code 501 (Not Implemented)
              { 'error_code': 'Int', 'error_message' : 'module error details' }

          Otherwise, if request is accepted:
            Status Code 200 (OK)


# Incomplete issues & further expansions

### the localization management

  * need the admin to be able to perform multi language configuration, of a settings/fields/node ? 

### incomplete submissions

  * if a fileDict is completed, but is not finalized, would be show to an administrator (need a dedicated admin API)

### god mode

  * an admin have the right to see active tip of the others ? (actually not)

### Comments range and delete

   * large number of comments should make Tip slow to be acceded, maybe comments need a separate interface, to be loaded by range
   * dedicated comments interface, and commentID presence, may enable selective removal of the comments.

### Weird DELETE supports & explanation

   * the DELETE in the CRUD here has the (odd) requirement that only with the resource passed, the same resource would be deleted. This is intended to be a guarantee that who is deleting a resource, has the latest available version, and would not be able to delete a resource if has an outdated knowledge of the same resource.
      * otherwise, delete can works well simply having the ID of the resource.

### fileDict hash

   * would be useful implement an hashing mechanism, providing integrity checks, since the client to the downloaded folder. for this reason, need to be recognized an available algorithm shared between OpenPGP.js and PyCrypto.
