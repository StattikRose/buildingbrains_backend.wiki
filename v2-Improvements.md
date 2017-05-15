Since we started this project we have learned so much that looking back on some of our decisions we have decided that there was a better way to do something. But since we have a time constraint we have decided to leave our code as is. I was able to find some time and implemented as much as I could before handing off this project. This is a list of things that should be fixed in future versions.

## Fix RESTful Endpoints to actually be RESTful - Complete
See wiki for new routes/requests/responses

## Fix responses to match standard - Complete
### v1 Response Format:
`res: {result: 0/1, error: "xxx"}`

### v2 Format:
`200 res: {message: "xxx", object: {object}}`<br/>
`400 res: {message: "xxx"}`

## Fix Cors
Currently cors allows all access, this should be fixed to only allow access from the port that the front end server is running on.

## Alexa
Upon further inspection we found that Alexa requires an oauth2 server to function. We did not build the existing backend server on oauth2. We found that it would most likely take about a month to refactor the whole application to use oauth2 instead of simple jwt and create a basic Alexa home skill.

## Fix Oauth2 Implementation
Currently there are issues with the v2 oauth implementation. This happens when you try to register a new client with the server. I believe Codes are not generating properly.

## Important Note - v2 75% complete
I have refactored the server and it not includes an oauth2 implementation. This implementation is currently broken and I ran out of time to fix it. I have transferred and improved all of the api calls from v1 to v2 but was unable to test the as much as I would have liked before having to hand off the project. 

I would advise creating a testing suite based on the suite from v1 as well as manually testing the functions.
