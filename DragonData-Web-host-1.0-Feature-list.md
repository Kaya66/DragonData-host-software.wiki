## Topology:
* MVC, (Model, View, Controller)
* Mysql VM (local network access only, information exchange mediated by API on separate system)
* API VM (Node.JS, Exposed to the Internet, Mediates information exchange between MySQL DB and clients)
* Web Client (React.JS The end user intractable website that makes requests to the API for information) 

### Model: (Local network only virtual machine)
* System: MySQL
* Databases: WebData, Useraccounts
* WebData table: TBA
* User Accounts: Username, Hashed password


### Controller: (Network exposed Virtual Machine)
System: Node.JS 
* Allows management login
* Login allows crud operations on dicitonary and alphabet
* Will send data between the mysql database and client through json files
* Without Login, Can only view and search alphabet
* Login crud handling:
    * In the request sent to the api, Username, hashed password, and any info regarding crud operations
    * All should be packaged in a json and sent to the API to handle the interactions with the sql server
* Without Login:
    * Client will send a request (post, get, etc) to the api and the api will send back a json object containing the requested information.



### View: (Client rendered Webpage)
System: React.JS, svelte? 
* w3.css for first implementation
* Client facing features:
    * List entire table of dictionary words
    * Table is editable
    * Table can be backed up (by logged in user)
    * Items can be individually edited, deleted, or added
    * Items can be bulk added or deleted.
    * Login Will save a cookie of hashed credentials. This will be sent with every request to the api to compare against credentials and user permissions.

