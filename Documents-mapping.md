Every Spring Data has its own way how to map document/entity structure into POJO classes. The same applies if we talk about the ID attribute. It is a little bit sad we do not have a unified way how to do it (maybe it is something we can look for). 

### Mapping of Mandatory Attributes

CouchDB documents have ID and revision for every document and its names are set to the stone (_id and _rev). Both are mandatory part of mapping. Because CouchDB documents are basically JSON, we are using [Jackson](https://github.com/FasterXML/jackson) annotations. The following is a basic POJO for a document without any data.
```java
public class Document {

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

### Database of Document
Every document must be stored in a database. Couch Slacker uses POJO class name as the database name (in fact uses lowered-cased name). If you need to use another database for the document, use Database annotation for POJO class.

### ID generation ![](https://img.shields.io/badge/from%20version-v1.1.0-red)  
//TODO
