**Let's use this as a layout for the NoSQL Database API**


The goal of this guide is to show you how to use the Predix SDK For iOS NoSQL Local Database API 
to make requests -------. 


## Prerequisites

You must have:

•  Completed all tasks from our Getting Started Guide
•  Knowledge of  Xcode  
*  Database ??
*  Anything Else ??


**Step 1.** Create a Database-- How

**Step 2.** Open/access your Database --  Add  the following configuration with the name of the database, local file system  URL of the database, and a list of indexes to create within the database) .


**Example:**

```
	let configuration = Database.OpenDatabaseConfiguration.default
	
	do {
	    let database = try Database.open(with: configuration, create: true)
	    if let database = database {
	        // ... the database is now open, and ready for interactions
	    }
	} catch let error {
	    // ... handle error...
	}
```


As you  can see in the  above example, the   _open_  database   API takes an 
OpenDatabaseconfiguration  structure as a parameter, and can throw in the event of  errors. You may 
encounter errors messages, If the  configuration is invalid i.e., if an illegal database name is 
provided or the file location could not be written.

**Note - ** A database refers to  a physical set of  files on the  device, multiple calls to  open the 
same database result in returning the same Database object. It is advised to avoid retaining 
multiple references to  the  same database. If a database is already open, use the   _openedWith_  
function to retrieve a reference to  it.

**Step 3.** Close your database when the database operations are completed (How? call 
Database.prepareForShutdown(). ). Once closed, no database API methods should be called on the 
database object. It is advised to  set the  database object to nil or ensure it  goes out  of scope 
after calling close.

**Note -** After closing the database, care must be taken to  ensure no calls are made to any other 
references to that database .

## Working with Documents

**Step 1.** Create Documents
**Step 2** Add/Update Documents
**Step 3** Add Metadata to the Documents
**Step 3** Save Documents
**Step 4** Fetch Documents

## Querying Indexes

**Step 1.** Create Indexes
**Step 2. ** Running Queries:
   * a. Query by range
   * b. Query by keys
   * c. Query by results

## Accessing Predix Data Offline

Data replication with a PredixSync backend service allows you to access Predix data while offline, and share data with other system users.

### Configuring Replication
Configuring replication is very straightforward, you supply the PredixSync service URL and choose these two key options: repeating and bidirectional.

The following ReplicationConfiguration options are very easy to manage because the ReplicationConfiguration object has static initializers to create common types of replication:

Create a repeating, bidirectional replication configuration:

`let replicationConfig = ReplicationConfiguration.repeatingBidirectionalReplication(with: myPredixSyncURL)`

Create a non-repeating, bidirectional replication:

### Starting and Stopping Replication

To start the replication exchange:

 `database.startReplication(with: replicationConfig)`

To stop the replication exchange:

 `database.stopReplication()`

Stopping a non-repeating replication is not necessary, the replication will automatically stop when the data exchange is completed. However, you can use stopReplication() on a non-repeating replication to cancel a long-running in-process replication.
All replication work happens in a background queue so there may be a slight delay between calling these methods and the data exchange starting or ending.

### ReplicationStatusDelegate

Replication uses a standard delegate pattern to provide information on the current replication status. The object associated with the `replicationStatusDelegate` property of the database is called for these replication events:

`replicationDidComplete`
`replicationIsSending`
`replicationIsReceiving`
`replicationFailed`

Information in each of these events allow you to handle errors, update status UI, or know when a data exchange is completed.


