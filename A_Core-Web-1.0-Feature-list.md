## Topology:
* MVC, (Model, View, Controller)
* Mysql VM (local network access only, information exchange mediated by API on separate system)
* API VM (Node.JS, Exposed to the Internet, Mediates information exchange between MySQL DB and clients)
* Web Client (React.JS The end user intractable website that makes requests to the API for information) 

### Model: (Local network only virtual machine)
* System: MySQL
* Databases: A_Core_Language, Useraccounts
* DB table: Dictionary and Alphabet
* Dictionary contains: A_Core word, English word, definition, part of speech
* Alphabet contains: A_Core letter, Romanization, phoneme, link to phoneme wiki
* User Accounts: Username, Hashed password


### Controller: (Network exposed Virtual Machine)
System: Node.JS 
* allows management login
* login allows crud operations on dicitonary and alphabet
* will send data between the mysql database and client through json files
* Without Login, Can only view and search alphabet
* Login crud handling:
    * in the request sent to the api, Username, hashed password, and any info regarding crud operations
    * all should be packaged in a json and sent to the API to handle the interactions with the sql server
* Without Login:
    * client will send a request (post, get, etc) to the api and the api will send back a json object containing the requested information.



### View: (Client rendered Webpage)
System: React.JS
* w3.css for first implementation
* client facing features:
    * list entire table of dictionary words
    * table is editable
    * table can be backed up (by logged in user)
    * items can be individually edited, deleted, or added
    * items can be bulk added or deleted.
    * login Will save a cookie of hashed credentials. This will be sent with every request to the api to compare against credentials and user permissions.

