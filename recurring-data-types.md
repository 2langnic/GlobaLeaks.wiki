The following document details the recurring data format, exchanged between GLClient and GLBackend.

# Goal

using this object as base for the client-server communication, would be much more easy:

  * Maintain and operate in the communication (client-server, server-client) in a more structured way.
     * external software developer has to develop client handling a limited set of data, recurring in the entire REST specification
     * patches and update would be applied in a single piece of code, avoiding dependencies from the software complexities 
     * Provide a version tracked communication system. Along with the objects, also the version of the specific is tracked, therefore newer software may detect and fallback on the old specified formats.
  * Use a validation model based on the data format, so in whatsoever input GLBackend may receive, would be able to perform security checks before accept that input, independently from the media
  * Make no mistake in assigning values to the objects (every elements has a type defined, and is regular expression checked when a new assignment is performed)

## simple data elements

TODO: define and document the precise regular expression used for the **simple data elements**

  * receiverID
  * contextID
  * tipID
  * moduleID
  * sessionID

  * string
  * int
  * bool
  * moduleENUM
  * commentENUM
  * time

## complex data elements

Those elements has a shared prefix **-Dict**.

  * fileDict: used to describe every file in GLB, completed and partial

        "filename": "string"
        "file_description": "string"
        "size": "int"
        "content_type": "string"
        "date": "time"
        "cleaned_meta_data": "bool"

  * receiverDescriptionDict

        "rID": "receiverID"
        "CanDeleteSubmission": "bool"
        "CanPostponeExpiration": "bool"
        "CanConfigureNotification": "bool"
        "CanConfigureDelivery": "bool"
        "CanTriggerEscalation": "bool" 
        "ReceiverLevel": "int" 
        "receiver_name": "string"
        "receiver_description": "string"
        "receiver_tags": "string"
        "creation_date": "time"
        "last_update_date": "time" 
        "LanguageSupported": [ "string" ]

  * nodePropertiesDict

        "AnonymousSubmissionOnly": "bool"

  * adminStatisticsDict

        "hours_interval": "int"
        "download_number": "int"
        "receiver_accesses": "int"
        "submission_received": "int"

  * publicStatisticsDict

        "active_contexts": "int"
        "active_receivers": "int"
        "uptime_days": "int"

  * formFieldsDict

        "presentation_order": "int"
        "name": "string"
        "required": "bool"
        "field_description": "string"
        "value": "string"
        "field_type": "string"

  * moduleDataDict

        "mID": "moduleID"
        "active": "bool"
        "module_type": "moduleENUM"
        "name": "string"
        "module_description": "string"
        "service_message": "string"
        "admin_options": [ formFieldsDict ]
        "user_options": [ formFieldsDict ]

  * contextDescriptionDict

        "cID": "contextID"
        "name": "string"
        "context_description": "string"
        "creation_date": "time"
        "update_date": "time"
        "fields": [ formFieldsDict ] 
        "SelectableReceiver": "bool" 
        "receivers": [ receiverDescriptionDict ]
        "EscalationTreshold": "int"
        "LanguageSupported": [ "string" ]

  * commentDescriptionDict

        "writtentext": "string"
        "commenttype": "commentENUM"
        "author": "string"
        "date": "time"

  * tipIndexDict

         "cID": "contextID"
         "tiplist": [tipSubIndex ]

  * tipSubIndex

        "tID": "tipID"
        "tip_title": "string"
        "notification_adopted": "string"
        "delivery_adopted": "string"
        "download_limit": "int"
        "download_performed": "int"
        "access_limit": "int"
        "access_performed": "int"
        "expiration_date": "time"
        "creation_date": "time"
        "last_update_date": "time"
        "comment_number": "int"
        "folder_number": "int"
        "overall_pertinence": "int"

  * tipDetailsDict

        "tip": tipSubIndex
        "tip_data": [ formFieldsDict ]
        "folder": [ fileDict ]
        "comment": [ commentDescriptionDict ]
        "receiver_selected": [ receiverDescriptionDict ]

  * localizationDict

