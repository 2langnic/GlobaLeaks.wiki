Path /home/x/code/GL/GLClient/www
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
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /submission
#### get

U2, Creates an empty submission and returns the ID to the WB.


### /submission/(\w+)/status
#### get

U3, refresh whistleblower client with the previously uploaded data

#### post

U3, update the whistleblower stored data, expect in safereq
fields: an array of formFieldsDict
receivers: an array of receiverID
verify in the local settings if the receivers shall be choosen by WB
if some fields are required, is not check here.


### /submission/(\w+)/finalize
#### post

Finalize the submission and create data inside of the database,
perform checks if the required fiels has been set


### /submission/(\w+)/files
#### get

retrive the status of the file uploaded, the
submission_id has only one folder during the first
submission

XXX remind: in the API-interface is not yet defined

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
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /tip/(\w+)/finalize
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /tip/(\w+)/download
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /tip/(\w+)/pertinence
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /receiver/(\w+)
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /receiver/(\w+)/(notification|delivery)
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /admin/node
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /admin/contexts/(\w+)
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /admin/receivers/(\w+)
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /admin/modules/(\w+)/(notification|delivery|inputfilter)
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


### /(.*)
_Undocumented_
see <https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification>


