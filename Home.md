# **Business Logic DB API**

**GET** /business_logic_db_layer/result/

parameters:
* ordinal
* number
* info
* subject
* path_difficulty
* shop_enum

Response:

> **200**
`{
  "fulfillmentMessages": 
                         [ {
                             "text": 
                                     {
                                       "text": [LIST OF RESULTS]
                                     }
                            } ]
}`


> **404**
`{
  "fulfillmentMessages": 
                         [ {
                             "text": 
                                     {
                                       "text": "No results to show"
                                     }
                            } ]
}`

> **500**
`{
  "fulfillmentMessages": 
                         [ {
                             "text": 
                                     {
                                       "text": "ERROR: Something was wrong!"
                                     }
                            } ]
}`

**POST** /business_logic_db_layer/result/

Body request:
`
{
 'context': {
              'comune': string,
              'comune.original': string,
              'checkin': string,
              'checkin.original': string,
              'subject': string,
              'subject.original': string,
              'class_to': string,
              'class_to.original': string,
              'stop': string,
              'stop.original': string,
              'comune_from': string,
              'comune_from.original': string,
              'comune_to': string,
              'comune_to.original': string,
              'class_from': string,
              'class_from.original': string,
              'region': string,
              'region.original': string,
              'poi_activity_from': string,
              'poi_activity_from.original': string,
              'poi_activity_to': string,
              'poi_activity_to.original': string,
              'path_number': string,
              'path_number.original': string,
              'information': string,
              'information.original': string,
              'shop_enum': string,
              'shop_enum.original': string,
              'order': string,
              'order.original': string,
              'path_difficulty': string,
              'path_difficulty.original': string,
              'info_equipment': string,
              'info_equipment.original': string,
              'type_period': string,
              'type_period.original': string,
              'ordinal': int,
              'ordinal.original': int,
              'type': string,
              'type.original': string
            },
  'request_parameters': {
                          'ordinal': int,
                          'type': string,
                          'intentName': string
                        }
}`

**GET** /business_logic_db_layer/search/

parameters:
* ordinal
* number
* info
* subject
* path_difficulty
* shop_enum


**POST** /business_logic_db_layer/search/

**POST** /business_logic_db_layer/delete/