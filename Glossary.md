This is a list of jargon that is used inside of the GlobaLeaks software. Here we define it in a way to be unambiguous and uniform across all of their references.

### GlobaLeaks
Thi is the name of our project; GlobaLeaks is a FLOSS security focused and flexible whistleblowing platform.

### GLBackend
The serverside component of GlobaLeaks. It handles communication between Receivers and GlobaLeaks's Clients through a RESTful API.

### GlClient
The default means of interacting with a GlobaLeaks Node. This is the user interface that speaks to the GLBackend Restful API to allow Whistleblowers to submit data anonymously, Receivers to access the data submitted by the Whistleblower and NodeAdmins to configure the node.

### Node
or GlobaLeaks Node. A single GlobaLeaks installation, configured to handle submissions and notify it to the receivers.

### NodeAdmin
The entity that is running the GlobaLeaks Node.

### WhistleBlower
The user that submits an anonymous Tip through the GlobaLeaks Node.

### Receiver
The entity receiving the anonymous Tip submitted by the Whistleblower.

### Tip
The information being disclosed by the Whistleblower to the Receivers through means of the GlobaLeaks Node.

### Form
Or Submission Form.
The fields that the Whistleblower should fill out for completing a Submission to a GlobaLeaks Node. Information contained inside of the Submission Form will be transformed into a Tip.

### Context(s)
A Whistleblower is able to choose the context that fits most their Tip. A GlobaLeaks Node may have more than one context and every context should have different Forms.

### Group
Or Tags.
A set of logically grouped Receivers.

### Receipt
What a Whistleblower gets back as token for proving they have submitted a certain Tip. This token may be conserved to re-authenticate or destroyed.

### Submission
The action performed by the Whistleblower to submit a Tip to the GlobaLeaks node and receive a Receipt.

### Delivery
Method used by a Receiver to retrieve the content of a Tip.

### Notification
Method used to notify a Receiver that a new Tip is available.
