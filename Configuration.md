There are only a few configurations. Let go one by one.

*Full configuration example*
```yaml
couchdb:
  client:
    url: http://localhost:5984/
    username: admin
    password: password
    bulk-max-size: 10000
    find-execution-stats: true
    schema-operation: validation
    default-shards: 8
    default-replicas: 3
    default-partitioned: false
```
### url ![](https://img.shields.io/badge/from%20version-v1.0.0-green)  
The URL must be configured, there is not default value. URL must contain IP/domain and port number. The scheme is not mandatory, HTTP is used when not configured.
### username ![](https://img.shields.io/badge/from%20version-v1.0.0-green)  
The username must be configured and must not be empty.
### password ![](https://img.shields.io/badge/from%20version-v1.0.0-green)  
The password must be configured and must not be empty.
### bulk-max-size ![](https://img.shields.io/badge/from%20version-v2.0.0-green)  
The bulk-max-size is not mandatory and it has a default value set to 10000. This configuration affects the max number of processed documents in all bulk operations. Read [this](https://guide.couchdb.org/draft/performance.html) to find out you how to obtain proper value. If pagination is used or a query method is limited, both overrides this size. 
### find-execution-stats ![](https://img.shields.io/badge/from%20version-v2.0.0-green)  
If you are tuning your application, or need to watch the application performance, you can turn on the logging of execution stats. Execution stats are part of every [_find](https://docs.couchdb.org/en/stable/api/database/find.html) response.
### schema-operation ![](https://img.shields.io/badge/from%20version-v2.0.0-green)
This configuration tells Couch Slacker what to do at the beginning of the application. Couch Slacker scans for all document mapping classes. Scanning is based on Document annotation. All annotated classes are used as a source of database names. Databases than can be processing by one of the following operations:
* validate - validates if all obtained databases exist. The application ends if not.
* create - creates all not existing databases.
* drop - **deletes** and creates all databases. Can be very dangerous.
* none - no operation is done
The default value is *validate*.
This feature is linked to @EntityScan. **Only classes annotated by @Document and found by entity scan are processed**.
### default-shards ![](https://img.shields.io/badge/from%20version-v2.0.0-green)
If Couch Slacker creates database, it is done with this number of shards.
### default-replicas ![](https://img.shields.io/badge/from%20version-v2.0.0-green)
If Couch Slacker creates database, it is done with this number of replicas.
### default-partitioned ![](https://img.shields.io/badge/from%20version-v2.0.0-green)
If Couch Slacker creates database, the database is or is not partitioned depending of this value.