![](https://img.shields.io/badge/from%20version-v2.3.0-green)

The feature of initialization was added to ease the startup of an application. Because CouchDB must be initialized after a setup and before it can be used by the application it is a good way how not to complicate the whole solution. Let's talk about the provided functionality for the best understanding of what purpose Couch Slacker covers.

The functionality is configured by the following item:
```yaml
couchdb:
  client:
    initialization-strategy: ?
```
The possible values are:
* none
* single
* cluster

## none ![](https://img.shields.io/badge/from%20version-v2.3.0-green)
This strategy does no initialization. It is useful when you have everything set and running and the application just use the CouchDB (cluster).

## single ![](https://img.shields.io/badge/from%20version-v2.3.0-green)
This strategy initializes the connected CouchDB as a single node. It means *_users*, *_replicator*, *_global_changes* databases are created.

## cluser ![](https://img.shields.io/badge/from%20version-v2.3.0-green)
Probably most bold strategy but why not try something special. The feature has many limitations so read the following carefully please. Let's say we want to initialize a CouchDB cluster. Then we can use the strategy with an additional configuration:
```yaml
couchdb:
  client:
    initialization-strategy: cluster
    cluster:
      coordinator: true
      nodes:
        - couchdb-0.docker.com:5984
        - couchdb-1.docker.com:5984
        - couchdb-2.docker.com:5984
```
Notice the *coordinator* item. If the value is set to true, Couch Slacker uses the connected CouchDB as coordinator of the cluster initialization. 
The *nodes* item can contain all nodes of the cluster including the one connected to the Couch Slacker application, but then the node name of the connected CouchDB must match the alias of the node. This is because Couch Slacker must not add the connected CouchDB node to the cluster. If you want to avoid this not-so-much nice approach, list only the other nodes of the cluster. If the coordinator item is set to false (that is the default value), nodes are ignored. It can be used when you want to use the same configuration with a little override for the coordinating node.