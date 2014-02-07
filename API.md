
Wizard fields description:

        {
          incremental_number: 0,
          localized_name: { en: 'name', it: 'nome' }
          localized_hint : { en: 'the name of the subject' , it : 'er nome del tizio' }
          type : 'text'
          trigger : [ 1, 2 ]
          defined_options = None # depends on 'type'
        }
        {
          incremental_number: 1,
          localized_name: { en: 'role', it: 'ruolo' }
          localized_hint : { en: 'the role of the subject' , it : 'er titolo del tizio' }
          type : 'radio'
          trigger: None
          defined_options = [
             {u'order': 1, u'value': u'a',
                u'localized_name':  { en : 'chief', it : 'capo' },
             {u'order': 2, u'value': u'b', u'name': u'b',
                u'localized_name': { en : 'slave', it : 'schiavo' }
             {u'order': 3, u'value': u'c',
                u'localized_name': { en : 'consultant', it : 'consulente' }
          ]
        }
        {
          incremental_number: 2
          localized_name: { en: 'departement', it: 'dipartimento' }
          localized_hint : { en: 'the department with the issue' , it : 'er dipartimento immerdatooo' }
          type : 'radio'
          trigger: None
          defined_options = [
             {u'order': 1, u'value': u'a',
                u'localized_name':  { en : 'marketing', it : 'pubblicitari' },
             {u'order': 2, u'value': u'b', u'name': u'b',
                u'localized_name': { en : 'information technology', it : 'i nerd!' }
        }