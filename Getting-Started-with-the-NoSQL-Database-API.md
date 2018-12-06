****

The goal of this guide is to get you familiarized with the Predix SDK For Xamarin's **NoSQL Local Database API** .

### Prerequisites

You must have:

* Completed all tasks from our Getting Started Guide
* Knowledge of Visual Studio and C# programming concepts
* General understanding of NoSQL Databases

### Summary Steps
1. [Opening Databases](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/wiki/Getting-Started-with-the-NoSQL-Database-API/#opening-databases)
2. [Working with Documents](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/wiki/Getting-Started-with-the-NoSQL-Database-API/#working-with-documents)
3. [Replicating Data to PredixSync Service](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/wiki/Getting-Started-with-the-NoSQL-Database-API/#data-replication-to-predixsync-service)
4. [Querying Indexes](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/wiki/Getting-Started-with-the-NoSQL-Database-API/#querying-indexes)


## Opening Databases

Before any database interactions can take place, the database must be opened, this involves accessing or creating the physical on-device files of the database. 
To open a database, a `Database.OpenDatabaseConfiguration` structure is provided to the API. This configuration includes the local file system URL of the database, the database name, and other characteristics. For your convenience, the `Database.OpenDatabaseConfiguration` structure includes a default configuration that you can use directly or as a starting point for the providing additional configuration details.

**Example:**

```c#
var config = Database.OpenDefaultConfiguration.Default;
try
{
    var database = Database.Open(config, true);
    if (database != null)
    {
        ...the database is now open and ready for interactions
    }
    catch (Exception e) 
    {
    ... handle error...        
    }
}
```

  **Note** - A database refers to a physical set of files on the device, multiple calls to _open_ the same database result  in returning the same Database object. It is advised to avoid retaining multiple references to the same database. If a database is already open, use the _openedWith_ function to retrieve a reference to it.

To learn more about Databases, see the [No SQL Local Database Programming Guide](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/wiki/NoSQL-Database-Advance-Topics)


## Working with Documents

Documents are the central data structure of the PredixSDK database. The Document object contains a dictionary (`Properties`) where the dictionary keys must be strings. Accessing values from a dictionary is similar to accessing values from any other Dictionary class in Swift.

Documents can be written to, retrieved from, or deleted from a database.

To read more about Documents and different components of the Document, see [No SQL Local Database Programming Guide](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/wiki/NoSQL-Database-Advance-Topics)

**1.** Write documents to your database using the _Save_ , _Add_, or _Update_ methods. 

The _Save_ method is the primary method to write documents to the database. It automatically determines if the document already exists, and will add the document to the database, or update an existing document as needed. However, in some cases a developer may want finer control over adding or updating documents, so the Database object also includes _Add_ and _Update_ methods that return errors if the operation is not appropriate for the provided Document object.

Example:

```c#
var database = Database.OpenedWith(config);
var myDocument = new Document() ;
myDocument.Properties["someKey"] = "someValue";

var result = await database.Save(myDocument);
if (result.Payload != null)
{
    Console.WriteLine($"Saved document with id: {result.Payload.id)"); 
}
else
{
    Console.WriteLine($"Error saving document: {result.Error});
}
```


**2**. Retrieve documents from the database using the _FetchDocument_ method, passing the document's unique identifier. 

 **Example:**

```c#
var database = Database.OpenedWith(config);
var myDocumentId = "my_document";

var document = await myDatabase.FetchDocument(myDocumentId);
if (document != null)
{
    Console.WriteLine($"Fetched document with id: {document.id}");
}
else
{
    Console.WriteLine($"Fetched document with id: {myDocumentId}");
}
```

**3.** Delete documents from the database using the `Delete` method, passing the document's unique identifier. 

**Example:**

```c#
var database = Database.OpenedWith(config);
var myDocumentId = "my_document";

var result = await database.Delete(withId: "document1");
if (result.Payload != null)
{
    var deletedId = result.Payload;
    Console.WriteLine($"Deleted document with id: {deletedId)"); 
}
else
{
    Console.WriteLine($"Error deleting document: {result.Error});
}
```

## Data Replication to PredixSync Service

*Prerequisite:* 
   Some familiarity with the [PredixSync service](https://docs.predix.io/en-US/content/service/mobile/predix_sync)

Data replication with a **PredixSync** backend service is a powerful tool that you can use to access Predix data while offline and share data with other system users. There are two primary characteristics of replication:

**Repeating** — A repeating replication automatically detects changes and replicates them as needed, until explicitly stopped or when the application shuts down. This type of replication is useful when you want to ensure all changes from one system are sent to another system as soon as possible. Non-repeating replication performs the replication process only once.

**Bidirectional** — A bidirectional replication refers to the changes being sent from the **PredixSync** server to the client and from the client back to the **PredixSync** server. Non-bidirectional replication only receives changes from the **PredixSync** server to the client. This type of replication is useful for read-only systems or systems that want to receive changes immediately but delay sending changes to the server.

To learn more about Replication concepts, see the [NoSQL Database Programming Guide](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/wiki/NoSQL-Database-Advance-Topics#replication)

### Configuring Replication

The _ReplicationConfiguration_ structure has three pre-configured options to create the most common types of replication:

Creates a repeating, bidirectional replication configuration:

```c#
var replicationConfig = Database.ReplicationConfiguration.RepeatingBidirectionalReplication(Constants.SyncUri)
```

Creates a non-repeating, bidirectional replication:

```c#
var replicationConfig = Database.ReplicationConfiguration.OneTimeBidirectionalReplication(Constants.SyncUri)
```

Creates a non-repeating, non-bidirectional replication:

```c#
var replicationConfig = Database.ReplicationConfiguration.OneTimeServerToClientReplication(Constants.SyncUri)
```


### Starting Replication

To start the replication process simply call the database _StartReplication_ method, passing an appropriate _ReplicationConfiguration_ instance:

**Example:**

```c#
var database = Database.OpenedWith(Database.OpenDatabaseConfiguration.Default);
var predixSyncURL = Constants.PredixSyncURL
var replicationConfig = Database.ReplicationConfiguration.RepeatingBidirectionalReplication(predixSyncURL)

let replicationConfig = ReplicationConfiguration.repeatingBidirectionalReplication(with: predixSyncURL)
database.StartReplication(replicationConfig);

```

  **Note** - All replication work happens in a background queue so the _StartReplication_ method returns immediately, and ongoing replication will not impact UI responsiveness or performance.


### Replication Status Information
Replication uses a standard delegate pattern to provide information on the current replication status. The object associated with the _IReplicationStatusDelegate_ property of the Database is called for the following replication events:

- ReplicationDidComplete
- ReplicationIsSending
- ReplicationIsReceiving
- ReplicationFailed

Information in each of these events allow you to handle errors, update status UI, or know when a data exchange is completed.

See the code documentation for the [IReplicationStatusDelegate](https://github.build.ge.com/pages/predix-mobile/DotNetSDK/api/PredixSDKForWindows.Storage.IReplicationStatusDelegate.html) interface for more details.


## Querying Indexes

Using Indexes and Queries is a fast and efficient way to search and read data from the database. An Index is a copy of selected pieces of data that can be searched very efficiently. A Query is then the search through that Index to pull out selected elements. In order to use a Query, you must first build an Index.

### Building Indexes

In super simplified terms, and Index is a copy of parts of a document; think of it like a table, or dictionary. This copy is stored within the database, and updated whenever the data in the database is updated. 

An index consists of at least three components: 

* Name: the name of the index
* Version: the version of the index
* Map: The mapping delegate that defines the data in the index

The Name of the index is how the index is referenced when a query is run upon the index.

The Map is what defines the index. It is a delegate whose output makes up the index dictionary that will be queried when a Query is run. There are some specfic rules for this delegate:

1. The delegate function must be thread-safe
2. The same input must always produce the same output.
3. The delegate cannot modify the database

The map delegate is defined as:

```c#
public delegate void MapDelegate(Document document, AddIndexRow addIndexRow);
```

and AddIndexRow is a delegate and defined as:

```c#
public delegate void AddIndexRow(object key, object value);
```

So, in the map delegate, the code receives a Document and an AddIndexRow delegate. The document is then used to determine what rows to add to the index, and those rows are added by calling AddIndexRow which provides the index key and the optional value. The key is used to query the index, and the value, along with some other information, is returned when the index is queried.

*Example*

if I have a set of documents similar to:

```c#
var invoiceDocument1 = new Document(new Dictionary<string, object> {
     {{"customer", "Acme"}, {"invoiceId", "abc123"}, {"itemIds", new[] {"item1", "item2", "item3"}}, {"total", 153.05}}
});
```

An index that would allow searching of these documents by customer could look like:

```c#
// Define a index for getting invoices by customer name
MapDelegate customerInvoicesMap = (document, addIndexRow) =>
{
    var dict = document.Properties;
    if (dict.TryGetValue("customer", out object name) && dict.ContainsKey("invoiceId"))
    {
        addIndexRow(name, document.Properties[_definitionKey]);
    }
}

var customerInvoiceIndex = new Database.Index(name: _indexName, version: "1.0", map: customerInvoicesMap);

// Now open the database including the index
var configuration = new Database.OpenDatabaseConfiguration(indexes: new List<IIndexer> { index });

var database = Database.Open(configuration: configuration, create: true);
```

Note: if the mapping delegate code changes, the version string must also change. This will inform the database that the old index is no longer valid.

Indexes have a lot of power and capabilties. For more information see our [NoSQL Database Programming Guide](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/wiki/NoSQL-Database-Advance-Topics#indexes-and-queries)

## Querying an Index
Once an index has been built, how is it used to extract information from the database?

There are two types of querys: by key, or by range. 

### Query by Key
Query by key is straightforward; as shown above, the index has defined keys, the query parameters are a subset list of those keys. The key must match exactly.

*Example*

```c#
var query = new QueryByKeyList();
query.Keys = new[] { "Acme", "AmerTek", "Oscorp" };

var queryEnumerator = await myDatabase.RunQuery(index: "MyView", parameters: query);
Console.WriteLine($"Found {queryEnumerator.count} Invoices from companies Acme, AmerTek, and Oscorp:")

foreach (var result in resultEnumerator)
{
    Console.WriteLine($"customer: {result.Key} : invoice #: {result.Value}")
}
```

### Query by Range

Query by Range allows retreival of query results between a starting key and an ending key. It returns all keys falling within this range, inclusive, as sorted by the index. Sorting rules vary by the data type of the key, so strings are sorted alphabetically, numbers sorted numerically, etc. Additionally, leaving a start key `null` indicates that the query should begin at the very first row of the index; a `null` end key indicates the results should end at the last row of the index, thus providing a "less than" and "greater than" type query. Keys need not be complete either.

*Example*

```c#
var query = new QueryByKeyRange();
query.StartKey = "a"
query.EndKey = "b"

var queryEnumerator = await myDatabase.RunQuery(index: "customerInvoices", parameters: query);
Console.WriteLine($"Found {queryEnumerator.Count} Invoices from companies whose names start with a or b")

foreach (var result in resultEnumerator)
{
    Console.WriteLine($"customer: {result.Key} : invoice #: {result.Value}")
}
```

To read more about Indexes, Queries, and the additional Map/Reduce function, see the [NoSQL Database Programming Guide](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/wiki/NoSQL-Database-Advance-Topics#mapreduce)


## Next Steps

* See [NoSQL Database Programming Guide](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/wiki/NoSQL-Database-Advance-Topics) 
* Check out the [NoSQL Local Database API Reference documentation](https://github.build.ge.com/pages/predix-mobile/DotNetSDK/api/PredixSDKForWindows.Storage.Database.html)
* See the [example project](https://github.build.ge.com/predix-mobile/PredixSDKForDotNet/tree/master/PredixSDKXamarinDemos/DatabaseAPI)