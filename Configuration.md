There are only a few configurations. Let go one by one.

*Full configuration example*
```yaml
couchdb:
  client:
    url: http://localhost:5984/
    username: admin
    password: password
    bulk-max-size: 10000
    find-execution-stats: false
```
### url ![](https://img.shields.io/badge/from%20version-v1.0.0-red)  
The URL must be configured, there is not default value. URL must contain IP/domain and port number. The scheme is not mandatory, HTTP is used when not configured.
### username ![](https://img.shields.io/badge/from%20version-v1.0.0-red)  
The username must be configured and must not be empty.
### password ![](https://img.shields.io/badge/from%20version-v1.0.0-red)  
The password must be configured and must not be empty.
### bulk-max-size ![](https://img.shields.io/badge/from%20version-v1.1.0-red)  
The bulk-max-size is not mandatory and it has a default value set to 1000. This configuration affects the max number of processed documents in all bulk operations. Read [this](https://guide.couchdb.org/draft/performance.html) to find out you how to obtain proper value. If pagination is used or a query method is limited, both overrides this size. 
### find-execution-stats ![](https://img.shields.io/badge/from%20version-v1.1.0-red)  
If you are tuning your application, or need to watch the application performance, you can turn on the logging of execution stats. Execution stats are part of every [_find](https://docs.couchdb.org/en/stable/api/database/find.html) response.