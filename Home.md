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
> **404**
> **500**

**POST** /business_logic_db_layer/result/

Body request:

{

  'context': {

               'comune',

               'comune.original',
                                                         'checkin': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'checkin.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'subject': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'subject.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'class_to': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'class_to.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'stop': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'stop.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'comune_from': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'comune_from.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'comune_to': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'comune_to.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'class_from': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'class_from.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'region': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'region.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'poi_activity_from': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'poi_activity_from.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'poi_activity_to': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'poi_activity_to.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'path_number': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'path_number.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'information': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'information.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'shop_enum': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'shop_enum.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'order': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'order.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'path_difficulty': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'path_difficulty.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'info_equipment': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'info_equipment.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'type_period': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'type_period.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'ordinal': openapi.Schema(type=openapi.TYPE_NUMBER),
                                                         'ordinal.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'type': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'type.original': openapi.Schema(type=openapi.TYPE_STRING),
                                                     }
                                                     ),
                'request_parameters': openapi.Schema(type=openapi.TYPE_OBJECT,
                                                     properties={
                                                         'ordinal': openapi.Schema(type=openapi.TYPE_NUMBER),
                                                         'type': openapi.Schema(type=openapi.TYPE_STRING),
                                                         'intentName': openapi.Schema(type=openapi.TYPE_STRING)
                                                     }
                                                     )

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