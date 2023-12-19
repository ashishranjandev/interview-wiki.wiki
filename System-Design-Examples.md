# How to Approach?

1. Define the scope
2. Segregate Functional and Non Functional Requirements
3. Functional - Which functionalities to prioritise - In case of twitter, it is newsfeed or like feature.
4. Non Functional - generally 
    * Scaling - Ask DAU. 
    * Throughput. 
    * Storage Capacity 
    * Latency - Read Fast or Write Fast?
    * Partitioning
    * Availability - 99%?
5. Back of the Envelope Calculations 
    Convert Daily Writes to Writes per second - Writes in a Day / 60 * 60 * 24 ~ 86,000 ~ 1,00,000
6. Design API Endpoints - 
7. Data Models - Remember - How quick we can fetch data? L1 Cache > L2 Cache > Memory > Disk > Network
8. Flow and sequence diagrams 
9. Auxiliary Services
10. Logging and Alerting


# Examples

## Key-value Store

Examples - Dynamo, Cassandra and Big Table

#### Components 
* Data partition
* Data Replication
* Consistency 
* Inconsistency resolution
* Handling Failures
* System architecture diagram
* Write path
* Read Path

##### Summary

| Goal/Problems | Technique|
|-|-|
| Ability to store big data | Consistent Hashing to spread the load across the servers|
| Ability to store big data | Data replication <br/> Multi-Data center setup|
| Ability to store big data | Versioning and conflict Resolution with vector clocks|
| Ability to store big data | Consistent Hashing|
| Ability to store big data | Consistent Hashing|
| Ability to store big data | Consistent Hashing|
| Ability to store big data | Quorum consensus|
| Ability to store big data | Sloppy quorum and hinted handoff|
| Ability to store big data | Merkle Tree|
| Ability to store big data | Cross-data centre replication|


##### Data Partition

Split data in small partitions and store them in multiple servers - Consistent Hashing

##### Data Replication

Data will be replicated asynchronously over N servers, where N is configurable Parameter.

How to choose the nodes where data would be replicated?

Go clockwise and select the next virtual node (not same as original physical node)

