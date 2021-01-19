There are many ways how to get wanted information from CouchDB. The most fitting way how to query data in CouchDB is Mango which is handling the _find endpoint. Couch Slacker uses the Mango by default and translates method queries to Mango queries. It is working even with the approach of multi entities in one DB described [here](https://github.com/Majlanky/couch-slacker/wiki/CouchDB-layout-with-Couch-Slacker#more-entities-in-one-database-).

Despite the fact, Mango is incredible and very helpful, sometimes we want more. We can try (and should) provide indexes for our mango queries but even indexes have performance issues (for example described [here](https://github.com/apache/couchdb/discussions/3264)).

Couch Slacker provides one more way how to query your data and be careful, it can be as tricky as salutary.

## Quering via generic views ![](https://img.shields.io/badge/from%20version-v2.2.1-green)

Yes, you hear right, generic views. Things work very easily in this case. Every query is translated to a javascript map function and with it, a view is created enriched by_count reduce function. Emitting is done without value and the key is used only if a sort is requested. It provides an excellent way of how to count total documents matching the query and get the result as fast as possible. And yes there are dark sides 💀 .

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
## Quering using prepared views ![](https://img.shields.io/badge/from%20version-v2.3.0-green)
From the mentioned version there is a possibility to pass a result of view directly as a result of a query method. The best way to explain the feature is by an example:

```java
@Repository
public interface XRepository extends PagingAndSortingRepository<X, String> {

    @ViewQuery(design = "reqeustedDesign", view = "requestedView")
    List<X> getMyView(Pageable pageable);

}
```
Here we can see that ViewQuery annotation with an identification of the requested view is all needed to make it works. A pageable or sort parameters work with the solution too, but keep the limitation of view ordering on your mind. The feature supports reducing too:
```java
@Repository
public interface XRepository extends PagingAndSortingRepository<X, String> {

    @ViewQuery(design = "reqeustedDesign", view = "requestedView", reducing = true)
    int getMyViewSum();

}
```
By setting reducing of ViewQuery annotation to true we can get a reduced result of the view. The value JSON node is mapped into an instance of query method return type so if you use CUSTOM reduce function with an object as result, you can map it easily.