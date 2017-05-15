1. Register Hub: <br/>
> Route: http://0.0.0.0:000/hubs/register <br/>
> HTTP Verb: POST <br/>
> THIS CALL IS ONLY FOR THE HUB <br/>
> JSON req: {address: "xxx", hubCode: "xxx"} <br/>
> JSON res: {result: 0/1, error: "xxx"} <br/>

2. Hub Register Device: <br/>
> Route: http://0.0.0.0:000/devices/register <br/>
> HTTP Verb: POST <br/>
> THIS CALL IS ONLY FOR THE HUB <br/>
> JSON req: {deviceLink: "xxx", hubCode: "xxx", state: "xxx", type: "xxx"} <br/>
> JSON res: {result: 0/1, error: "xxx"} <br/>

3. Hub Polling: <br/>
> Route: http://0.0.0.0:000/hubs/checkUpdates <br/>
> HTTP Verb: POST <br/>
> THIS CALL IS ONLY FOR THE HUB <br/>
> JSON req: {hubCode: "xxx"} <br/>
> JSON res: {result: 0/1, error: "xxx", changes: {deviceLink, setting}} <br/>
