# TODO

https://github.com/globaleaks/GLClient/commit/d54089005fc5d937ab106d2dfd97ccef13d755ac

  * context_gus + context dict
  * context_gus required in submission, but make POST instead of GET
  * should this be receivers_selected or receiver_selected = should be receivers_selected, and also the data expected need to be define (just receiver_gus is enough, if client has already cached the _gus -> name, description, relationship)
  * file is not included here (requests.js) because that is a task for the fileuploader plugin.
  * https://github.com/globaleaks/GlobaLeaks/wiki/API-Specification takes receiver_selected in post while it returns receivers_selected in the GET. This should be made uniform.
  * do I actually need to pass all the module_data_dict here? Not just a key? 
      * this behavior is inherit by the request/answer messages, when the API has need to be shrink, some data format had been used both in answer and request. in fact, in answer the data would be complete (and perhaps cached by the client), and the request would be small as possible, eg: only a list of _id _gus etc. 
  * no key to reference what context we are updating? Should the whole list of contexts be sent back to the backend?
      * in /admin/contexts and /admin/receivers and /admin/modules, all the API require a specified _gus. But PUT ad POST need to be reverted between, and when is created a new context/receiver, is needed a "dummy" _gus, because the API need to match a specific regexp (https://github.com/globaleaks/GLBackend/blob/master/shooter/wizard.sh) I don't know if this approach is fine (because the possibility of mistake is reduced, and a single URL has CRUD operations) or in the creation operation is better have another path declared.
   *  (speaking of fields.element == 'text' -> placeholder, required) perhaps we can change the API to better accomodate this
      * this required to be defined, the combo of the feature "available" to the node admin, in order to select text|textarea|radio|int, required and order (perhaps, some grid spaces ?). we need to merge the administrative interface and preview and the supportable elements in the fields. 
   * XXX I need in the API of the admin to get back the list of languages that it supports. The language code should follow: http://en.wikipedia.org/wiki/ISO_639-1
      * the laguages supported by the node ? it's not yet specified, I've some ideas 



# OLD changes

Some update during the development need to be written.

  * In contextDict, the "id" has been substituted with "context\_gus" (U1, A1, A2)
  * When the list of contexts is returned, is called "context\_list" (A2)

  * The admin receiver do not take a context_gus as URL parameter, but a receiver\_gus (is an operation over a specific receiver resources)

  * The submission new (U2) need to take the context in the URL: /submission/\<context\_unique\_string\>/new.


