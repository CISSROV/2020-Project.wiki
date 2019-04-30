## Notes
Welp  
Many packages do not work.
Right now Autobahn with Twisted is used, and it works so far.  
[Example server code](https://github.com/crossbario/autobahn-python/blob/master/examples/twisted/websocket/echo/server.py)  
[Autobahn Docs](https://autobahn.readthedocs.io/en/latest/)  

## Client Side
Example Code:
    ws = new WebSocket('ws://localhost:5005')
    ws.onmessage = function (event) {
        console.log(event.data)
    }

## TODO
Address right now uses localhost, this must somehow be replaced!