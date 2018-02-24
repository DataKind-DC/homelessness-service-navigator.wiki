Technology Choices

![Server drawing](https://github.com/DataKind-DC/homelessness-service-navigator/blob/master/docs/server_sketch.jpg)

Much of this is motivated on the idea of decoupling different parts of the application so that if something changes, other pieces are not effected. 

We are running our own server.  The reasons for that are 3 fold:

1)  Theresa suggested that in the future we will have users and that these users often use public (example: libary) computers.    
2)  It protects us from changes in the Data Portal API.  At some point, you will update the schema to respect HSDS and I don't know what API will be eventually exposed.   We can have our server start from using the current data portal to populate data in a local database that's convenient for the client to use--then if the city updates it's api, we can update the server code that pulls from the city's portal, but the client doesn't have to care. 
3)  It allows us not to hit the DC Data Portal too often

We have a Postgres database that stores the data we retrieve the portal based on a schema that should allow for fast and convenient access from the client

We have a REST API (using JSON for serialization) to transfer data from the server to the client (implemented in ReactJS).

This collection of technologies, is relatively common, but the combination may involve a learning curve.  Also, it will be nice in the future to make setup easy, so we are trying to containerize the whole server using Docker.   So with a single installation and a couple of commands someone should be able to get this running to develop (or demo locally) on Windows, MAC, or Linux.   

We have pieces of all of this in place at this point. 