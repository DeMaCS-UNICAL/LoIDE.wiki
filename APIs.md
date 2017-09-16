## Description of APIs
## Websocket
The _Gui_ opens a communication canal with the web server _Node_ with the setted configurations (_solver options_, _program_).

Meanwhile, the _Gui_, listens to receive the data or eventual errors from the web server.     

The web server, just received the data, opens a communication canal with the web socket  _EmbASPServerExecutor_.

_EmbASPServerExecutor_ receives the data, processes them with _DLV_ or _CLingo_ solver, based on the request, and sends them to the web server who is waiting for a response.      
The data, goes up again until the _Gui_ that will show them on the right container.     

The datas are in **_Json_** format.    

### Success Request     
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

### Error Request     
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
  "error": "Sorry, there is an error"
}
```