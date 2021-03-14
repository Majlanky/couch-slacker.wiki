![](https://img.shields.io/badge/from%20version-v2.3.0-green)

From 2.3.0 version there is the possibility to override a name of a database from a configuration and what more, there is the possibility to use more contexts. Let's say you want to create a multitenancy database for more e-shops. A solution like this needs to save the same entities to different databases.

## Overriding of a database name from the configuration ![](https://img.shields.io/badge/from%20version-v2.3.0-green)
Couch slacker uses one context by default. The context is named *default*. Consider the mapping class like the following one:
```java
@Document("defaultDb")
public class Document {
    //omitted
}
```
With the source code as the one above all instances of the Document class are stored to the *defaultDb* database. Now we want to run an instance of our application but use a different database for Document class. Extend the configuration as the following example:
```yaml
couchdb:
  client:
    mapping:
      default: #name of context
        - entityClass: "com.domain.Document" #fully qualified name of the entity class
          database: "overridingDatabase"
```
With the configuration, all Document class instances are stored in *overridingDatabase*.

## Using a contextual database name ![](https://img.shields.io/badge/from%20version-v2.3.0-green)

**Schema processing is triggered for all contexts!**

In case the application should process the same entity in more contexts we can declare all contexts in the configuration (or create context during runtime as you can see later). Repository look as usual:
```java
class DocumentRepository extends CrudRepository<Document, String> {

}
```
the same for the entity class:
```java
@Document("defaultDb")
public class Document {
    //omitted
}
```
but this time with the configuration with more contexts:
```yaml
couchdb:
  client:
    mapping: 
      context1:
        - entityClass: "com.groocraft.couchdb.slacker.test.integration.TestDocument"
          database: "contextualDb1"
      context2:
        - entityClass: "com.groocraft.couchdb.slacker.test.integration.TestDocument"
          database: "contextualDb2"
      context3:
        - entityClass: "com.groocraft.couchdb.slacker.test.integration.TestDocument"
          database: "contextualDb3"
```
Now you can use CouchDbContext to switch contexts:
```java
@Service
class DocumentService{

   @Autowired
   DocumentRepository repository;

   @Autowired
   CouchDbContext context;

   public save(String contextName, Document document){
      context.doIn(contextName, () -> {
            repository.save(document);
      });
   }

}
```

### Context created in runtime ![](https://img.shields.io/badge/from%20version-v2.3.0-green)

If you want to declare contexts during runtime (for example from a database) you can add context or context extension to CouchDbContext. There is one thing to keep in mind:
> Couch Slacker creates schemas for all entities during startup. If you create a new context, the schema must be created manually if not exists.

The example of complete addition of new context:
```java
@Service
class DocumentService{

   @Autowired
   CouchDBSchemaProcessor schemaProcessor;

   @Autowired
   CouchDbContext context;

   public addContext(String contextName, Class<?> entityClass, String contextualDbName){
      DocumentDescriptor descriptor = new DocumentDesciptor(entityClass, contextualDbName);
      schemaProcessor.processSchema(Arrays.asList(context.add(contextName, descriptor)), SchemaOperation.CREATE);
   }

}
```
In the case of schema-processing be careful what operation you use. If you going to use DROP operation and view-accessed entities, the call of *processSchema* method must be done for all of them (the parameter is a list) at once. It is because more calls cause dropping the database everytime, hence losing views of the previous entities.