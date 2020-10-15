Couch slacker supports @EntityScan as others Spring Data implementations. All classes with @Document annotations are than processed depending on configured schema operation.

### Entity scan ![](https://img.shields.io/badge/from%20version-v2.0.0-green)  
```java
@SpringBootApplication
@EnableCouchDbRepositories
@EntityScan
public class CouchSlackerDemoApplication {

	//omitted

}
```
### Schema operation ![](https://img.shields.io/badge/from%20version-v2.0.0-green)
What operation is done depends on configuration.
```yaml
couchdb:
  client:
    schema-operation: create
```
see [Configuration](https://github.com/Majlanky/couch-slacker/wiki/Configuration) for more details about configuration possibilities.