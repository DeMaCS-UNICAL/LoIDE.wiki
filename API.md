## Description of LoIDE API
## Websocket
Execute the **program** in "_program_" with the **option** in "_name_" and the specific **solver** in "_language_" and "_engine_"
   
### Example value 
```javascript
{
  "language": "asp",
  "engine": "dlv",
  "option": [
    {
      "name": "-silent"
    }
  ],
  "program": [
    "test(1)."
  ]
}
```
### Json Schema
```javascript
{
  "definitions": "API's schema",
  "type": "object",
  "properties": {
    "engine": {
      "default": "dlv",
      "description": "The engine to run the program",
      "type": "string"
    },
    "language": {
      "default": "asp",
      "description": "The language to run the program",
      "type": "string"
    },
    "option": {
          "name": {
            "default": "",
            "description": "The options of the solver",
            "type": "string"
          }
      "type": "array"
    },
    "program": {
        "default": "",
        "description": "The program to be executed",
        "type": "string"
      "type": "array"
    }
  },
 "required": ["engine", "language", "program"]
}
```
### Parameter content type
_application/json_     
### Examples
### Valid Request     
* **Content**: 
```javascript
{
  "language": "asp",
  "engine": "dlv",
  "option": [
    {
      "name": "-silent"
    }
  ],
  "program": [
    "test(1)."
  ]
}
```     

### Success Response     
* **Content:** 
```javascript
{
  "model": "{test(1)}\n",
  "error": ""
}     
```

### Invalid Request     
_**Please note the missing dot in the logic program**_     
* **Content**: 
```javascript 
{
  "language": "asp",
  "engine": "dlv",
  "option": [
    {
      "name": "-silent"
    }
  ],
  "program": [
    "test(1)"
  ]
}
```     
     
### Error Response
* **Content**: 
```javascript
{
  "model": "",
  "error": "syntax error"
}
```