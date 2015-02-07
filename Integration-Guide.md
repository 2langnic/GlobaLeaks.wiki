It is possible to integrate GlobaLeaks within third party websites, hosting it centrally on a main site and integrating in many other sites.

Distributed organizations can take advantage of such integration to facilitate/empower all of the network partners.

GlobaLeaks does provide two "embeddable" interface that are:
* Submission Interface (to make a new submission)
* Receipt page (to get back on an existing submission

Integration can be done by using iframe like the following example:

<!--<iframe width="100%" height="100%" frameborder="0" src="https://occrp.org/leaks/#/embedded/submission?lang=en&context=06cb60d2-13a4-4aa3-926f-85b64f12239d&context_selectable=false"></iframe>-->
<br><hr><br>
<!--<iframe width="100%" height="100%" frameborder="0" src="https://occrp.org/leaks/#/embedded/receipt?lang=en"></iframe>-->




There are several options to do it:

Loading GlobaLeaks URL (on a new page or iframe) directly on submission page with:

  ## pre-selected language

    You can pass parameters such as ?lang=langcode (ie: ?lang=en for english)

  ## pre-selected context

    You can pass parameters such as ?context=ContectGUID (ie: ?context=for english)

  ## pre-selected Receiver

    You can pass parameters such as ?receiver=ReceiverGUID (ie: ?receiver=) TODO

If you need to set both the language and the you should make something like ?lang=en&context=

  ## Context Selection
   context_selectable=false



## Tor2web settings

On the Tor2web settings those are the relevant stuff to make it working:
blockhotlinking = False # Enable loading of images from iframe (usually disable for public tor2web servers)
disable_tor_redirection = True # don't worry, it's managed by GlobaLeaks in the GLClient

* Embedding GlobaLeaks as a Widget into an existing web page


##