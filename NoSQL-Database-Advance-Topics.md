## Advanced Topics
### Triggers
#### DatabaseChangeDelegate
You can associate a `databaseChangeDelegate` with the database to establish a trigger to receive information on any database changes. The `databaseChangeDelegate` is called for all database changes. The delegate receives an array of _DocumentChangedDetails_, which includes the document _id_ of the changed document, if the source of the change was replication or not, and if the document change was a deletion or not.

### Documents
#### Id Factory
Documents created without an _id_ are automatically given an _id_. The document _id_ is generated in a static closure on the Document class: _idFactory_. By default a document _id_ is generated from a UUID. However, you can replace this static close and use a custom-scheme to generate document ids.

#### Date Formatter
While the JSON format does not recognize a Date type, the Document object recognizes data that is a _date_ and automatically converts it to a Date type. By default the Document class uses the **ISO8601** date format standard. However, you can use a custom DataFormatter to replace this by assigning an object to the static _dateFormatter_ property.

### Database Configuration
#### Default
The default database configuration returned by _OpenDatabaseConfiguration.default_ uses "pm" as the default name and a subdirectory under the Application Support directory for it's path. You can change these by using a subclass of OpenDatabaseConfiguration and overriding the _defaultDatabaseName()_ and _defaultLocation()_ methods. This allows you to create several subclasses of OpenDatabaseConfiguration to support several defaults easily.

#### CompletionQueue
By default, all completion handlers for the asyncrous database methods are called back on the main queue. If another queue is desired, a the _OpenDatabaseConfiguration_ initializer includes a _completionQueue_ parameter that can be used to provide a custom completion handler queue for the database.

#### Equality
Two Database.Configuration objects are equal if their database name and file location are equal. All databases opened with equal configurations return the same database object.

### Indexes and Queries
#### Map/Reduce
An optional capability to Indexes is providing a Reduce function. The Reduce function is defined as:

```
typealias Reduce = (_ keys: [Any], _ values: [Any], _ rereduce: Bool) -> (Any)
```

Allows [map/reduce technique](https://en.wikipedia.org/wiki/MapReduce) queries where the result rows of the query are summarized by the reduce function before the results are returned. 

The reduce function takes an ordered list of key/value pairs. These are the keys and values from the index, as specified by the query parameters. The reduce function then aggregates these results together into a single object and then returns that object.

Common use cases are to provide subtotals, or averages, or summations of data.

##### Rereduce
The rereduce flag is used when querying large data sets. When the data set is large enough, the underlying system breaks the map/reduce into smaller chucks, run the reduce on each chunk and then run reduce again on the reduced chunks. When this happens the rereduce flag is true, the key array is empty, and the value array contains the partial reduced values.

**Example:**

Given an index that emits the type string of each document, and no value.
     
```
 let reduce =  { ( keys, values, rereduce) in
 
     var result: [String: Int] = [:]
 
     // if this is not a rereduce
     if !rereduce {
         // count each unique key value
         if let sKeys = keys as? [String] {
             for key in sKeys {
                 var count = result[key] ?? 0
                 count += 1
                 result[key] = count
             }
         }
     } else {
         // This is a rereduce, then our value array will be an array of
         // dictionaries of unique key values and their counts from above.
         if let counts = values as? [[String: Int]] {
             // for each result array
             for count in counts {
                 // for each key in the result
                 for key in count.keys {
                     // count and compile a final result dictionary
                     var count = result[key] ?? 0
                     count += 1
                     result[key] = count
                 }
             }
         }
     }
 
     // Return the unique key values
     // Note that regardless of the rereduce flag the result is the same data type. 
     // This must always be the case.
     return result
 }
```

#### Sorting
Indexes are sorted according to their keys. For simple data types like strings and number types this order is obvious. However, using a key that is an array is particularly useful to achieve a grouped sorting. Elements are compared in order of their array index. For example, all the first array elements are compared, then all the second elements, etc.


#### Observing Queries
You can run the queries in the background and call a closure when the query results change. This is known as "observing" the query. The database function _observeQuery(on: with: changehandler:)_ is used to observe the query. The changeHandler parameter is a closure that receives the QueryResultEnumerator whenever changes to the database cause the query results to update. This function returns a QueryObserver object. You can use the database method _removeObserver()_ to stop observing the query and clean up system resources.

### Replication
Replication has two ways of controlling which documents are replicated. On the client side, you can establish a filter to prevent certain documents from being sent from the client to the server. Additionally, you can use channels to prevent the server from sending documents to the client from the server.

#### Filters
Assign a _replicationFilterDelegate_ to the database to establish a filter. The _replicationFilterDelegate_ is called to evaluate each local document and return `true`, if the document needs to be synchronized to the server. The delegate's method receives the document being evaluated and an optional dictionary of filterParameters. These filter parameters are set in the ReplicationConfiguration object that initiated the replication.

#### Channels
Channels are part of the Predix Sync service. In the metadata of all documents is an array of strings, the _channels_ property. These are the channel names. On the server side, you can configure Predix Sync to limit the channels a user has access to. Additionally, the ReplicationConfiguration has a _limitToChannels_ property. An empty _limitToChannels_ property (the default) results in the client receiving all documents that the user can access. However, if channel names are added to the _limitToChannels_ property, only those documents that contain those channels are sent from the server to the client. This doesn't override the server security settings, but further reduces the documents the client receives for that replication configuration.