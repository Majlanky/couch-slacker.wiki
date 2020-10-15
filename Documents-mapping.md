Every Spring Data has its own way how to map document/entity structure into POJO classes. The same applies if we talk about the ID attribute. It is a little bit sad we do not have a unified way how to do it (maybe it is something we can look for). 

### Mapping of Mandatory Attributes ![](https://img.shields.io/badge/from%20version-v1.0.0-orange) ![](https://img.shields.io/badge/changed%20in%20version-v2.0.0-green)
Changes in version 2.0.0:
* Document renamed to DocumentBase

CouchDB documents have ID and revision for every document and its names are set to the stone (_id and _rev). Both are a mandatory part of mapping. Because CouchDB documents are basically JSON, we are using [Jackson](https://github.com/FasterXML/jackson) annotations. The following is a basic POJO for a document without any data.
```java
public class DocumentBase {

    @JsonProperty("_id")
    @JsonInclude(Include.NON_NULL)
    private String id;

    @JsonProperty("_rev")
    @JsonInclude(Include.NON_NULL)
    private String revision;

    //omitted
}
```
Simple as that. To ease the definition of POJO classes, the Document class is part of Couch Slacker (as you may notice in README).

### Database of Document ![](https://img.shields.io/badge/from%20version-v1.0.0-orange)  ![](https://img.shields.io/badge/changed%20in%20version-v2.0.0-green)
Changes in version 2.0.0:
* Database renamed to Document
 
Every document must be stored in a database. Couch Slacker uses POJO class name as the database name (in fact uses lowered-cased name). If you need to use another database for the document, use Database annotation for POJO class.   
*Example*
```java
@Document("anotherDB")
public class Document {
    //omitted
}
```
**If you want to use more entities in one database read [this chapter](https://github.com/Majlanky/couch-slacker/wiki/CouchDB-layout-with-Couch-Slacker#more-entities-in-one-database-)**

### ID generation ![](https://img.shields.io/badge/from%20version-v2.0.0-green)  
Despite the fact, CouchDB is able to generate an ID for a document there a recommendation for not using it. It is the reason why Couch Slacker uses UUID.randomUUID for obtaining a unique ID for new documents by default. If your application needs another way how to generate an ID for new documents, CustomIDGeneration annotation and implement IdGenerator interface. The implementation of IdGenerator must be provided as a bean.
```java
@CustomIdGeneration(CustomIdGenerator.class)
public class Document {
    //omitted
}
```
```java
public class CustomIdGenerator implements IdGenerator<Document> {

    private final AtomicInteger counter = new AtomicInteger(0);

    @Override
    public @NotNull String generate(@NotNull Document document) {
        return //omitted
    }

    @Override
    public @NotNull Class<Document> getEntityClass() {
        return Document.class;
    }
}
```
the last step to make the custom ID generation work (in the context of the previous code) we need to extends the configuration
```java
@Configuration
class AppConfig extends CouchSlackerConfiguration{

    @Bean
    public CustomIdGenerator customIdGenerator(){
        return new CustomIdGenerator();
    }

}
```
