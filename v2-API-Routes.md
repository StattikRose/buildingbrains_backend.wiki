# Oauth2 Server Routes
## Client Routes
Register a new Client
```
POST /api/clients
Authentication: Basic
JSON req: {name: String, id: String, secret: String, _id: String}
200 res: {message: 'Client added!', object: Client}
400 res: {message: error}
```
Retrieve list of clients
```
GET /api/clients
Authentication: Basic
200 res: {message: 'Clients Retrieved', objects: Clients}
400 res: {message: error}
```
# Functionality Routes
## User Routes
Create a new user.
```
POST /api/users
Authentication: None
JSON req: {email: String, password: String, firstName: String, lastName: String}
200 res: {message: 'New user created!', object: User}
400 res: {message: error}
```
Retrieve list of all users.
```
GET /api/users
Authentication: Basic
200 res: {message: 'Users Retrieved', objects: Users}
400 res: {message: error}
```
Retrieve a single users information.
```
GET /api/users/account
Authentication: Basic
200 res: {message: 'User Retrieved', objects: Users}
400 res: {message: error}
```
Update a single users information, only use fields you want to change.
```
PUT /api/users/account
Authentication: Basic
JSON req: {oldPassword: String, newPassword: String, firstName: String, lastName: String}
200 res: {message: 'Account updated', objects: Users}
400 res: {message: error}
```
Delete a user account.
```
DELETE /api/users/account
Authentication: Basic
JSON req: {}
200 res: {message: 'User removed!'}
400 res: {message: error}
```
Receive an email with a temporary password.
```
PUT api/users/account/forgot
Authentication: None
JSON req: {email: String}
200 res: {message: 'Email sent'}
400 res: {message: error}
```
## Hub Routes
Hub call to server to register.
```
POST /api/hubs
Authentication: None
JSON req: {hubCode: String}
200 res: {message: 'Hub added!', object: Hub}
400 res: {message: error}
```
Retrieve list of user's hubs.
```
GET /api/hubs
Authentication: Basic
200 res: {message: 'Hubs retrieved', objects: Hubs}
400 res: {message: error}
```
Link a Hub and a User.
```
PUT /api/hubs
Authentication: Basic
JSON req: {hubCode: String, hubName: String}
200 res: {message: 'Hub added to User', object: Hub}
400 res: {message: error}
```
Retrieve Hub information.
```
GET /api/hubs/:hubID
Authentication: Basic
200 res: {message:'Hub retrieved', object: Hub}
400 res: {message: error}
```
Unlink a Hub and a User.
```
DELETE /api/hubs/:hubID
Authentication: Basic
JSON req: {}
200 res: {message:'Hub Deleted'}
400 res: {message: error}
```
## Device Routes
Hub call to server to register a new device.
```
POST /api/devices
Authentication: None
JSON req: {deviceLink: String, hubCode: String, state: String, type: String}
200 res: {message:'Device registered', object: Device}
400 res: {message: error}
```
Claim a device so it can be used.
```
PUT /api/devices
Authentication: Basic
JSON req: {hubID: String, deviceID: String, deviceName: String}
200 res: {message: 'Device added to hub', object: Device}
400 res: {message: error}
```
Retrieve list of unclaimed devices on the hub.
```
GET /api/devices/unclaimed/:hubID
Authentication: Basic
200 res: {message:'Unclaimed devices retrieved', objects: Devices}
400 res: {message: error}
```
Retrieve list of claimed devices on the hub.
```
GET /api/devices/:hubID
Authentication: Basic
200 res: {message:'Claimed devices retrieved', objects: Devices}
400 res: {message: error}
```
Retrieve device information.
```
GET /api/devices/:deviceID
Authentication: Basic
200 res: {message:'Device retrieved', object: Device}
400 res: {message: error}
```
Change the state of the device.
```
PUT /api/devices/:deviceID
Authentication: Basic
JSON req: {setting: String}
200 res: {message:'Update sent', object: Device}
400 res: {message: error}
```
Unclaim a device.
```
DELETE /api/devices/:deviceID
Authentication: Basic
JSON req: {hubID: String}
200 res: {message:'Device removed'}
400 res: {message: error}
```
## Group Routes
Create a new Group.
```
POST /api/groups/:hubID
Authentication: Basic
JSON req: {groupName: String, groupType: String}
200 res: {message:'Group Created', object: Group}
400 res: {message: error}
```
Retrieve list of all groups on a hub.
```
GET /api/groups/:hubID
Authentication: Basic
200 res: {message: 'Group Retrieved', objects: Groups}
400 res: {message: error}
```
Delete a Group from a Hub.
```
DELETE /api/groups/:hubID
Authentication: Basic
JSON req: {groupID: String}
200 res: {message:'Group Removed', object: Hub}
400 res: {message: error}
```
Retrieve Group Information.
```
GET /api/groups/:groupID
Authentication: Basic
200 res: {message: 'Group retrieved', object: Group}
400 res: {message: error}
```
Add a device to a group.
```
PUT /api/groups/:groupID
Authentication: Basic
JSON req: {deviceID: String}
200 res: {message:'Device Added', object: Group}
400 res: {message: error}
```
Delete a device from a group.
```
DELETE /api/groups/:groupID
Authentication: Basic
JSON req: {deviceID: String}
200 res: {message:'Device Removed', object: Group}
400 res: {message: error}
```
## Automation Routes
Create a new Automation.
```
POST /api/automations/:hubID
Authentication: Basic
JSON req: {automationName: String, devices: {Device, setting: String}}
200 res: {message:'Automation Created', object: Automation}
400 res: {message: error}
```
Retrieve list of automations on a hub.
```
GET /api/automations/:hubID
Authentication: Basic
200 res: {message: 'Retrieved Automations', objects: Automations}
400 res: {message: error}
```
Delete an Automation from a Hub.
```
DELETE /api/automations/:hubID
Authentication: Basic
JSON req: {automationID: String}
200 res: {message:'Automation Deleted', object: Hub}
400 res: {message: error}
```
Retrieve an automations information.
```
GET /api/automations/:automationID
Authentication: Basic
200 res: {message: 'Retrieved Automation', objects: Automation}
400 res: {message: error}
```
Add a device and its setting to an automation.
```
PUT /api/automations/:automationID
Authentication: Basic
JSON req: {deviceID: String, setting: String}
200 res: {message:'Device Added', object: Automation}
400 res: {message: error}
```
Remove a device and its setting from an automation.
```
DELETE /api/automations/:automationID
Authentication: Basic
JSON req: {deviceID: String}
200 res: {message: 'Device Removed', object: Automation}
400 res: {message: error}
```
Change the state of the devices in the automation.
```
GET /api/automations/:automationID/send
Authentication: Basic
200 res: {message: 'Automation updates sent', object: Automation}
400 res: {message: error}
```
## Update Routes
Hub call to server to retrieve pending updates.
```
GET api/updates/:hubCode
Authentication: None
200 res: {message: 'Retrieved updates', updates: Updates}
400 res: {message: error}
```