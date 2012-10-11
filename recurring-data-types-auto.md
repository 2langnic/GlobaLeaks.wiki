# Simple data elements

  * commentENUM: '(your|external|whistleblower)'

  * contextID: 'c_[a-zA-Z]{20,20}$'

  * dateType: ''

  * folderID: 'f_[a-zA-Z]{20,20}$'

  * moduleENUM: '(notification|delivery|inputfilter)'

  * moduleID: 'm_\d{10,10}$'

  * receiptID: '\d{10,10}$'

  * receiverID: 'r_[a-zA-Z]{20,20}$'

  * submissionID: 's_[a-zA-Z]{50,50}$'

  * timeType: ''

  * tipID: 't_[a-zA-Z]{50,50}$'


# Complex data elements
## adminStatisticsDict

This containers need to be defined, IMHO would be an aggregate
of information collected about the latest X-hours of the node
and so far

    submission_received: <type 'int'>
    receiver_accesses: <type 'int'>
    hours_interval: <type 'int'>
    download_number: <type 'int'>


## commentDescriptionDict

    date: <class 'globaleaks.messages.base.timeType'>
    writtentext: <type 'unicode'>
    commenttype: <class 'globaleaks.messages.base.commentENUM'>
    author: <type 'unicode'>


## contextDescriptionDict

fields: one or more, but almost one field is needed

selectable_receiver:
update, the previous flag before was documented as
node-wise configuration, now is context-wise

receivers: properties in Receiver element

language_supported: it's the collection of Language from 'receivers'

    escalation_threshold: <type 'int'>
    c_id: <class 'globaleaks.messages.base.contextID'>
    language_supported: <type 'unicode'>
    name: <type 'unicode'>
    fields: [{}]
    update_date: time
    context_description: <type 'unicode'>
    selectable_receiver: <type 'bool'>
    receivers: [<class 'globaleaks.messages.base.receiverDescriptionDict'>]
    creation_date: <class 'globaleaks.messages.base.timeType'>


## fileDict

    completed: <type 'bool'>
    filename: <type 'unicode'>
    file_description: <type 'unicode'>
    content_type: <type 'unicode'>
    date: <class 'globaleaks.messages.base.dateType'>
    cleaned_meta_data: <type 'bool'>
    size: <type 'int'>


## folderDict

    files: [<class 'globaleaks.messages.base.fileDict'>]
    download_performed: <type 'int'>
    folder_name: <type 'unicode'>
    fID: <class 'globaleaks.messages.base.folderID'>
    folder_description: <type 'unicode'>


## formFieldsDict

field_type need to be defined as ENUM, in the future,
and would be the set of keyword supported by the
client (text, textarea, checkbox, GPS coordinate)

    name: <type 'unicode'>
    hint: <type 'unicode'>
    required: <type 'bool'>
    presentation_order: int
    value: <type 'unicode'>
    label: <type 'unicode'>
    type: <type 'unicode'>


## localizationDict

This object would be implemented when localization would be solved
as issue: https://github.com/globaleaks/GLBackend/issues/18



## moduleDataDict

    module_description: <type 'unicode'>
    user_options: [<class 'globaleaks.messages.base.formFieldsDict'>]
    module_type: <class 'globaleaks.messages.base.moduleENUM'>
    name: <type 'unicode'>
    active: <type 'bool'>
    mID: <class 'globaleaks.messages.base.moduleID'>
    service_message: <type 'unicode'>
    admin_options: [<class 'globaleaks.messages.base.formFieldsDict'>]


## nodePropertiesDict

Gradually this options has been shrinked because:
1) threat model need to be completed
2) some of them has been moved in the Contexts
3) CBP are aimed in leakdirectory integration

    anonymous_submission_only: <type 'bool'>


## publicStatisticsDict

The following container is used for the public statistic,
collected by site that perform uptime and/or measurement,
or readed by users.
Need to be defined, depends what's is considered to be
harmless for node life, and what's can be easily collected

    active_receivers: <type 'int'>
    active_contexts: <type 'int'>
    uptime_days: <type 'int'>


## receiverDescriptionDict

    can_trigger_escalation: <type 'bool'>
    can_postpone_expiration: <type 'bool'>
    creation_date: <class 'globaleaks.messages.base.timeType'>
    can_configure_notification: <type 'bool'>
    last_update_date: <class 'globaleaks.messages.base.timeType'>
    receiver_tags: <type 'unicode'>
    rID: <class 'globaleaks.messages.base.receiverID'>
    language_supported: [<type 'unicode'>]
    receiver_description: <type 'unicode'>
    can_configure_delivery: <type 'bool'>
    receiver_level: <type 'int'>
    can_delete_submission: <type 'bool'>
    receiver_name: <type 'unicode'>


## tipDetailsDict

This element contain mostly of the descriptive information
of the Tip

    comment: <class 'globaleaks.messages.base.commentDescriptionDict'>
    receiver_selected: <class 'globaleaks.messages.base.receiverDescriptionDict'>
    tip_data: <class 'globaleaks.messages.base.formFieldsDict'>
    tip: <class 'globaleaks.messages.base.tipSubIndex'>
    folder: <class 'globaleaks.messages.base.folderDict'>


## tipIndexDict

Remind, this Tip access is different for every receiver,
Remind: this object is the LIST OF ACTIVE TIP, does not
cover the content.

    tiplist: [<class 'globaleaks.messages.base.tipSubIndex'>]
    cID: <class 'globaleaks.messages.base.contextID'>


## tipSubIndex

    access_limit: <type 'int'>
    access_performed: <type 'int'>
    creation_date: <class 'globaleaks.messages.base.timeType'>
    tID: <class 'globaleaks.messages.base.tipID'>
    last_update_date: <class 'globaleaks.messages.base.timeType'>
    folder_number: <type 'int'>
    comment_number: <type 'int'>
    expiration_date: <class 'globaleaks.messages.base.timeType'>
    download_limit: <type 'int'>
    notification_adopted: <type 'unicode'>
    overall_pertinence: <type 'int'>
    delivery_adopted: <type 'unicode'>
    tip_title: <type 'unicode'>