## Old description of the same stuff (before the 29/09 update) -- DO NOT READ BELOW

    CleanedMetaData maybe expanded, actually are 0 (unknow) 1 (cleaned) 2 (not cleaned),
    and is declared by the user.

  * **localizationDict**: the Local Dict is an object used to store localized texts, in example:

        {   'IT' : 'Io mi chiamo Mario.',
            'EN' : 'Is a me, Mario!!1!',
            'FR' : "je m'appelle Marìò, pppffff"
        }

  * **receiverDescriptionDict**, series of tuple with boolean values, expressing the permissions given
    to a receiver, and series of descriptive data for the single receiver.

    **Those properties list need to be reviewed with the community and the legal team**

        {   'ReceiverID': '$ID',
            'CanDeleteSubmission': 'Bool',
            'CanPostponeExpiration': 'Bool',
            'CanConfigureNotification': 'Bool',
            'CanConfigureDelivery': 'Bool',
            'receiver_name': 'string',
            'receiver_description': 'string',
            'receiver_tags': 'string',
            'contact_data': 'string',
            'creation_date': 'Time',
            'update_date': 'Time'
            'module_id': $ID,
            'module_dependent_data': '$formFieldsDict',
            'module_dependent_stats': 'Array'
        }

    This element may contain sensitive data: is exposed only in administrative interfaces
    and personal management interface (/receivers/...)


  * **nodePropertiesDict**, series of tuple with boolean value, expressing the property
    configured in the node (those property would be in the future linked with the
    privacy policy of the node, and the security capabilities enforced in the node)

        {   'AnonymousSubmissionOnly': 'Bool',
            'AdminAreReceivers': 'Bool',
            'NodeProvideDocsPublication': 'Bool',
            'FixedCorpusOfReceiver': 'Bool',
            'ReceiverAreAnonymous': 'Bool'
        }

    **Those properties list need to be reviewed with the community and the legal team**
    **Along with the privacy policy and ethics agreement of the receivers**

  * **nodeStatisticsDict**, series of arrays containing the node statistics, _need to
    be defined_, and their generation would be controlled by the node administrator.
    Those information goes public.

  * **formFieldsDict**, series of element describing an series of Field using keyword:

        {   'element-name': 'string',
            'element-type': 'Enum',
            'default-value': 'string',
            'required': 'Bool'
        }

  * **moduleDataDict**, is an generic object used to describe flexible object in GLBackend:

        {   'name': '$ID',
            'active': 'Bool',
            'module_type': 'string'
            'module_name': 'string'
            'description': 'string',
            'admin_options': '$formFieldsDict',
            'user_options': '$formFieldsDict',
            'service_message': 'string'
        }

  * **groupDescriptionDict**, is an object used to describe a group of receivers, more than
     one group can exist in the same context (and more context can exist in the same node)
     Another way to see a group is an aggregate view of the TAGS used to describe a receiver.

        {   'group_id' : '$ID',
            'group_name': 'string',
            'description' : '$localizationDict',
            'spoken_language': 'Array, list of spoken languages',
            'group_tags': 'string',
            'receiver_list': 'Array',
            'associated_module': '$moduleDataDict',
            'creation_date': 'Time',
            'update_date': 'Time'
        }

  * /tipStatistics/, composite object containing the stats of a single Tip, concept of
     access and delivery limit need to be supported (or simply unset) inside the
     different modules.

        {   'tip_access_ID': '$ID',
            'tip_title': 'string',
            'last_access': 'Time',
            'last_comment': 'Time',
            'notification_msg': 'string',
            'delivery_msg': 'string',
            'expiration_date': 'Time',
            'pertinence_overall': 'Int',
            'requested_fields': '$formFieldsDict',
            'context_name': 'string',
            'group': '$groupDescriptionDict'
        }

    notification_msg and delivery_msg is the implementation of the old concept
    expressed with:

        'access_limit': 'Int', 'delivery_limit': 'Int',
        'access_performed': 'Int', 'delivery_used': 'Int',

    those elements, in spite of being core feature of the Tip, would be overried
    by specific notification and delivery modules, therefore, also their
    message likely need to be moven in a flexible approach.

    expiration date instead is a core feature system dependent. would be
    postponed, the data can be replicated, but this concept would remain.

  * /tipIndexDict/, this is a block of informations for the receiver, and descrive Tip lists

        {   'tip_access_ID': '$ID',
            'tip_title': 'string',
            'context_ID': '$ID',
            'group_ID': '$ID',
            'notification_adopted': 'string',
            'notification_msg': 'string',
            'delivery_adopted': 'string',
            'delivery_msg': 'string',
            'expiration_date': 'Time',
            'creation_date': 'Time',
            'update_date': 'Time'
        }

  * /contextDescriptionDict/, this series of field contain the description of a
    context. Which data is expected by the whistleblower and which group are
    configured for receive the data. If some module are enabled here and
    policy, description, public information about a context.

        {   'context_id': '$ID'
            'name': '$localizationDict',
            'groups': [ $groupDescriptionDict, {} ],
            'fields': '$formFieldsDict',
            'description': 'string',
            'style': 'string',
            'creation_date': 'Time',
            'update_date': 'Time'
        }
