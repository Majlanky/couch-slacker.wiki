![](https://img.shields.io/badge/from%20version-v1.1.0-green)
 
One of the important parts of Spring Data is the pagination feature. Couch Slacker is using [_find](https://docs.couchdb.org/en/stable/api/database/find.html) to execute Mango queries under the hood of query methods. As you can see, part of the _find request is *limit* which has default values, it means a limit is always present. So what if the executed query should return more documents, than the limit. Let`s talk about the Couch Slacker solution.

## Configuration
TODO
## Query methods with Page
## Query methods with Slice