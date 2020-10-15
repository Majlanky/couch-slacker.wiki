The CouchDB layout is pretty simple and free. There are databases, views, and documents floating in it. There are many ways how to manage documents in CouchDB. We can have more types of documents in the database which is a nice alternative for RDBMSs databases and tables. We can omit tables and simply store more entities in one database. To ease access to documents in the system like this CouchDB provides views. 
Couch Slacker was not supporting more entities in one database until version 2.1.0. In the 2.1.0 version, we implemented a new solution supporting work with the paradigm easily even from Spring Data.

## Entity per database ![](https://img.shields.io/badge/from%20version-v1.0.0-green)
This approach to entity management is pretty simple. There is one database for each entity. For example, if there is a request to store animals, databases like dogs, cats, birds and etc. must exist. Mapping is pretty easy in this case
```java
@Document("dogs")
public class Dog{
    //omitted
}

@Document("cats")
public class Cat{
    //omitted
}
@Document("birds")
public class Bird{
    //omitted
}
```

## More entities in one database ![](https://img.shields.io/badge/from%20version-v2.1.0-green)
Like the previous example, we want to store animals but in one database this time. The database is named animals. In this case, Couch Slacker assumes that every entity has some kind of compound key made from _id field and another "type" field and there is a view using the field as mapping condition. In our example, the "type" field can have values like:
* dog
* cat
* bird
* ...

Example of data as table   
| _id | _rev | type | name | dog_attribute | cat_attribute | bird_attribute |   
|---|---|---|---|---|---|---|
|some_id|some_revision|dog|max|some_data|||
|some_id|some_revision|cat|garfield||some_data||
|some_id|some_revision|dog|tweety|||some_data|

Example of views (views are expected in design document called byType by default but there is a way how to change it)
```javascript
//view named dog
function(doc){
   if(doc.type == "dog"){
     emit(doc._id, doc);
   }
}

//view named cat
function(doc){
   if(doc.type == "cat"){
     emit(doc._id, doc);
   }
}

//view named bird
function(doc){
   if(doc.type == "bird"){
     emit(doc._id, doc);
   }
}
```
Minimalist mapping of the entities looks a little bit differently
```java
@Document("animal", accessByView = true)
public class Dog{
    //omitted, there must type field is needed in mapping
}

@Document("animal", accessByView = true)
public class Cat{
    //omitted, no type field is needed in mapping
}
@Document("animal", accessByView = true)
public class Bird{
    //omitted, no type field is needed in mapping
}
```
Detail information of capabilities of Document annotation can be found in Javadoc but for consistent information
* database attribute is the same as value attribute and stands for the name of the database 
* design is the name of design in which views are stored
* view is the name of view used for reading and deleting of entities
* type is a value of the "type" field, is used during saving entities
* typeField is the name of document attribute used in a compound key
* accessByView turns on/off document processing by view and type
There is a way how to change all the previously mentioned attributes.
```java
@Document(database = "animal", design = "typed", view = "bird", typeField = "species", type = "bird")
public class Bird{
    //omitted, no type field is needed in mapping
}
```
With mappings like the previous one Couch Slacker using view under _design/typed/bird and data looks like this:
| _id | _rev | species | name | dog_attribute | cat_attribute | bird_attribute |   
|---|---|---|---|---|---|---|
|some_id|some_revision|dog|max|some_data|||
|some_id|some_revision|cat|garfield||some_data||
|some_id|some_revision|dog|tweety|||some_data|

As you may notice Document annotation processing has a default behavior that can be changed. The default processing behaves by the following rules:
* if any of design, view, typeField, or type attributes are changed, the document is considered as accessByView = true (despite the fact the default value is false)
* view and type has the default value as empty String but during processing lower-cased name of the class is used if the attribute of the annotation is not changed
* default value for design is *byType*
* default value for typeField is *type*

**If [schema processing](https://github.com/Majlanky/couch-slacker/wiki/EntityScan-and-Schema-Operation) is set to drop or create, design document with views are dropped and created too**
