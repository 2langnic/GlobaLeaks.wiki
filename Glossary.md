This is a list of jargon that is used inside of the GlobaLeaks software. Here we define it in a way to be unambiguous and uniform across all of their references.

### GlobaLeaks
Thi is the name of our project; GlobaLeaks is a FLOSS security focused and flexible whistleblowing platform.

### GLBackend
The server-side component of GlobaLeaks.

### GLClient
The client-side component of GlobaLeaks.

### GLAPI
the REST interface defined for communication between GLBackend and GLClient.

### User
the genaralized user of the GlobaLeaks application indipendently of his specific role.

### User Type (or User Role)
on Globaleaks multiple specific roles exist and Users are charecterized by a type. (e.g., NodeAdmins, Whistleblowers and Receivers)

### Node (or GlobaLeaks Node)
A single GlobaLeaks installation, configured to handle submissions and to notify the reception to the receivers.

### NodeAdmin
The user that is running the GlobaLeaks Node.

### Whistleblower
The user that submits an anonymous Tip through the GlobaLeaks Node.

### Receiver
The entity receiving the anonymous Tip submitted by the Whistleblower.

### Tip
The information disclosed by the Whistleblower to the Receivers by means of the GlobaLeaks Node.

### Form (or Submission Form)
The fields that the Whistleblower should fill out for completing a Submission to a GlobaLeaks Node. Information contained inside of the Submission Form will be enclosed into a Tip.

### Context
A Whistleblower is able to choose the context that fits most their Tip. A GlobaLeaks Node may have more than one context and every context should have different Forms.

### Group (or Tag)
A set of logically grouped Receivers.

### Receipt
What a Whistleblower get back as token to prove he has submitted a certain Tip. This token may be conserved by the Whitleblower to re-authenticate to the system or eventually can be destroyed.

### Submission
The action performed by the Whistleblower to submit a Tip to the GlobaLeaks Node.

### Notification
Method used to notify a Receiver that a new Tip is available.

### Delivery
Method used by a Receiver to retrieve the content of a Tip.
