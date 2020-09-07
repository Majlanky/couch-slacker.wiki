Couch Slacker integration tests are very simple. 
All methods of standard CrudRepository and all supported operations of query methods are tested with real CouchDB. In default configuration (given by test resources application.yml and pom.xml) **Docker is needed**. 

Maven starts the test [image](https://hub.docker.com/repository/docker/majlanky/couch-slacker-test-db) which is an image derived from the official [CouchDB image](https://hub.docker.com/_/couchdb) version 3.1. In couch-slacker-test-db, there are credential set to the following:
* username: admin
* password: password  

From the previous information, you can see everything is working automatically if Docker is installed on the local machine. On the other hand, there can be situation you do not have or do not want to Docker on your machine. Then you can use Docker on a different machine.

## Running tests with remote Docker
There are more ways how to accomplish the wanted goal. We describe the easiest one. 
1. In application.yml located in test resources, change the URL to be matching with the remote Docker machine.
2. Set DOCKER_HOST environment variable to the remote Docker machine IP
3. Run tests

If the previous method can not be used or failing, you can change the setting of docker-maven-plugin (documentation of the plugin is [here](https://dmp.fabric8.io/))
If you want to avoid Docker completely, you have to disable docker-maven-plugin (<skip>true</skip>), run uninitialized CouchDB somewhere, edit application.yml in test resources. Please notice, the integration tests initialize DB (creates _users, _replication, and test databases) so CouchDB must be really fresh.