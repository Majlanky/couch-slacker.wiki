There are many ways how to get wanted information from CouchDB. The most fitting way how to query data in CouchDB is Mango which is handling the _find endpoint. Couch Slacker uses the Mango by default and translates method queries to Mango queries. It is working even with the approach of multi entities in one DB described [here](https://github.com/Majlanky/couch-slacker/wiki/CouchDB-layout-with-Couch-Slacker#more-entities-in-one-database-).

Despite the fact, Mango is incredible and very helpful, sometimes we want more. We can try (and should) provide indexes for our mango queries but even indexes have performance issues (for example described [here](https://github.com/apache/couchdb/discussions/3264)).

Couch Slacker provides one more way how to query your data and be careful, it can be as tricky as salutary.

## Quering via generic views ![](https://img.shields.io/badge/from%20version-v2.2.1-green)

Yes, you hear right, generic views. Things work very easily in this case. Every query is translated to a javascript map function and with it, a view is created enriched by _count reduce function. Emitting is done without value and the key is used only if a sort is requested. It provides an excellent way of how to count total documents matching the query and get the result as fast as possible. And yes there are dark sides 💀 .

You can use this way when your queries are repeated often and there are not many of the queries. It is absolutely not suitable for one-shot queries because every view must be calculated after creation (to be honest sometimes calculation of view and obtaining documents from it is faster than using Mango 🥵 )

To choose to query by views change the configuration value `couchdb.client.query-strategy` to `view` (check [configuration page](https://github.com/Majlanky/couch-slacker/wiki/Configuration))

## Quering via Mango ![](https://img.shields.io/badge/from%20version-v1.0.0-green)

As a complete listing let's mention the default strategy. The default strategy is the translation of query methods to Mango. In this case, only sorting indexes are created automatically. 

## Overriding default strategy ![](https://img.shields.io/badge/from%20version-v2.2.1-green)
In case, you want to run the whole app by one strategy but in one or a few queries you want to run the other strategy, there is the `Strategy` annotation. For example, let's assume that the default strategy is QueryStrategy.MANGO and we want to find X by something using a view. It is very easy, just watch:

```java
@Repository
public interface XRepository extends PagingAndSortingRepository<X, String> {

    @Strategy(QueryStrategy.VIEW)
    List<X> findBySomething(@Param("something") Something something);

}
```
