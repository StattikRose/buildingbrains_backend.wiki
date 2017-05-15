# Deployment <br/>
In terms of deployment, we use Amazon Web Services (AWS) and Amazon Elastic Compute Cloud (EC2) as our cloud server host.  We use EC2 to host the server which will run our frontend, backend and database. <br/>

### Part 1: Deploy MEAN app
> 1. Create key pair <br/>
>> Create a key pair to access EC2 instance in AWS (the private key is a .pem file). <br/>
> 2. Use Bitnami MEAN image <br/>
>> The  Bitnami MEAN image is a pre-configured image for quickly deploying software and operating system. The MEAN image has node and mongoDB pre-installed on it. Find the MEAN image by searching in the AWS market place.<br/>
> 3. Deploy EC2 instance </br>
>> Click continue button on the MEAN page to deploy an instance. Select a key pair created before. <br/>
EC2 instance type: t2.micro <br/>
Region: Oregon <br/>
> 4. Connect to EC2 instance <br/>
>>After the instance is running, save the application password in ‘Get system log’.<br/>
>>Get the Public DNS in the instance panel. <br/>
>>Enter the key and Public DNS to connect to the instance. <br/>
>> example: ssh -i key.pem ubuntu@ec2-52-36-226-213.us-west-2.compute.amazonaws.com <br/>
> 5. Pull the code <br/>
>> In the Apps folder, pull the frontend and backend server from git repo. <br/>
> 6. Set security access <br/>
> In Security Groups, edit Inbound port for the group. <br/>
> Frontend listen: 3000 <br/>
> Frontend to Backend: 4000 <br/>
> Mongodb: 27017 <br/>

### Part 2:  Utilizing MongoDB
> 1. Connect to EC2 instance <br/>
> 2. Use the application password to login MongoDB <br/>
>> sudo mongo admin --username root --password {application password} <br/>
> 3. Create admin <br/>
>> show dbs <br/>
>> use admin <br/>
>> db.createUser({user:”usename”, pwd:”password”, roles:[“root”]}) <br/>
> 4. Enable access<br/>
>> First open port 27017 in the security group
>> In mongodb.conf, set bind_ip = 0.0.0.0 <br/>
>> Restart mongo, in stack folder enter <br/>
>> sudo bash ctlsript.sh restart mongodb <br/>
>5. Create user <br/>
>> login to mongo using admin <br/>
>> mongo {EC2 domain}/admin -u {username} -p{password} <br/>
>> vi into mongodb.conf, set noauth = true <br/>
>> restart mongodb again and revert the authentication mechanism <br/><br/>
>> use admin<br/>
>> var schema = db.system.version.findOne({“_id”:”authSchema”}) <br/>
>> schema.currentVersion = 3 <br/>
>> db.system.version.save(schema) <br/><br/>

>>go to our database <br/>
>> use buildingbrain <br/>
>> db.createUser({user:”newname”, ”pwd”:”newpassword”, roles:[{“role”:”readWrite”,”db”:”buildingbrain”}]}) <br/><br/>
>>vi into mongodb.conf, comment out: noauth = true, set: auth = true <br/>

### Part 3: Deployment on EC2
> ssh into the instance <br/>
>> Go to building_frontend file, vim into Standalone_Homepage/src/Auth.js and change the api.url to the currrent server address.<br/><br/>
>> Go to building_backend file, vim into .env.example and change <br/>
>> MONGODB_URI=mongodb://{username}:{password}@{address id}:{port}/buildingbrain <br/>
>> MONGOLAB_URI=mongodb://{username}:{password}@{address id}:{port}/buildingbrain <br/>

> Be sure to use sudo for all the command, and kill all the processes that run on port 3000, 4000 <br/>
> To run the backend or frontend in the background, you can add "&" on the end of the command. <br/>
> example: sudo node server.js & <br/>
> example: sudo npm start & <br/>
> Also, you can ssh to new terminal and run the frontend and backend on different terminals.
