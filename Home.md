# **Business Logic DB API**

**GET** /business_logic_db_layer/result/

GET parameters:

```json
{
  "type: "result",
  "ordinal": "",
  "number": "",
  "info": "",
  "Class": "",
  "DifficultyActivityPath": "",
  "ShopEnum": "",
  "intentName": "retrieve",
  "user_id": "0" 
}
```

Response: **200**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["LIST OF RESULTS"]
     }
  }] 
}
```

Response: **404**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No results to show"]
     }
  }] 
}
```

**POST** /business_logic_db_layer/result/

Body request: 

```json
{
 "context": {
              "comune": "",
              "comune.original": "",
              "checkin":"",
              "checkin.original": "",
              "subject":"",
              "subject.original": "",
              "class_to": "",
              "class_to.original": "",
              "region": "",
              "region.original": "",
              "poi_activity_from": "",
              "poi_activity_from.original": "",
              "poi_activity_to": "",
              "poi_activity_to.original": "",
              "path_number": "",
              "path_number.original": "",
              "information": [],
              "information.original": [],
              "shop_enum": "",
              "shop_enum.original": "",
              "path_difficulty": "",
              "path_difficulty.original": "",
              "info_equipment": "",
              "info_equipment.original": "",
              "order": [],
              "order.original: [],
              "durata": "",
              "durata.original": ""
            },
  "request_parameters": {
                          "ordinal": 1.0,
                          "type": "result",
                          "intentName": "save",
                          "user_id": "0"
                        }
}
```

Response: **201**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["Result is saved successfully!"]
     }
  }] 
}
```

Response: **200**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["The result is already saved!"]
     }
  }] 
}
```

Response: **404**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No result found to save!"]
     }
  }] 
}
```

Response: **500**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["ERROR: Something was wrong!"]
     }
  }] 
}
```

**GET** /business_logic_db_layer/search/

GET parameters:

```json
{
  "type: "search",
  "ordinal": "",
  "number": "",
  "info": "",
  "Class": "",
  "DifficultyActivityPath": "",
  "ShopEnum": "",
  "intentName": "retrieve",
  "user_id": "0" 
}
```

Response: **200**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["LIST OF SEARCH"]
     }
  }] 
}
```

Response: **404**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No search to show"]
     }
  }] 
}
```

**POST** /business_logic_db_layer/search/

Body request: 

```json
{
 "context": {
              "comune": "",
              "comune.original": "",
              "checkin":"",
              "checkin.original": "",
              "subject":"",
              "subject.original": "",
              "class_to": "",
              "class_to.original": "",
              "region": "",
              "region.original": "",
              "poi_activity_from": "",
              "poi_activity_from.original": "",
              "poi_activity_to": "",
              "poi_activity_to.original": "",
              "path_number": "",
              "path_number.original": "",
              "information": [],
              "information.original": [],
              "shop_enum": "",
              "shop_enum.original": "",
              "path_difficulty": "",
              "path_difficulty.original": "",
              "info_equipment": "",
              "info_equipment.original": "",
              "order": [],
              "order.original: [],
              "durata": "",
              "durata.original": ""
            },
  "request_parameters": {
                          "ordinal": 0,
                          "type": "search",
                          "intentName": "save",
                          "user_id": "0"
                        }
}
```

Response: **201**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["Search is saved successfully!"]
     }
  }] 
}
```

Response: **200**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["The search is already saved!"]
     }
  }] 
}
```

Response: **404**

```json
{ 
  "fulfillmentMessages": [{
    "text": {
      "text": ["No search found to save!"]
     }
  }] 
}
```


The search is already saved!

> `{"fulfillmentMessages": [{"text": {"text": ["Search is saved successfully!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["The search is already saved!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["No search found to save!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["ERROR: Something was wrong!"]}}]}`

**POST** /business_logic_db_layer/delete/

Body request:

`{'type': string, 'ordinal': int, 'Info': string, 'number': int, 'Class': string, 'DifficultyActivityPath': string, 'ShopEnum': string, 'intentName': string}`

Response: 200

>`{"fulfillmentMessages": [{"text": {"text": ["The search is successfully deleted!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["The result is successfully deleted!"]}}]}` 

> `{"fulfillmentMessages": [{"text": {"text": ["Search table is empty"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["Result table is empty"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["Search not found!"]}}]}` or `{"fulfillmentMessages": [{"text": {"text": ["Result not found!"]}}]}`

> `{"fulfillmentMessages": [{"text": {"text": ["ERROR: Something was wrong!"]}}]}`