![Replication](https://github.com/ashishranjandev/interview-wiki/blob/master/System-Design/Key-Value%20Store/Replication.png)

##### Consistency 

2 more Parameters - R/W

R - Read Quorum. No of Replicas to acknowledge before read is considered successful.
W - Write Quorum. No of Replicas to acknowledge before write is considered successful.

W + R > N for Strong consistency

W = 1, R = N for fast writes
R = 1, W = N for fast reads

Consistency Models

* Strong Consistency

Any read will return the latest write for that item. Client never sees out of date data.

This is achieved by blocking replicas to accept new reads/writes until every replica has agreed on current write.
Hits availability as it block new operations.

* Weak Consistency

Subsequent read operations would not see the most updated value.

##### Inconsistency resolution

If 1 replica update the name to abc123
and 2nd replica update the name to abc124.

Can we not use last write wins?
We might miss some updates to the some columns in the write which is not the last write.

https://medium.com/geekculture/all-things-clock-time-and-order-in-distributed-systems-physical-time-in-depth-3c0a4389a838

There are 2 types of times in distributed systems

1. Real or Wall Clock
For e.g. System.getTimeInMillis()

2. Logical Time 
* Lampost time - Full Ordering - Combination of (counter, node) - Difficult to tell if Time(event a) < Time(event b) - if a happened before b or they happened parallely.
* Vector Clocks - Partial Ordering - Cluster stores all the versions and return them to the client to resolve. So app needs to implement this.


How we decide which version to keep?
**Vector Clocks**

Disadvantages:
1. Complexity for Client - need to implement conflict resolution logic.
2. Can grow rapidly - leading to inefficiencies in reconciliation - Need to remove oldest pairs. However Dynamo DB has not got this problem.

##### Handling Failures 

Can we trust when a node says that another node is down? No. All to All Multicasting? Inefficient with large number of nodes.

Gossip Protocol
* Each node maintains a node membership list.
* Each node sends hearbeats to set of random nodes.
* On getting heartbeat member info is updated.
* If heart beat is not increased for more than prefefined period, the member is considered as offline. Then this info is propagated to all nodes.

2 ways of handling failures
* Strict Quorum Approach - Read and Write are blocked to offline nodes.
* Sloppy Quorum Approach

When down server is up - changes are pushed to achieve data consistency - Hinted Handoff.
If permanently down - We use anti-entropy to keep replicas in sync. 
**Anti-Entropy** involves comparing each piece of data on replicas and updating each replica to the newest version.
**Merkle Tree or Hash Tree** is used for inconsistency detection and minimising the amount of data transferred.

##### System architecture diagram

* Clients Communicate using APIs get and put
* Coordinator is a node that acts as a proxy between the client and the key-value store.
* Nodes are distributed using consistent hashing.
* Data is replicated across multiple nodes.

##### Write Path

* Write request is persisted on a commit log file.
* Data is saved n memory cache.
* When a threshold is reached or cache is full. data is flushed in SSTables (Sorted string table - sorted list of List<key, value>)on disk. 

##### Read Path

* Check if data is in memory
* If data is not in memory -> Check Bloom Filter.
* Bloom Filter tells which SSTables might contain the key.
* SSTables return the result of the data set.


## Unique Id Generator In Distributed Systems 

#### Points to Clarify

* Characteristics - Unique and Sortable
* Increment by 1? Increment with time but not necessarily by 1
* Do Ids contain numerical value? Yes, that is correct.
* Id length requirements? 64 bit
* Scale ? 10,000 IDs per second

#### Features

Id generator where id is 

* Unique
* Numerical 
* 64 bit 
* Ordered by date 
* 10,000 Ids per second 

#### Possible Options 

* Multi-master replication 
* Universally unique identifier (UUID)
* Ticket Server 
* Twitter Snowflake Approach

##### Analyzing every approach 



###### Multi-master replication 

We can use auto_increment feature of db. Instead of increasing the next id by 1, we increase it by k, where k is the number of database servers in use.

* Hard to scale with multiple data centres 
* Ids do not go up with time across multiple servers 
* It dies not scale well when new servers are added or removed 

##### UUID 

UUID is 128-bit number. <br/>
Low probability of collision.

Pros:

* Generation is simple. 
* No coordination between servers is needed.
* Easy to scale.

Cons:

* Too long - 128 bit long.
* Not Sortable - Do not go up with time.
* Could be non-numeric.

##### Ticket Server 

Use a centralized auto_increment feature in a single db server.

Pros:

* Numeric Ids
* Easy to implement.

Cons:

* Single point of failure.
* Multi server to avoid SPOF can bring data synchronisation issues.

##### Twitter Snowflake 

It uses *Divide and Conquer* to generate 64 bit number. 

|Sign bit| Timestamp|Datacentre Id| Machine Id|Sequence number|
|-|-|-|-|-|
|1 bit | 41 bits |5 bits|5 bits|12 bits|
|It will always be 0. This is reserved for future uses. It can potentially be used to distinguish between signed and unsigned numbers.|Milliseconds since the epoch or custom epoch. We use Twitter snowflake default epoch 1288834974657, equivalent to Nov 04, 2010, 01:42:54 UTC.|5 bits, which gives us 2 ^ 5 = 32 datacenters.| 5 bits, which gives us 2 ^ 5 = 32 machines per datacenter.| 12 bits. For every ID generated on that machine/process, the sequence number is incremented by 1. The number is reset to 0 every millisecond.|

Datacentre and Machine Ids are decided using startup time. Change is reviewed carefully.<br/>
Timestamp is ahead so it is sortable.<br/>
Max timestamp is Pow(2, 41) - 1 ~ 69 years. Then we need to select new epoch time.<br/>
Every machine can support 4096 new Ids per millisecond.<br/>

#### Additional Talking Points 

* Clock synchronisation: We assumed servers have same clock. It might not be true when server is running on multiple cores. Possible Solution - Network Time Protocol.
* High Availability - Since this is mission critical system.
* Running time - For low concurrency and long running system, we can assign less sequence bits and more timestamp bits.


## Url Shortener 

#### Points to Clarify

* Example? For any long url the service creates an alias with shorter length: https://tinyurl.com/ y7keocwj. If you click the alias, it redirects you to the original URL.
* Traffic Volume? 100 million URLs generated per day.
* How long is the shortened url? As short as possible
* characters allowed in shortened url ? alphanumeric

#### Features

Id generator where id is 

* URL Shortening : Actual -> Short 
* URL Redirecting : Short -> Actual

#### NFR

* Availability
* Scalability
* Fault Tolerance

##### Back of Envelope Estimation

* Write operation: 100 million URLs are generated per day. • Write operation per second: 100 million / 24 /3600 = 1160
* Read operation: Assuming ratio of read operation to write operation is 10:1, read operation per second: 1160 * 10 = 11,600
* Assuming the URL shortener service will run for 10 years, this means we must support 100 million * 365 * 10 = 365 billion records.
* Assume average URL length is 100.
* Storage requirement over 10 years: 365 billion * 100 bytes * 10 years = 365 TB

#### APIs 


POST api/v1/data/shorten
• request parameter: {longUrl: longURLString} • return shortURL

GET api/v1/shortUrl
• Return longURL for HTTP redirection

```mermaid
sequenceDiagram
    Users Browser->>TinyURL: http://tinyurl/snUnsoeW
    TinyURL-->>Users Browser: 301, location:www.systemdesign.com/examples
    Users Browser-)Target Website: www.systemdesign.com/examples
```

Redirects 301 vs 302

|301|302|
|-|-|
|requested URL is “permanently” moved to the long URL|URL is “temporarily” moved to the long URL|
|browser caches the response, and subsequent requests for the same URL will not be sent to the URL shortening service|subsequent requests for the same URL will be sent to the URL shortening service first|
|when priority is to reduce the server load|when analytics is important|


##### Possible Solutions

The most intuitive way to implement URL redirecting is to use hash tables. Assuming the hash table stores <shortURL, longURL> pairs, URL redirecting can be implemented by the following:
* Get longURL: longURL = hashTable.get(shortURL)
* Once you get the longURL, perform the URL redirect.

We need a hash function.
* Each longURL must be hashed to one hashValue.
* Each hashValue can be mapped back to the longURL.

#### Deep Dive

high-level design, everything is stored in a hash table. This is a good starting point; 
however, this approach is not feasible for real-world systems as memory resources are limited and expensive. 
A better option is to store <shortURL, longURL> mapping in a relational database

```mermaid
erDiagram
  url_table {
    primary_key AutoIncrement
    short_URL VARCHAR
    long_URL VARCHAR
  }
```


Hash function is used to hash a long URL to a short URL, also known as hashValue. <br/>
The hashValue consists of characters from [0-9, a-z, A-Z], containing 10 + 26 + 26 = 62 possible characters. <br/>
To figure out the length of hashValue, find the smallest n such that 62^n ≥ 365 billion. <br/>
The system must support up to 365 billion URLs based on the back of the envelope estimation. <br/>

When n = 7, 62 ^ n = ~3.5 trillion, 3.5 trillion is more than enough to hold 365 billion URLs, so the length of hashValue is 7.<br/>

##### Hash + Collision Resolution

To shorten a long URL, we should implement a hash function that hashes a long URL to a 7- character string. 
A straightforward solution is to use well-known hash functions like CRC32, MD5, or SHA-1.

The first approach is to collect the first 7 characters of a hash value; however, this method can lead to hash collisions. 
To resolve hash collisions, we can recursively append a new predefined string until no more collision is discovered.

graph TD
  start((Start))
  A[Generate Short URL] -->|Check in DB| B{Short URL Exists?}
  B -- No --> C[Use Short URL]
  B -- Yes --> D[Append Predefined String]
  D --> A
  C -->|Use Short URL| last((End))
  start --> A


This method can eliminate collision; however, it is expensive to query the database to check if a shortURL exists for every request. 
A technique called bloom filters can improve performance.

##### Base 62 Conversion

Base conversion is another approach commonly used for URL shorteners. 
Base conversion helps to convert the same number between its different number representation systems. 
Base 62 conversion is used as there are 62 possible characters for hashValue. Let us use an exampletoexplainhowtheconversionworks:convert1115710 tobase62representation

|Hash + Collision| Base 62 Conversion|
|-|-|
|Fixed Short URL Length | URL Length is not fixed. Goes up with Id|
|Does not need unique id generator | option depends on unique Id generator|
|Must implement collision avoidance strategies | oInherently avoids collisions with unique identifiers|
|Impossible to predict next tinyurl| ossible to predict next tinyurl. Could be security concern|


| Criteria                 | Programming/Scripting      | Base Conversion            |
|--------------------------|--------------------------------------|----------------------------------------|
| **Method**               | Involves script/program with hash function | Converts unique identifier to base62/base64 |
| **Pros**                 | - Fixed-length representation         | - Potentially more human-readable      |
|                          | - Consistent generation for a given URL | - No risk of collisions with unique identifiers |
|                          | - No need for a separate mapping database | - Offers more control over short URL format |
| **Cons**                 | - Possible hash collisions            | - Length may vary depending on identifier |
|                          | - Hashes are not human-readable       | - Longer unique identifiers may result in longer short URLs |
|                          | - Limited control over short URL format | - Requires a separate mapping mechanism  |
| **Collision Handling**   | Must implement collision avoidance strategies | Inherently avoids collisions with unique identifiers |
| **Readability**          | Less human-readable due to hash functions | More human-readable, especially with base62/base64 |
| **Control**              | Less control over short URL format    | More control over short URL format      |


```mermaid
graph TD
  A[Input: longURL] -->|Check in DB| B{LongURL in DB?}
  B -- Yes --> C[Fetch shortURL from DB]
  B -- No --> D[Generate Unique ID]
  D --> E[Convert ID to shortURL Base62]
  E --> F[Create DB Row with ID, shortURL, longURL]
  C -->|Return shortURL| G[Output: shortURL]
  G --> H[End]

```

Example 

* Assuming the input longURL is: https://en.wikipedia.org/wiki/Systems_design • Unique ID generator returns ID: 2009215674938.
* Convert the ID to shortURL using the base 62 conversion. ID (2009215674938) is converted to “zn9edcu”.
* Save ID, shortURL, and longURL to the database

|id|shortURL|longURL|
|-|-|-|
|2009215674938|zn9edcu|https://en.wikipedia.org/wiki/Systems_design|


#### URL redirecting deep dive

1. A user clicks a short URL link: https://tinyurl.com/zn9edcu
2. The load balancer forwards the request to web servers.
3. If a shortURL is already in the cache, return the longURL directly.
4. If a shortURL is not in the cache, fetch the longURL from the database. If it is not in the database, it is likely a user entered an invalid shortURL.
5. The longURL is returned to the user.

#### Additional Talking Points 

* Rate Limiting 
* Web server scaling - Since the web tier is stateless, it is easy to scale
* Database scaling: Database replication and sharding are common techniques.
* Analytics
* Availability, consistency, and reliability

## Web Crawler

A web crawler is known as a robot or spider. It is widely used by search engines to discover new or updated content on the web.

#### Features

1. Given a set of URLs, download all the web pages addressed by the URLs. 
2. Extract URLs from these web pages
3. Add new URLs to the list of URLs to be downloaded.

#### Purpose 

* Search engine indexing: A crawler collects web pages to create a local index for search engines. Googlebot for Google.
* Web archiving: This is the process of collecting information from the web to preserve data for future uses.
* Web mining: The explosive growth of the web presents an unprecedented opportunity for data mining.
* Web monitoring. The crawlers help to monitor copyright and trademark infringements over the Internet.



#### Points to Clarify

* main purpose of the crawler? search indexing.
* web pages does the web crawler collect per month? 1 billion pages.
* What content types are included? HTML only or other content types such as PDFs and images as well? HTML 
* Shall we consider newly added or edited web pages? Yes
* Do we need to store HTML pages crawled from the web? Yes, 5 years.
* handle web pages with duplicate content? Ignore.

Id generator where id is 

* URL Shortening : Actual -> Short 
* URL Redirecting : Short -> Actual

#### NFR

* Scalability : efficient using parallelization.
* Robustness: Fail-safe. Handle Bad HTML, unresponsive servers, crashes, malicious links, etc.
* Politeness: Not too many requests.
* Extensibility: extend to images without redesign.

##### Back of Envelope Estimation

* Assume 1 billion web pages are downloaded every month.
* QPS: 1,000,000,000 / 30 days / 24 hours / 3600 seconds = ~400 pages per second.
* PeakQPS=2*QPS=800
* Assume the average web page size is 500k.
* 1-billion-page x 500k = 500 TB storage per month. If you are unclear about digital storage units, go through “Power of 2” section in Chapter 2 again.
* Assuming data are stored for five years, 500 TB * 12 months * 5 years = 30 PB. A 30 PB storage is needed to store five-year content.

#### High Level Design 

```mermaid
graph TD
  A[Seed URL] -->|Initial URL| B(URL Frontier)
  B -->|Next URL| C(HTML Downloader)
  C -->|HTML| D(DNS Resolver)
  C -->|HTML| E(Content Parser)
  E -->|Parsed Content| F(Content Seen?)
  F -- Yes --> G(Content Storage)
  G --> F(Content Seen?)
  F -- No --> I(Link Extractor)
  I --> J(URL Filter)
  J -->|Filtered URLs| K(URL Seen?)
  K --> B(URL Frontier)
  K --> M(URL Storage)
```

Seed URL<br/>
Seed URLs as a starting point for the crawl process. 
General strategy is to divide the entire URL space into smaller ones.

* The first proposed approach is based on locality as different countries may have different popular websites.
* Another way is to choose seed URLs based on topics; for example, we can divide URL space into shopping, sports, healthcare, etc.

<br/>URL Frontier<br/>
The component that stores URLs to be downloaded is called the URL Frontier. You can refer to this as a First-in-First-out (FIFO) queue.<br/>

<br/>HTML Downloader<br/>
The HTML downloader downloads web pages from the internet. Those URLs are provided by the URL Frontier.<br/>

<br/>DNS Resolver<br/>
The HTML Downloader calls the DNS Resolver to get the corresponding IP address for the URL<br/>

<br/>Content Parser<br/>
Implementing a content parser in a crawl server will slow down the crawling process. Thus, the content parser is a separate component.<br/>

<br/>Content Seen?<br/>
“Content Seen?” data structure to eliminate data redundancy and shorten processing time.
An efficient way to accomplish this task is to compare the hash values of the two web pages.<br/>

<br/>Content Storage<br/>
* Most of the content is stored on disk because the data set is too big to fit in memory.
* Popular content is kept in memory to reduce latency.

<br/>URL Extractor<br/>
URL Extractor parses and extracts links from HTML pages. <br/>

<br/>URL Filter<br/>
excludes certain content types, file extensions, error links and URLs in “blacklisted” sites.<br/>

<br/>URL Seen?<br/>
Bloom filter and hash table are common techniques to implement the “URL Seen?”

<br/>URL Storage<br/>
URL Storage stores already visited URLs.<br/>

#### Web crawler workflow

```mermaid
graph TD
  A[Seed URL] -->|Initial URL| B(URL Frontier)
  B -->|Next URL| C(HTML Downloader)
  C -->|HTML| D(DNS Resolver)
  C -->|HTML| E(Content Parser)
  E -->|Parsed Content| F(Content Seen?)
  F -- Yes --> G(Content Storage)
  G --> F(Content Seen?)
  F -- No --> I(Link Extractor)
  I --> J(URL Filter)
  J -->|Filtered URLs| K(URL Seen?)
  K --> B(URL Frontier)
  K --> M(URL Storage)
```

<br/>Step 1: Add seed URLs to the URL Frontier
<br/>Step 2: HTML Downloader fetches a list of URLs from URL Frontier.
<br/>Step 3: HTML Downloader gets IP addresses of URLs from DNS resolver and starts downloading.
<br/>Step 4: Content Parser parses HTML pages and checks if pages are malformed.
<br/>Step 5: After content is parsed and validated, it is passed to the “Content Seen?” component. 
<br/>Step 6: “Content Seen” component checks if a HTML page is already in the storage.
• If it is in the storage, this means the same content in a different URL has already been processed. In this case, the HTML page is discarded.
• If it is not in the storage, the system has not processed the same content before. The content is passed to Link Extractor.
<br/>Step 7: Link extractor extracts links from HTML pages.
<br/>Step 8: Extracted links are passed to the URL filter.
<br/>Step 9: After links are filtered, they are passed to the “URL Seen?” component.
<br/>Step 10: “URL Seen” component checks if a URL is already in the storage, if yes, it is processed before, and nothing needs to be done.
<br/>Step 11: If a URL has not been processed before, it is added to the URL Frontier.

#### Design Deep Dive

* DFS vs BFS 
* URL Frontier
* HTML Downloader
* Robustness
* Extensibility
* Detect and avoid problematic content

##### DFS vs BFS 

DFS is not a good choice. Since depth of DFS can be very huge. *BFS is used.*<br/>
Cons - Standard BFS does not have priority in its mind.


##### URL Frontier

A URL frontier is a data structure that stores URLs to be downloaded. 
It ensure 

* Politeness
* URL prioritization
* Freshness

##### Politeness

To enusre politeness i.e. not send too many requests 

```mermaid
graph TD

  subgraph QueueRouter
    QR(Queue Router)
  end

  subgraph Queues
    Q1(Queue 1)
    Q2(Queue 2)
    Q3(Queue 3)
  end

  subgraph MappingTable
    MT(Mapping Table)
  end

  subgraph QueueSelector
    QS(Queue Selector)
  end

  subgraph WorkerThreads
    WT1(Worker Thread 1)
    WT2(Worker Thread 2)
    WT3(Worker Thread 3)
  end

  QR -->|Routes to| Q1
  QR -->|Routes to| Q2
  QR -->|Routes to| Q3

  QR -->|Uses| MT

  Q1 -->|Feeds into| QS
  Q2 -->|Feeds into| QS
  Q3 -->|Feeds into| QS

  QS -->|Selects from| WT1
  QS -->|Selects from| WT2
  QS -->|Selects from| WT3

```

Queue router: It ensures that each queue (b1, b2, ... bn) only contains URLs from the same host.
Mapping table: It maps each host to a queue.

|||
|-|-|
|wikipedia.com|b1|
|apple.com|b2|
|nike.com|b2|

* FIFO queues b1, b2, bn: Each queue can contains URLs from the same host.
* Queue selector: Each worker thread is mapped to a FIFO queue.

##### Priority 

We prioritize URLs based on usefulness, which can be measured by PageRank [10], website traffic, update frequency, etc. “Prioritizer” is the component that handles URL prioritization.

* Prioritiser: takes URLs as input and computes the priorties.
* Queue f1 to fn:  Each queue has an assigned priority. Queues with high priority are selected with higher probability.
* Queue Selector: Randomly choose a queue with a bias towards queues with higher priority.
* Front queues: manage prioritization
* Back queues: manage politeness

##### Updated URL Frontier 

```mermaid
graph TD;
  Source -->|Data| Prioritiser;
  Prioritiser -->|Data for f1| Queue_f1;
  Prioritiser -->|Data for f2| Queue_f2;
  Prioritiser -->|Data for f3| Queue_f3;
  Queue_f1 -->|Data| FrontQueueSelector;
  Queue_f2 -->|Data| FrontQueueSelector;
  Queue_f3 -->|Data| FrontQueueSelector;
  FrontQueueSelector -->|Selected Data| BackQueueRouter;
  BackQueueRouter -->|Routed Data| MappingTable;
  BackQueueRouter -->|Routed Data| Queue_b1;
  BackQueueRouter -->|Routed Data| Queue_b2;
  BackQueueRouter -->|Routed Data| Queue_b3;
  Queue_b1 -->|Data| BackQueueSelector;
  Queue_b2 -->|Data| BackQueueSelector;
  Queue_b3 -->|Data| BackQueueSelector;
  BackQueueSelector -->|Data| WorkerThread1;
  BackQueueSelector -->|Data| WorkerThread2;
  BackQueueSelector -->|Data| WorkerThread3;


```
##### Freshness

Web pages are added,deleted and edited. We can recrawl preodically but that is expensive.
* Recrawl based on web pages update history.
* Prioritise URLs and revrawl important pages first and more frequently.

##### Storage for URL Frontier

To reduce the cost of reading from the disk and writing to the disk, we maintain buffers in memory for enqueue/dequeue operations. Data in the buffer is periodically written to the disk.

##### HTML Downloader

Robots.txt, called Robots Exclusion Protocol, is a standard used by websites to communicate with crawlers.<br/>
Crawler should check its corresponding robots.txt first and follow its rules.<br/>
We cache the results of the **robots.txt** file.


##### Performance Optimization

* Distributed crawl: crawl jobs are distributed into multiple servers, and each server runs multiple threads. URL space is partitioned into smaller pieces.
* Cache DNS Resolver: DNS cache keeps the domain name to IP address mapping and is updated periodically by cron jobs.
* Locality: Design locality applies to most of the system components: crawl servers, cache, queue, storage, etc.
* Short Timeout 


##### Robustness

* Consistent Hashing: Distribute loads among downloaders.
* Save Crawl state and data: Saved in storage. Useful in case of crash.
* Handle Exceptions Gracefully
* Data Validation

##### Extensibility

```mermaid
graph TD
  A[Seed URL] -->|Initial URL| B(URL Frontier)
  B -->|Next URL| C(HTML Downloader)
  C -->|HTML| D(DNS Resolver)
  C -->|HTML| E(Content Parser)
  E -->|Parsed Content| F(Content Seen?)
  F -- Yes --> G(Content Storage)
  G --> F(Content Seen?)
  F -- No --> I(Link Extractor)
    F -- No --> L(PNG Downloader)
    F -- No --> M(Web Monitor)
  I --> J(URL Filter)
  J -->|Filtered URLs| K(URL Seen?)
  K --> B(URL Frontier)
  K --> M(URL Storage)
```
##### Avoid Problems 

###### Redundent Content 

30% of websites is Redundent. Hash check would help.

###### Spider Traps 

Web pages designed to push crawler in infinite loop. Can be avoided using 
* Maximal Length of URLs 
* Unusually large number of web pages discovered 
* Data Noise - Ads, spam.



#### Additional Talking Points 

* Server-side rendering:  websites use scripts like JavaScript, AJAX, etc to generate links on the fly. 
If we download and parse web pages directly, we will not be able to retrieve dynamically generated links.
* Filter out unwanted pages:
* Database replication and sharding:
* Analytics
* Availability, consistency, and reliability
 
## Notification System 
## News Feed System - For Twitter, Instagram or Facebook

### Points to clarify

* Web or mobile?
* What all messages will appear? Posts of Friends?
* Feed sorting? Reverse Chronological?
* Friends limit?
* Traffic Volume ? 10 million DAU
* Can Feed Contain Images, videos? Yes

### Basic Features 

* Feed Publishing API /v1/me/feed
{
"content" : ""
}

* News Feed Retrieval API /v1/me/feed


### Design Deep Dive

#### Feed Publishing

* User: A user can view news feeds on a browser or mobile app. A user makes a post with content "Hello" through API.
* Load Balancer: distribute traffic to web servers.
* Web Servers: web servers redirect traffic to different internal services.
* Post service: persist post in the database and cache.
* Fanout service: push new content to friends' news cache. Newsfeed data is stored in the cache for fast retrieval.
* Notification Service: inform friends that new content is available and send out push notifications.

![Feed Publishing](https://github.com/ashishranjandev/interview-wiki/blob/master/System-Design/News%20Feed/Feed%20Publishing.png)

#### Fanout Service

Fanout is the process of delivering a post of all the friends. 
Two types of fanout service:

##### Fanout on write

News feed is pre-computed during write time. A new post is delivered to friends' cache immediately after it is published.

(+).   News feed is generated in real-time and can be pushed to friends immediately.<br/>
(+).   Fetching news feed is fast.<br/>
(-).   **Hot Key Problem** If a user has many friends, fetching the friend list and generating news feed for all of them are slow and time consuming.<br/>
(-).   For inactive users, this computation is wastage.<br/>

##### Fanout on read
News feed is generated during read time. This is an on-demand model.

(+).   No wastage for inactive users.<br/>
(+).   Data is not pushed. So no Hotkey problem.<br/>
(-).   News feed loading is slow.<br/>



##### hybrid model

* Don't push updates for celebrities. Followers will pull content.
* Pre-compute news feed for users for faster loading.
* Consistent Hashing to mitigate hotkey problem.

Fanout service works as follows:

![New Feed Building](https://github.com/ashishranjandev/interview-wiki/blob/master/System-Design/News%20Feed/Feed%20Retrieval.png)

1. Fetch friend Ids from the graph database. Graph is suited for relationships.
2. Get Friends info from cache.
3. Send post and friend list to message queue.
4. Fanout workers fetch data from message queue and store news feed data in the news feed cache.
5. We only store a few top messages in hydrated form i.e with username, profile picture, etc. We store only id of the rest of the messages. 
6. Media can be pushed to Object Storage with a CDN with pull based mechanism.



## Search Autocomplete System 
## Youtube 
## Google Drive 

Points to Clarify

* Upload and download files, file sync and notifications.
* Mobile App and Web app
* Supported file formats - Any
* Encryption for files?
* File size limit? - 10 GB
* 10 M DAU

Features

* Add files
* Download files
* Sync files
* See file revisions
* Share files
* Send Notifications

NFRs

* Reliability - No Data loss
* Fast sync speed
* Bandwidth Usage
* Scalability
* High availability

Back of Envelope Estimation

* 50 million signed up users
* Users get 10 GB space
* 1:1 Read-Write Ratio
* Total Space - 500 PB
* QPS = 10 million * 2 /1 lakh = 200 QPS
* Peak = 500 QPS


3 important components

* Web server to upload files - Move servers behind load balancer
* DB to store metadata - Implement sharding and replication
* Object storage to store files - Move to S3 - Enable replication to 2 more geo regions

APIs

1. Upload file

Resumable Support

Get call to retrieve resumable URL
Upload the data and monitor upload state
If upload is disturbed, resume the upload.

2. Download file

3. Get file revisions

##### Conflict Resolution

When 2 users upload a same file. We can keep copies of both the files and let user choose to merge or over-write.

#### High level Design

Block Servers: Block servers upload blocks to cloud storage. File is split in multiple blocks, each with unique hash value, stored in metadata database. Each block is treated as an independent object and stored in storage(s3). Block size is generally 4 MB e.g for Dropbox.

Cloud Storage: A file is split into smaller blocks and stored in cloud storage.

Cold Storage: Cold Storage is a computer system designed for sorting inactive data.

Meta data database: Stores users, files, blocks, versions. No file block is saved here.

Notification Server:

Offline queue stores the info so changes will be synced when client is online.

#### Design Deep Dive

Saving Bandwidth

* Delta Sync: When a file is modified, only modified blocks are synced instead of the whole file using sync algorithm.

* Compression: Applying compression on blocks can significantly reduce the data size. Blocks are compressed using compression algorithms.

What block servers do?

* A file is split into smaller blocks.
* Each block is compressed using compression algorithms.
* Each block is encrypted before it is sent to cloud storage.
* Blocks are uploaded to cloud storage.

##### Strong Consistency

* By default memory caches gave eventual consistency. We need to override this by invalidating the cache when the file is uploaded.
* We should use RDBMS to use ACID compliance.

#### DDL

#### Notification Service

To maintain file consistency whenever a file is edited we have to let everyone else know.
Server can inititate the notification in 2 ways.

* Websocket
* Long polling - As soon as long polling is terminated by client(when changes are detected), client would connect to metadata servers to get the latest file details.

Long polling makes more sense since web socket is more for constant 2 way communication.

##### Save Storage Space

* De-duplicate data blocks: Eliminating redundant blocks as account level is an easy way to save space. Two blocks are identical if they have same hash value.
* Have a limit for number of versions.
* Move infrequently used data to Cold Storage. Amazon S3 glacier is significantly cheaper.

#### Possible Failures

* Load balancer Failure
* Block Server Failure
* Cloud Storage Failure
* API Server Failure
* Meta data cache failure.
* Meta data db failure
* Notification service failure
* Offline backup queue failure



## Proximity Service 
## Nearby Friends 
## Google Maps 
## Distributed Message Queue 
## Metrics Monitoring 
## Ad Click Event Aggregation 
## Hotel Reservation 
## Distributed Email Service 
## S3-like Object Storage 
## Real-time Gaming Leaderboard 
## Payment System 
## Digital Wallet
## Stock Exchange

## Rate limiting

Points to ponder

* Server side or Client Side - Server Side as Client can be forged
* Throttling based on IP, user Id, etc.
* Scale?
* Distributed?
* Separated Service or in Application Code?
* Response code for throttled? 429?

#### Server Side or API Gateway

| Server Side | API Gateway |
|-|-|
| Full Control of Algorithm for rate limiting| Prog language of servers is not efficient|
| | Already using 3rd Party for Something else|
| | Not enough engineering resources to implement |

**Algorithms for rate limiting**

* Token Bucket
* Leaky Bucket
* Fixed Window Counter
* Sliding Window log
* Sliding Window Counter


#### Token bucket

Token bucket is created and refilled with tokens every minute. 
Every request consumes one token.
If token is not there, request is throttled.

Based on user, ip we might need separate buckets and a global bucket.

Pros -
* Algorithm is easy to implement.
* Memory Efficient.
* Token bucket allows a burst of traffic for short periods. A request can go through as long as there are tokens left.

Cons - 
* 2 parameters to tune - Bucket size and refill rate. Tuning could be challenging.

#### Leaking Bucket Algorithm

Same as Token bucket + Requests are processed at a fixed rate. 

Instead of bucket a queue is used. If queue is full -> 429. Request is dropped.

Pros - 
* Memory Efficient - fixed queue size.
* Requests processed at a fixed rate - suitable when a stable outflow rate is needed.

Cons - 
* Burst of Traffic can fill up the queue.
* 2 parameters to tune - Bucket size and outflow rate. Tuning could be challenging.

#### Fixed window counter algorithm

Divide the time in chunks and assign counter to them. After counter reaches threshold requests are dropped.

Pros - Memory Efficient.
Cons - Spike traffic at the edges could not be controlled.

#### Sliding Window log Algo

* Keep track of request timestamps.
* When new request comes, remove old timestamps outside the window.
* If the old timestamps are not outside window. Don't remove them.
* If the size of log is lower than threshold . Allow the new request.

Pros - Limit is not breached ever.
Cons - Memory Consumption

#### Sliding Window Counter Algorithm

### High level Design

Where to save counters? 

**Frequent read and write and low data size -> Redis is better than Database**
Redis is fast.
Redis support time based expiration strategy.

Redis has 2 commands - INCR and EXPIRE.

### Deep Dive

##### Response to Client
* 429
* X-Ratelimit-Remaining
* X-Ratelimit-Limit
* X-Ratelimit-Retry-After

Where are rules stored? - Can be stored in Disk and cached in Redis.

### Rate Limiter Challenges in a distributed Environment??

* Race Condition - We can use locks - it makes system slower. We can use Lua script or sorted set datastructure in Redis.
* Synchronisation - As we use multiple rate limiter - We can use redis as centralised data store (not sticky sessions).

Multi data centre is located but the location should not be far.

#### Monitoring and Tuning

* Hard
* Soft - e.g. Token bucket. Burst is allowed for some time.

We can have rate limiting at different levels. This is level 7 rate limiter.

How to avoid rate limiting?
- Client Cache
- Do not send too many requests.
- Handle 429
- Add sufficient back off time



## Chat System

### Points to clarify

* 1 on 1 or Group Based
* Clients - Mobile or Desktop - Single or Multi-client?
* Scale - DAU
* message size limit
* e2e encryption?
* Chat history retention?

### Basic Features 

* 1 on 1 Chat -> low delivery latency
* Small Group Chat
* Online Status
* Multiple Device Support
* Push Notifications

### Proposal

#### Chat Server between Client

Sender -message-> Chat Service -message-> Receiver

Why not http with Keep-Alive(to avoid TCP handshakes) ??
HTTP is client initiated, we can send message from Sender to Receiver.[Facebook used http initially]

However we cannot send message from server to client.

There are ways of implementing server initiated connection ->

1. Polling - Client Periodically asks the server if message is available. It consumes resources where majority time the response would be empty.
2. Long Polling - Client holds the connection open until there are new messages or timeout.
Issue1 - Server and receiver many not connect to same chat server. 
Issue2 - Server does not know if client is disconnected.
Issue3 - For users who dont chat much .. long polling still makes periodic connections.
3. Websocket 

Websocket - [Common Solution for Sending asynchronous updates from server to client]
* bi-directional
* Persistent
* Starts life as http and cap be upgraded to Websocket.
* Will work with Firewalls - as they use 80/443

Downside

* Efficient connection management - As websockets connections are persistent.

### High Level Design

3 categories 

1. Stateless
2. Stateful
3. 3rd Party Integration

![Design](https://github.com/ashishranjandev/interview-wiki/blob/master/System-Design/chat-applications/chat.png)

* Chat Servers - message sending/receiving.
* Presence Servers - manage online/offline status
* API Servers - everything else i.e. user login, signup, change profile, etc
* Notification servers - send push notifications.
* Key-Value Store - store chat history. Helps get chat when user comes online.

#### Stateless Services

Services like login, signup, user profile, etc. These services will be behind load balancer.
Most important - **Service Discovery** - It gives the client a list of DNS host names of chat servers that the client could connect to.

#### Stateful Services

Chat Service - Client would not switch the chat server as long as the server is still available. 
Service Discovery coordinates to avoid server overloading.

#### Third Party Integration - Push notification Integration

### Scalability

Limiting Factor - Number of concurrent connections that a server can handle.

#### Storage 

Two types of Data -

1. Generic - User profile, settings, friend list. - Need Robust and Reliable database - RDBMS with sharding and replication would do.
2. Chat history data - 

#### Chat History Data - RW Pattern

* Amount of data is huge
* Users might request random data
* R/W ratio is 1:1

We select **Key-Store Database** based on features - 
* Easy Horizontal Scaling
* low latency to access data
* RDBMS cannot handle log tail data very well as when indexes grow .. random access is very expensive.
* Already used by famous chat applications. Facebook - HBase, Discord - Cassandra

### Data Model

|message ||
|-|-|
|message_id| bigint|
|message_from| bigint|
|message_to| bigint|
|content| text|
|created_at| timestamp|


|group_message ||
|-|-|
|message_id| bigint|
|channel_id| bigint|
|user_id| bigint|
|content| text|
|created_at| timestamp|

message_id requirements:

* unique
* sortable by time

Solutions:
* Global 64-bit sequence number generator - Snowflake
* local sequence number generator - we can have local generator as it needs to be unique just for channel

### Flows in the System

#### Service Discovery

Responsibility - e.g. Apache Zookeeper

* recommend best chat server for a client on criteria like geolocation, server capacity
* registers all the servers and picks the best chat server for a client based on a criteria.

![login](https://github.com/ashishranjandev/interview-wiki/blob/master/System-Design/chat-applications/login.png)

#### Message Flows

![message_flow](https://github.com/ashishranjandev/interview-wiki/blob/master/System-Design/chat-applications/login.png)

#### Synchronisation Across Devices


* All Devices are connected to same chat server.
* All Devices maintain a variable curr_max_message_id -> latest message id on the device
* new message if message_id > curr_max_message_id


#### Small Group Chat flow

**We Chat follows this** - limits people in groups to 500
When user A sends a message in a group -> Message is copied to each group member's message sync queue.

* It is useful as user needs to check only their message queue for  new message
* If group is small, storing a copy in each recipient's inbox is not too expensive.

#### Online Presence

##### When user logs in we can mark the user as online

##### When user logs out -> we can mark user as offline

##### User disconnection

We can't make user offline every time websocket connection is lost -> As internet connections are not reliable marking user online/offline every-time will put load on presence servers -> bad user experience.

Solution: 

* HeartBeat Mechanism with a threshold
* Online Status Fanout
Presence servers use a publish-subscribe model, in which each friend pair maintains a channel. 
When user A's online status changes, it publishes the events to every channel e.g. A-B, A-C, A-D.
So every friend will get online/offline status update. (Works for Small groups e.g. around 500)




### Components

* Chat Servers
* Presence Servers
* Push notifications
* Key-Value Stores
* API Servers

Additional Topics

* Support Media Files - Since size is huge. We need to consider -> Compression, cloud storage and thumbnails.
* E2E Encryption
* Caching messages
* Improve load time - Slack uses geo distributed network to cache user's data, channels, etc.

Error Handling - 
1. If chat server goes offline. Service Discovery will give new servers.
2. Message Retry and Queuing.









