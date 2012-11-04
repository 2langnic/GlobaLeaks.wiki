Some update during the development need to be written.

  * in contextDict, the "id" has been substituted with "context_gus" (U1, A1, A2)
  * when the list of contexts is returned, is called "context_list" (A2)

  * the admin receiver do not take a context_gus as URL parameter, but a receiver_gus (is an operation over a specific receiver resources)

  * the submission new (U2) need to take the context in the URL: /submission/<context_unique_string>/new.

