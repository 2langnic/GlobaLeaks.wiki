Serving GLClient from /home/x/code/GL/GLClient/www
## Summary of API
* `/node`

* `/submission`

* `/submission/(\w+)/status`

* `/submission/(\w+)/finalize`

* `/submission/(\w+)/files`

* `/tip/(\w+)`

* `/tip/(\w+)/comment`

* `/tip/(\w+)/files`

* `/tip/(\w+)/finalize`

* `/tip/(\w+)/download`

* `/tip/(\w+)/pertinence`

* `/receiver/(\w+)`

* `/receiver/(\w+)/(notification|delivery)`

* `/admin/node`

* `/admin/contexts/(\w+)`

* `/admin/receivers/(\w+)`

* `/admin/modules/(\w+)/(notification|delivery|inputfilter)`

* `/(.*)`

## Detailed specification
### /node

Returns information on the GlobaLeaks node. This includes submission
paramters and how information should be presented by the client side
application.

Follow the resource describing Node (uniq instance, opened to all)



#### get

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



### /submission
#### get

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


### /submission/(\w+)/status

This interface represent the state of the submission. Will show the current
uploaded data, choosen group, and file uploaded.

permit to update fields content and group selection.

#### get

Returns the currently submitted fields, selected group, and uploaded files.
* Response:
{
'fields': [ '$formFieldsDict' ],
'receivers_selected': [ '$receiverDescriptionDict' ],
'creation_time': 'Time'
}

#### post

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


### /submission/(\w+)/finalize
#### post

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

Both response finalize the submission and the only difference is in the
HTTP return code. This has been discussed (or would be discussed)
[issue #19, Receipt, proposal of expansion](https://github.com/globaleaks/GLBackend/issues/19)
* Error handling:
As per "common behaviour in /submission/<submission_$ID/*"

If the field check fail
Status Code: 406 (Not Acceptable)
{ 'error_code': 'Int', 'error_message': 'fields requirement not respected' }



### /submission/(\w+)/files

This interface supports resume.
This interface expose the JQuery FileUploader and the REST/protocol
implemented on it.
FileUploader has a dedicated REST interface to handle start|stop|delete.
Need to be studied in a separate way.

The uploaded files are shown in /status/ with the appropriate
'$fileDict' description structure.

At the moment is under research: <https://docs.google.com/a/apps.globaleaks.org/document/d/17GXsnczhI8LgTNj438oWPRbsoz_Hs3TTSnK7NzY86S4/edit?pli=1>


#### get

need to return the uploaded files for the session, in fileDict. fileDict
contain also the actual size and if the file is completed or not.
differents fileDict may exists for the same session_id, and the filename works
as unique idetified (then, may not be uploaded two different file with the same filename)

#### post

:description, dict of text describig the file uploaded
(or not yet complete) by PUT, every time a new
files_POST is reached, all the files description is
updated

#### put

Take the new data and append to the file, contain sync,
need to be checked prorperly

#### delete

:filename, remove a complete or a partial uploaded
file


### /tip/(\w+)
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /tip/(\w+)/comment
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /tip/(\w+)/files

files CURD at the moment is not yet finished
along with the javascript part.

_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /tip/(\w+)/finalize
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /tip/(\w+)/download

Receiver only - enabled only if local delivery is set

_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /tip/(\w+)/pertinence

pertinence is marked as GET, but need to be a POST,
either because a receiver may express +1 -1 values,
and because can be extended in the future

_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /receiver/(\w+)

We should implement here all the operations that are related to the
receiver.
All the top level handlers should go here, all the more "advanced" logic
should go in a separate object that is under the receiver namespace (i.e.
it should be inside of the globaleaks/receiver/ directory)

_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /receiver/(\w+)/(notification|delivery)
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /admin/node

Get the node main settings, update the node main settings

_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /admin/contexts/(\w+)

classic CURD in the 'contexts'

_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /admin/receivers/(\w+)

classic CURD in the 'receivers'

_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /admin/modules/(\w+)/(notification|delivery|inputfilter)

A limited CURD (we've not creation|delete, just update, with
maybe a flag that /disable/ a module)

_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /(.*)
A simple handler that can serve static content from a directory.

To map a path to this handler for a static data directory /var/www,
you would add a line to your application like::

application = web.Application([
(r"/static/(.*)", web.StaticFileHandler, {"path": "/var/www"}),
])

The local root directory of the content should be passed as the "path"
argument to the handler.

To support aggressive browser caching, if the argument "v" is given
with the path, we set an infinite HTTP expiration header. So, if you
want browsers to cache a file indefinitely, send them to, e.g.,
/static/images/myimage.png?v=xxx. Override ``get_cache_time`` method for
more fine-grained cache control.

_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


