#Client Applications

Building a simple client is easy.

## Monitoring the event stream



    var util = require("util");
    var WebSocket = require('ws');
    
    var ws = new WebSocket('wss://localhost:8888/console');
    console.log("Created websocket.");

    ws.onopen = function(event) {
    	console.log("Opened websocket to steward.");

    };
    
    ws.onmessage = function(event) {
    	var str = JSON.stringify(JSON.parse(event.data), null, 2);
    	console.log("Socket message: " + str);
    
    };
    
    ws.onclose = function(event) {
    	console.log("Socket closed: " + event.wasClean );

    };
    
    ws.onerror = function(event) {
    	console.log("Socket error: " + util.inspect(event, {depth: null}));
        try { 
    		ws.close (); 
    		console.log("Closed websocket.");
    	} catch (ex) {}
    };

##Figuring out what devices are available. 

If you want to control a single device rather than a class of devices-like all the lightbulbs- then you'll need the _deviceID_ of the device you want. You can do an actor list call to the steward to figure out what devices are available.

    var util = require("util");
    var WebSocket = require('ws');
    
    var ws = new WebSocket('wss://localhost:8888/manage');
    console.log("Created websocket.");
    
    ws.onopen = function(event) {
    	console.log("Opened websocket to steward.");
    	var json = JSON.stringify({ path:'/api/v1/actor/list', 
    		                        requestID :'1', 
    		                        options   :{ depth: 'all'  }  });
    	ws.send(json);
    };
    
    ws.onmessage = function(event) {
    	var str = JSON.stringify(JSON.parse(event.data), null, 2);
    	console.log("Socket message: " + str);
        ws.close();
    };
    
    ws.onclose = function(event) {
    	console.log("Socket closed: " + event.wasClean );
    };
    
    ws.onerror = function(event) {
    	console.log("Socket error: " + util.inspect(event, {depth: null}));
        try { 
    		ws.close (); 
    		console.log("Closed websocket.");
    	} catch (ex) {}
    };

if you wanted to manage the "Desk Lamp", the deviceID is '19'

* use 

      /api/v1/device/foo/deviceID

where _foo_ is 'list' or 'perform' or 'delete'

##Example Clients

Lets start off and build some simple example client applications.

###Javascript


###Perl


###iOS


##Implementing Magic

Magic clients applications are typically server side


##node.js

The steward itself is implemented in Javascript as a node.js application. If you intend your magic to 


##Other

So long as your language of choice