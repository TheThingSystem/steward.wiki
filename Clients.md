Building clients which talk to the [[steward|Steward]] is [[pretty simple|Building-Simple-Clients]], and perhaps the easiest way to do so is via [Websockets](http://en.wikipedia.org/wiki/WebSocket). The steward provides two main API endpoints accessible using secure web socket protocol on port 8888, advertising this service via zero-configuration networking ([mDNS](http://en.wikipedia.org/wiki/Multicast_DNS)), perhaps better known as [Bonjour](http://en.wikipedia.org/wiki/Bonjour_(software)).

Authorised clients can connect to the, 

     wss://steward.local:8888/console

resource in order to receive logging entries from the _steward_ as well as state updates from things which talk to the steward. When a client first connects to this resource, most actors in the system will present a brief synopsis.

Alternatively they can connect to the,

     wss://steward.local:8888/manage

resource in order to manage [[activies, events, tasks and groups|Activities]] or to request the steward communicate with [[things|Things]] to to _perform_ and action (e.g. turn on a light) or _observe_ an event such as an instantaneous measurement (e.g. take a measurement of temperature), or request notification from a thing of an event occurring (e.g. movement detected).

More complicated clients, one which monitor updates from the steward looking for changing conditions, and reacting to them on behalf of the user by asking the steward to perform actions, are entirely possible. Technically speaking these are [intelligent agents](http://en.wikipedia.org/wiki/Intelligent_agent) working in a [multi-agent system](http://en.wikipedia.org/wiki/Multi-agent_system) with shared goals of making life more convenient for the user. We like to think that we're [[implementing magic|Implementing-Magic]].

##Example clients

There are a number of [example clients](https://github.com/TheThingSystem/steward/tree/master/clients/examples) available which illustrate how to use these two end points.

###"Hello Lightbulb"

A simple client to control all the lights in your house can be constructed fairly easily. Using node.js the following example will bring up a webserver on port 9999 which has two end points _/on_ and _/off_ which will turn all lighting devices associated with the steward on or off respectively.

    var http = require("http");
    var util = require("util");
    var url = require("url");
    var WebSocket = require('ws');
    
    function onRequest(request, response) {    
        var ws;
        
        console.log("Request recieved.");
        var pathname = url.parse(request.url).pathname;
        response.writeHead(200, {"Content-Type":"text/html"});
        
        ws = new WebSocket('wss://localhost:8888/manage');
        console.log("Created websocket.");    
        
        ws.onopen = function(event) {
            console.log("Opened websocket to steward.");
            if ( pathname == "/on") {
                var json = JSON.stringify({ path      :'/api/v1/actor/perform/device/lighting', 
                                            requestID :'1', 
                                            perform   :'on', 
                                            parameter :JSON.stringify({ brightness: 100, color: { model: 'rgb', rgb: { r: 255, g: 255, b: 255 }}}) });
                ws.send(json);    
                console.log( json );
            
            } else if ( pathname == "/off") {
                var json = JSON.stringify({ path      :'/api/v1/actor/perform/device/lighting', 
                                            requestID :'2', 
                                            perform   :'off', 
                                            parameter :'' });            
                ws.send(json);
                console.log( json );
            
            } else {
                response.write("<h2>Unrecognised request</h2>");
                ws.close(); 
                response.end();
            }
          };
    
         ws.onmessage = function(event) {
            console.log("Socket message: " + util.inspect(event.data));
            response.write( "<h2>Turning lightbulb '" + pathname +"'</h2>" + util.inspect(event.data, {depth: null}));
            ws.close(); 
            response.end();
    
        };
    
        ws.onclose = function(event) {
              console.log("Socket closed: " + util.inspect(event.wasClean));
    
        };
    
        ws.onerror = function(event) {
              console.log("Socket error: " + util.inspect(event, {depth: null}));
              try { 
                ws.close(); 
                console.log("Closed websocket.");
              } catch (ex) {}
        };
    
    }
    
    var server = http.createServer(onRequest).listen(9999);
    console.log("Server started on port 9999.");