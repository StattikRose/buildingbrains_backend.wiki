### User
Used to represent a single user
```
namespace buildingbrains_backend/models/User

Schema:
  _id: String,
  firstName: String,
  lastName: String,
  email: String, unique,
  password: String,
  passwordResetToken: String,
  passwordResetExpires: Date,

```

### Hub
Used to represent a single hub
```
namespace buildingbrains_backend/models/Hub

Schema:
  _id: String,
  name: String,
  hubCode: String, unique,
  address: String,
  users: [User],
  devices: [Device],
  groups: [Group],
  automations: [Automation]

```

### Device
Used to represent a single device
```
namespace buildingbrains_backend/models/Device

Schema:
  _id: String,
  name: String,
  link: String,unique,(ex: http://demo.openhab.org:8080/rest/items/Light_C_Staircase)
  hub: Hub,
  state: String,
  type: String,
  category: String,
  groups: [Group],
  params: [String],
  registered: Boolean

```

### Group
Used to represent a single group of devices
```
namespace buildingbrains_backend/models/Group

Schema:
  _id: String,
  name: String,
  devices: [Device],
  hub: String,
  type: String

```

### Automation
Used to represent a single automation
```
namespace buildingbrains_backend/models/Automation

Schema:
  _id: String,
  name: String,
  automations: [{
    device: Device,
    settings: Object
  }]

```