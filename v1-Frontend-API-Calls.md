### Users<br/>
1. Signup:
> Route: http://0.0.0.0:0000/users/signup/ <br/>
> HTTP Verb: POST <br/>
> JSON Req: {email:"xxx@xxx", password:"xxx", firstname:"xxx", lastname:"xxx"} <br/>
> JSON Res: {result: 0/1, error:"xxx", userToken:"xxx"} <br/>

2. Login:
> Route: http://0.0.0.0:0000/users/login/ <br/>
> HTTP Verb: POST <br/>
> JSON Req: {email:"xxx@xxx", password:"xxx"} <br/>
> JSON Res: {result: 0/1, error:"xxx", userToken: "xxx"} <br/>

3. Logout:
> Route: http://0.0.0.0:0000/users/logout <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token <br/>
> JSON req: {}<br/>
> JSON res: {result: 0/1, error:"xxx"}<br/>

4. Forgot password - send recovery email: <br/>
> Route: http://0.0.0.0:0000/users/forgot <br/>
> HTTP Verb: POST <br/>
> JSON req: {email: "xxx@xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

5. Reset password - use passwordResetToken to create new password: <br/>
> Route: http://0.0.0.0:0000/users/reset <br/>
> HTTP Verb: POST <br/>
> JSON req: {email: "xxx@xxx", newPassword: "xxx", passwordResetToken: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx", userToken: "xxx"}<br/>

6. Account - returns account info: <br/>
> Route: http://0.0.0.0:0000/users/account <br/>
> HTTP Verb: GET <br/>
> Authentication: Header x-access-token<br/>
> JSON res: {firstName: "xxx", lastName: "xxx", email: "xxx@xxx", hubs:[hub]}<r>

7. Update Account info: <br/>
> Route: http://0.0.0.0:0000/users/account/profile <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {firstName: "xxx", lastName: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx", userToken: "xxx"}<br/>

8. Update Password: <br/>
> Route: http://0.0.0.0:0000/users/account/password <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {oldPassword: "xxx", newPassword: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx", userToken: "xxx"}<br/>

9. Delete Account: <br/>
> Route: http://0.0.0.0:0000/users/account/delete <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

### Hubs<br/>
1. Add Hub:<br/>
> Route: http://0.0.0.0:0000/hubs/add <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubCode: "xxx", hubName: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

2. Delete Hub:<br/>
> Route: http://0.0.0.0:0000/hubs/delete <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

3. Get Hubs:<br/>
> Route: http://0.0.0.0:0000/hubs/ <br/>
> HTTP Verb: GET <br/>
> Authentication: Header x-access-token<br/>
> JSON res: {result: 0/1, error: "xxx", hubs: {hub}}<br/>

### Devices<br/>
1. Get Devices:<br/>
> Route: http://0.0.0.0:0000/devices/ <br/>
> HTTP Verb: GET <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx"} <br/>
> JSON res: {result: 0/1, error: "xxx", devices: {device}}<br/>

2. Get Specific Device:<br/>
> Route: http://0.0.0.0:0000/devices/deviceID <br/>
> HTTP Verb: GET <br/>
> Authentication: Header x-access-token<br/>
> JSON res: {result: 0/1, error: "xxx", device: {device}}<br/>

3. Search Nearby Devices:<br/>
> Route: http://0.0.0.0:0000/devices/nearby <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx", devices: {device}}<br/>

4. Add Device and get/store status:<br/>
> Route: http://0.0.0.0:0000/devices/add <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", deviceID: "xxx", deviceName: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

5. Update Device:<br/>
> Route: http://0.0.0.0:0000/devices/update <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", deviceID: "xxx", deviceSetting: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

6. Delete Device:<br/>
> Route: http://0.0.0.0:0000/devices/delete <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", deviceID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

### Groups<br/>
1. Add Group <br/>
> Route: http://0.0.0.0:000/groups/add <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", groupName: "xxx", groupType: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

2. Get all Groups on a Hub <br/>
> Route: http://0.0.0.0:000/groups/ <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx", groups: {group}}<br/>

3. Add Device to Group<br/>
> Route: http://0.0.0.0:000/groups/addDevice <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", groupID: "xxx", deviceID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

4. Get all Devices in a Group <br/>
> Route: http://0.0.0.0:000/groups/:groupID <br/>
> HTTP Verb: GET <br/>
> Authentication: Header x-access-token<br/>
> JSON res: {result: 0/1, error: "xxx", devices: {device}}<br/>

5. Remove Device from a Group <br/>
> Route: http://0.0.0.0:000/groups/removeDevice <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", groupID: "xxx", deviceID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

6. Delete Group <br/>
> Route: http://0.0.0.0:000/groups/delete <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", groupID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

### Automations<br/>
1. Add Automation<br/>
> Route: http://0.0.0.0:000/automations/add<br/>
> HTTP Verb: POST<br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", automationName: "xxx", devices: {device, setting}}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

2. Get all Automations on a Hub<br/>
> Route: http://0.0.0.0:000/automations/ <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx", automations: {automation}}<br/>

3. Add a Device and settings to an Automation<br/>
> Route: http://0.0.0.0:000/automations/addDevice <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", automationID: "xxx", deviceID: "xxx", setting: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

4. Get all Devices and settings in an Automation<br/>
> Route: http://0.0.0.0:000/automations/:automationID <br/>
> HTTP Verb: GET <br/>
> Authentication: Header x-access-token<br/>
> JSON res: {result: 0/1, error: "xxx", devices: {device, setting}}<br/>

5. Send Automation Device settings to Hub:<br/>
> Route: http://0.0.0.0:000/automations/send <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", automationID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

6. Remove a Device and its settings from an Automation<br/>
> Route: http://0.0.0.0:000/automations/removeDevice <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", automationID: "xxx", autoID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>

7. Delete an Automation from a Hub <br/>
> Route: http://0.0.0.0:000/automations/delete <br/>
> HTTP Verb: POST <br/>
> Authentication: Header x-access-token<br/>
> JSON req: {hubID: "xxx", automationID: "xxx"}<br/>
> JSON res: {result: 0/1, error: "xxx"}<br/>