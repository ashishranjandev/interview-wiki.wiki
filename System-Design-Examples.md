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

When tasked with designing a Hotel Reservation Platform with multiple hotel providers, you’ll need to cover both High-Level Design (HLD) and Low-Level Design (LLD). Below is a step-by-step guide to how you might approach and answer this question in a whiteboarding session:

### 1. **Understand the Requirements**
   - **Functional Requirements:**
     - Users should be able to search for hotels based on various criteria (location, date, price, etc.).
     - Users can book rooms through the platform.
     - The platform aggregates data from multiple hotel providers (e.g., Hilton, Marriott, etc.).
     - The platform should handle cancellations, modifications, and payment processing.
     - Users should receive confirmation and booking details via email/SMS.
   - **Non-Functional Requirements:**
     - Scalability: Should support millions of users and thousands of hotel providers.
     - Availability: The platform should have high availability (99.99% uptime).
     - Performance: Search results should be fast, with low latency.
     - Security: Payment processing and user data must be secure.

### 2. **High-Level Design (HLD)**
   - **System Components:**
     - **User Interface (UI):** Web and Mobile apps for users to interact with the platform.
     - **API Gateway:** Acts as the entry point for all client requests and routes them to the appropriate services.
     - **Hotel Aggregator Service:**
       - Collects and normalizes data from various hotel providers.
       - Handles API calls to different hotel providers.
       - Manages rate limits and retries in case of provider API failures.
     - **Search Service:**
       - Indexes hotel data for efficient search queries.
       - Provides filters and sorting mechanisms.
     - **Booking Service:**
       - Manages booking logic, availability checks, and transaction management.
       - Interfaces with hotel providers to confirm reservations.
     - **Payment Service:**
       - Handles payment processing using third-party payment gateways.
       - Supports multiple payment methods.
     - **Notification Service:**
       - Sends confirmation emails/SMS to users.
     - **User Management Service:**
       - Manages user profiles, authentication, and authorization.
     - **Database:**
       - Stores user data, booking history, hotel data, etc.
     - **Cache:**
       - Caches frequently accessed data (e.g., search results, hotel details) to improve performance.
     - **Logging and Monitoring:**
       - Centralized logging for debugging and monitoring (e.g., ELK stack).

   - **Architectural Style:**
     - **Microservices Architecture:** Each service (e.g., Search, Booking, Payment) operates independently and communicates via APIs.
     - **Load Balancing:** Distribute incoming traffic across multiple instances of services.
     - **Data Consistency:** Use eventual consistency where possible, strong consistency where needed (e.g., booking confirmations).

   - **Data Flow:**
     1. **Search Request:** User enters search criteria -> Request hits API Gateway -> Forwarded to Search Service -> Search Service queries Cache/Database -> Results returned to the user.
     2. **Booking Request:** User selects a hotel and proceeds to book -> Request hits API Gateway -> Forwarded to Booking Service -> Booking Service interacts with Hotel Provider and Payment Service -> Confirmation sent to user.

### 3. **Low-Level Design (LLD)**
   - **ER Diagram:**
     - **Entities:**
       - **User:** `user_id`, `name`, `email`, `phone`, `password`, `payment_info`
       - **Hotel:** `hotel_id`, `name`, `location`, `rating`, `amenities`
       - **Room:** `room_id`, `hotel_id`, `room_type`, `price`, `availability`
       - **Booking:** `booking_id`, `user_id`, `hotel_id`, `room_id`, `check_in_date`, `check_out_date`, `status`
       - **Payment:** `payment_id`, `user_id`, `booking_id`, `amount`, `payment_status`
     - **Relationships:**
       - `User` has many `Bookings`.
       - `Hotel` has many `Rooms`.
       - `Booking` has one `Payment`.

   - **Class Diagram:**
     - **Classes:**
       - `User`, `Hotel`, `Room`, `Booking`, `Payment`, `Notification`, `SearchService`, `BookingService`, `PaymentService`, `HotelAggregatorService`
     - **Methods:**
       - `User`: `login()`, `register()`, `updateProfile()`
       - `BookingService`: `createBooking()`, `cancelBooking()`, `modifyBooking()`
       - `SearchService`: `searchHotels()`
       - `PaymentService`: `processPayment()`
       - `HotelAggregatorService`: `getAvailableRooms()`
     - **Associations:**
       - A `User` can make multiple `Bookings`.
       - A `Booking` involves one `Payment`.
       - `HotelAggregatorService` is associated with multiple hotel providers.

   - **Sequence Diagram:**
     - **Booking Flow:**
       1. User searches for hotels -> SearchService retrieves results.
       2. User selects hotel -> BookingService checks room availability via HotelAggregatorService.
       3. BookingService confirms booking -> PaymentService processes payment.
       4. Confirmation sent to user -> NotificationService sends confirmation.

   - **Data Flow Diagram (DFD):**
     - **Level 0 (Context Diagram):**
       - Show the interaction between users, hotel providers, and the system.
     - **Level 1 (Detailed DFD):**
       - Break down how data flows between components (e.g., how a booking request flows through the API Gateway, Booking Service, and Payment Service).

### 4. **Scalability Considerations**
   - **Database Sharding:** Split large databases across multiple servers to handle scale.
   - **Caching:** Use Redis/Memcached to cache frequently accessed data like search results.
   - **Load Balancing:** Use round-robin or least-connections load balancing to distribute traffic.
   - **Asynchronous Processing:** Use message queues (e.g., Kafka) for tasks like sending notifications to avoid blocking operations.

### 5. **Security Considerations**
   - **Authentication/Authorization:** Use OAuth 2.0 for secure API access.
   - **Data Encryption:** Encrypt sensitive data (e.g., user payment details).
   - **API Rate Limiting:** Prevent abuse by limiting the number of API requests per user.

### 6. **Conclusion**
   - Summarize how your design meets the functional and non-functional requirements.
   - Discuss potential challenges, such as handling surge traffic, and how your design addresses them.

This detailed approach covers both the high-level architecture and the lower-level details that demonstrate your understanding of how to build a scalable and reliable Hotel Reservation Platform.

Creating multiple mermaid diagrams can be done by structuring them step by step for the various components of the Hotel Reservation Platform. Here’s how you might write them:

### 1. **ER Diagram**

```mermaid
erDiagram
    USER {
        int user_id PK
        string name
        string email
        string phone
        string password
        string payment_info
    }
    HOTEL {
        int hotel_id PK
        string name
        string location
        float rating
        string amenities
    }
    ROOM {
        int room_id PK
        int hotel_id FK
        string room_type
        float price
        boolean availability
    }
    BOOKING {
        int booking_id PK
        int user_id FK
        int hotel_id FK
        int room_id FK
        date check_in_date
        date check_out_date
        string status
    }
    PAYMENT {
        int payment_id PK
        int user_id FK
        int booking_id FK
        float amount
        string payment_status
    }

    USER ||--o{ BOOKING: "makes"
    HOTEL ||--o{ ROOM: "has"
    ROOM ||--o{ BOOKING: "is booked in"
    BOOKING ||--o| PAYMENT: "has payment"
```

### 2. **Class Diagram**

```mermaid
classDiagram
    class User {
        +int user_id
        +string name
        +string email
        +string phone
        +string password
        +string payment_info
        +login()
        +register()
        +updateProfile()
    }

    class Hotel {
        +int hotel_id
        +string name
        +string location
        +float rating
        +string amenities
    }

    class Room {
        +int room_id
        +string room_type
        +float price
        +boolean availability
    }

    class Booking {
        +int booking_id
        +int user_id
        +int hotel_id
        +int room_id
        +date check_in_date
        +date check_out_date
        +string status
        +createBooking()
        +cancelBooking()
        +modifyBooking()
    }

    class Payment {
        +int payment_id
        +int user_id
        +int booking_id
        +float amount
        +string payment_status
        +processPayment()
    }

    class SearchService {
        +searchHotels()
    }

    class BookingService {
        +createBooking()
        +cancelBooking()
        +modifyBooking()
    }

    class PaymentService {
        +processPayment()
    }

    class HotelAggregatorService {
        +getAvailableRooms()
    }

    User -- Booking
    Hotel -- Room
    Room -- Booking
    Booking -- Payment
    SearchService <|-- BookingService
    BookingService <|-- PaymentService
    BookingService <|-- HotelAggregatorService
```

### 3. **Sequence Diagram: Booking Flow**

```mermaid
sequenceDiagram
    participant User
    participant API Gateway
    participant SearchService
    participant BookingService
    participant PaymentService
    participant HotelAggregatorService
    participant NotificationService

    User ->> API Gateway: Search for hotels
    API Gateway ->> SearchService: Forward search request
    SearchService -->> API Gateway: Return search results
    API Gateway -->> User: Display search results

    User ->> API Gateway: Select hotel and book room
    API Gateway ->> BookingService: Forward booking request
    BookingService ->> HotelAggregatorService: Check room availability
    HotelAggregatorService -->> BookingService: Room available
    BookingService ->> PaymentService: Process payment
    PaymentService -->> BookingService: Payment successful
    BookingService -->> API Gateway: Booking confirmed
    API Gateway -->> User: Display booking confirmation
    BookingService ->> NotificationService: Send booking confirmation
    NotificationService -->> User: Confirmation received
```

### 4. **Data Flow Diagram (Level 1)**

```mermaid
flowchart TD
    subgraph User Interface
        A[User] -->|Search Request| B[API Gateway]
        B --> C[Search Service]
        C -->|Search Results| B
        B -->|Display Results| A
    end

    subgraph Booking Process
        A -->|Booking Request| D[Booking Service]
        D --> E[Hotel Aggregator Service]
        E -->|Check Availability| D
        D --> F[Payment Service]
        F -->|Payment Success| D
        D -->|Confirm Booking| B
        B --> A
    end

    subgraph Notifications
        D --> G[Notification Service]
        G -->|Send Confirmation| A
    end
```

These diagrams should help visualize the design of the Hotel Reservation Platform. If you need specific customizations or further details, feel free to ask!

### Handling Overbooking

When multiple hotel aggregators (such as your platform and others like Booking.com, Expedia, etc.) list the same hotel rooms, there is a possibility of **overbooking**, where the same room gets booked simultaneously on different platforms. To handle this scenario effectively and ensure a seamless user experience, several strategies and mechanisms are employed in the industry.

Let's delve into how aggregators handle such situations:

---

## **1. Real-Time Inventory Management**

### **a. Direct Integration with Hotel Systems**

- **Description:**
  - Aggregators integrate directly with the hotel's **Property Management System (PMS)** or **Central Reservation System (CRS)** through APIs.
  - This allows for **real-time access** to inventory data, ensuring that the availability status is always current.

- **Process Flow:**
  1. **Search Query:**
     - User searches for available rooms on the aggregator's platform.
     - The aggregator sends a real-time API request to the hotel's PMS/CRS.
  2. **Availability Check:**
     - PMS/CRS responds with current availability and pricing.
  3. **Booking Request:**
     - When a user proceeds to book, another API call is made to confirm availability and lock the room.
  4. **Confirmation:**
     - Upon successful booking, the PMS/CRS updates its inventory, and confirmation is sent back to the aggregator and user.

- **Advantages:**
  - **Accuracy:** Minimizes chances of overbooking due to up-to-the-minute data.
  - **Efficiency:** Immediate confirmation enhances user trust and experience.

- **Challenges:**
  - **Technical Integration:** Requires robust and consistent APIs from hotels.
  - **Latency:** Network delays can still cause rare conflicts if two bookings occur simultaneously.

### **b. Use of Channel Managers**

- **Description:**
  - **Channel Managers** act as intermediaries between hotels and multiple distribution channels (aggregators).
  - They **synchronize inventory** across all platforms instantly whenever a booking is made.

- **Process Flow:**
  1. **Inventory Distribution:**
     - Hotels load their room inventory into the Channel Manager.
     - Channel Manager distributes this information to all connected aggregators.
  2. **Booking Update:**
     - When a booking occurs on any platform, the Channel Manager immediately updates availability across all channels.
  3. **Conflict Prevention:**
     - Rapid updates prevent other platforms from displaying outdated availability.

- **Advantages:**
  - **Centralized Control:** Hotels manage all channels from one place.
  - **Speed:** Immediate updates reduce overbooking risks significantly.
  - **Scalability:** Easy to add or remove distribution channels.

- **Challenges:**
  - **Reliance on Channel Manager's Performance:** Any delays or downtime can affect all connected platforms.
  - **Costs:** Hotels may incur additional costs for using Channel Manager services.

---

## **2. Implementing Temporary Holds (Locking Mechanisms)**

- **Description:**
  - When a user selects a room to book, the system places a **temporary hold** on that room for a short duration (e.g., 5-15 minutes).
  - This hold prevents others from booking the same room during the checkout process.

- **Process Flow:**
  1. **Room Selection:**
     - User selects a room to book.
  2. **Hold Placement:**
     - The aggregator's system requests a hold from the hotel's PMS/CRS or Channel Manager.
     - The room is marked as temporarily unavailable on all platforms.
  3. **Checkout Completion:**
     - If the user completes the booking within the hold period, the hold converts into a confirmed booking.
  4. **Hold Expiration:**
     - If the user abandons the booking, the hold expires, and the room becomes available again.

- **Advantages:**
  - **Reduces Race Conditions:** Ensures that once a user initiates booking, the room isn't double-booked.
  - **Improves User Experience:** Users aren't likely to face disappointments during checkout.

- **Challenges:**
  - **Abandoned Holds:** Frequent abandoned holds can temporarily reduce available inventory unnecessarily.
  - **Complexity:** Requires precise timing mechanisms and synchronization.

---

## **3. Confirmation Steps with Hotel Providers**

- **Description:**
  - Bookings are **tentative** until confirmed by the hotel or central system.
  - The aggregator sends a booking request and waits for explicit confirmation before notifying the user.

- **Process Flow:**
  1. **Booking Request:**
     - User submits a booking request.
  2. **Provider Confirmation:**
     - Aggregator forwards the request to the hotel’s system.
     - Hotel confirms availability and accepts the booking.
  3. **User Notification:**
     - Upon confirmation, the aggregator notifies the user and finalizes the booking.
  4. **Handling Rejections:**
     - If the hotel rejects due to unavailability, the aggregator informs the user and may suggest alternatives.

- **Advantages:**
  - **Ensures Accuracy:** Only confirmed bookings are processed.
  - **Flexibility:** Allows handling edge cases and offering alternatives smoothly.

- **Challenges:**
  - **Delay in Confirmation:** User experience may be affected if confirmation takes too long.
  - **Complexity in User Flow:** Requires clear communication to users about tentative status.

---

## **4. Inventory Allocation and Deduplication**

- **Description:**
  - Hotels allocate specific room inventories to different aggregators.
  - Each aggregator manages its allocated inventory independently.

- **Process Flow:**
  1. **Inventory Distribution:**
     - Hotels decide the number of rooms to allocate to each platform.
  2. **Independent Management:**
     - Aggregators manage their inventory; overbooking within allocated units is minimized.
  3. **Real-Time Adjustments:**
     - Hotels adjust allocations based on demand and availability.

- **Advantages:**
  - **Isolation:** Issues in one aggregator don't affect others.
  - **Control:** Hotels can prioritize channels based on performance.

- **Challenges:**
  - **Inefficient Utilization:** Rooms may remain unsold on one platform while in demand on another.
  - **Manual Adjustments:** Requires active management to rebalance allocations.

---

## **5. Overbooking Policies and Compensation**

- **Description:**
  - Despite best efforts, overbookings can occur. Clear policies help manage and rectify such situations.

- **Strategies:**
  - **Alternate Accommodation:** Provide customers with comparable or better accommodation at no extra cost.
  - **Compensation:** Offer discounts, vouchers, or refunds to affected customers.
  - **Priority Handling:** Establish protocols to quickly resolve overbooking incidents.

- **Process Flow:**
  1. **Detection:**
     - System identifies overbooking situation during confirmation.
  2. **Resolution:**
     - Automated or manual processes find alternatives or compensate the user.
  3. **Communication:**
     - Immediate and transparent communication with the customer about the issue and resolution.

- **Advantages:**
  - **Customer Satisfaction:** Proactive handling maintains trust and satisfaction.
  - **Reputation Management:** Minimizes negative impact on brand reputation.

- **Challenges:**
  - **Cost Implications:** Alternatives and compensations can be costly.
  - **Logistical Complexity:** Finding suitable alternatives promptly can be challenging.

---

## **6. Use of Consistency Models**

### **a. Strong Consistency**

- **Description:**
  - Ensures that all users see the same data at all times.
  - Necessary for critical operations like booking to prevent conflicts.

- **Implementation:**
  - **Transactional Systems:** Use ACID-compliant transactions to ensure atomicity and consistency.
  - **Distributed Locks:** Implement locking mechanisms during booking operations.

- **Advantages:**
  - **Reliability:** Minimizes conflicts and errors in booking.
  - **Data Integrity:** Maintains accurate and up-to-date information.

- **Challenges:**
  - **Performance Overhead:** May introduce latency due to synchronization.
  - **Scalability:** More complex to scale across distributed systems.

### **b. Eventual Consistency**

- **Description:**
  - Allows for temporary discrepancies but ensures data consistency over time.
  - Suitable for less critical operations like updating user reviews or profiles.

- **Implementation:**
  - **Asynchronous Updates:** Changes propagate through the system over time.
  - **Conflict Resolution:** Mechanisms to resolve data conflicts when they arise.

- **Advantages:**
  - **Performance:** Lower latency and higher throughput.
  - **Scalability:** Easier to scale across distributed systems.

- **Challenges:**
  - **Temporary Inconsistencies:** Not suitable for critical operations like real-time booking.

---

## **7. Caching Strategies with Invalidation**

- **Description:**
  - Use of caches to store frequently accessed data like hotel information.
  - Implement **cache invalidation** or **refresh mechanisms** to ensure data remains current.

- **Process Flow:**
  1. **Data Retrieval:**
     - Fetch data from cache for quick access.
  2. **Update Mechanism:**
     - When a booking occurs, immediately update or invalidate relevant cache entries.
  3. **Fallback:**
     - On cache miss or invalid data, fetch fresh data from the source.

- **Advantages:**
  - **Performance:** Faster response times for users.
  - **Reduced Load:** Less frequent direct access to the database or external APIs.

- **Challenges:**
  - **Stale Data Risk:** Potential for outdated information leading to overbooking.
  - **Complexity:** Requires efficient invalidation and update strategies.

---

## **8. Monitoring and Alerting Systems**

- **Description:**
  - Implement real-time monitoring to detect and respond to overbooking incidents promptly.

- **Components:**
  - **Monitoring Tools:** Track booking confirmations, failures, and discrepancies.
  - **Alerting Mechanisms:** Notify support teams immediately upon detecting issues.
  - **Analytics:** Analyze booking patterns to predict and prevent potential conflicts.

- **Advantages:**
  - **Proactive Issue Resolution:** Quick detection leads to faster resolution.
  - **Continuous Improvement:** Data-driven insights help refine systems and processes.

- **Challenges:**
  - **Resource Intensive:** Requires investment in tools and personnel.
  - **Complexity:** Needs sophisticated systems to process and interpret large volumes of data.

---

## **Summary**

To effectively handle scenarios where the same hotel room could be booked on different aggregators simultaneously, implementing a combination of the above strategies is essential:

- **Real-Time Synchronization:** Through direct integrations and channel managers to maintain up-to-date inventory.
- **Transactional Booking Processes:** Utilizing strong consistency models and temporary holds during booking transactions.
- **Robust Error Handling:** Establishing clear protocols for handling overbooking, including customer compensation and alternative arrangements.
- **Efficient Caching with Invalidation:** Balancing performance and data accuracy through smart caching strategies.
- **Monitoring and Analytics:** Continuous monitoring to detect issues early and improve system reliability over time.

**Designing the system** with these considerations ensures high reliability, customer satisfaction, and scalability, even as the platform integrates with numerous hotel providers and handles high volumes of bookings.

---

**Visual Diagram Suggestion:**

While creating mermaid diagrams for each of these components would be extensive, here's an example of a **Sequence Diagram** illustrating the booking process with real-time availability check and confirmation:

### **Sequence Diagram: Booking Process with Real-Time Availability Check**

```mermaid
sequenceDiagram
    participant User
    participant AggregatorPlatform
    participant ChannelManager
    participant HotelPMS
    participant PaymentGateway
    participant NotificationService

    User->>AggregatorPlatform: Search for hotels
    AggregatorPlatform->>ChannelManager: Fetch available hotels
    ChannelManager->>HotelPMS: Request current availability
    HotelPMS-->>ChannelManager: Return available rooms
    ChannelManager-->>AggregatorPlatform: Provide available hotels
    AggregatorPlatform-->>User: Display search results

    User->>AggregatorPlatform: Select room and proceed to book
    AggregatorPlatform->>ChannelManager: Place hold on selected room
    ChannelManager->>HotelPMS: Request to hold room
    HotelPMS-->>ChannelManager: Confirm hold
    ChannelManager-->>AggregatorPlatform: Hold confirmed

    AggregatorPlatform->>PaymentGateway: Process payment
    PaymentGateway-->>AggregatorPlatform: Payment successful

    AggregatorPlatform->>ChannelManager: Confirm booking
    ChannelManager->>HotelPMS: Finalize booking
    HotelPMS-->>ChannelManager: Booking confirmed
    ChannelManager-->>AggregatorPlatform: Booking confirmed

    AggregatorPlatform->>NotificationService: Send booking confirmation
    NotificationService-->>User: Booking confirmation sent
```

This sequence diagram demonstrates how the system interacts with various components to ensure that room availability is accurately maintained across multiple platforms, preventing overbooking scenarios.

---

**Closing Note:**
Implementing such robust systems requires careful planning, effective integration with external services, and continuous monitoring to handle edge cases efficiently. Employing these strategies helps maintain trust and reliability, which are crucial for the success of any hotel reservation platform.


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


## Log/Media Storage System

Here’s a more detailed architecture for the **Log/Media Storage System**, broken down into logical components with expanded functionality and diagrams.

---

### **Detailed Architecture Overview**

#### **1. Components**
1. **Ingestion Layer**:
   - Handles data intake from multiple sources (APIs, CSV uploads, event streams).
   - Performs validation and deduplication.
   - Pushes data to a message broker (e.g., Kafka).

2. **Processing Layer**:
   - Workers process data from the message broker.
   - Performs transformations, enrichments, and deduplication checks.
   - Stores metadata in a relational or NoSQL DB and media/log files in object storage.

3. **Storage Layer**:
   - **Metadata Storage**: Stores structured metadata in PostgreSQL or MongoDB.
   - **File Storage**: Stores large log/media files in distributed object storage like AWS S3.

4. **Indexing and Query Layer**:
   - Indexes metadata for search functionality using Elasticsearch.
   - Provides APIs to search, filter, and retrieve logs/media efficiently.

5. **Monitoring & Observability**:
   - Tracks system health and performance using tools like Prometheus and Grafana.

---

### **Expanded System Diagram**

```mermaid
graph TD
    subgraph Ingestion Layer
        A[API Gateway] --> B[Ingestion Services]
        C[CSV Uploader] --> B
        D[Event Listeners] --> B
    end
    B --> E[Message Broker (Kafka)]
    E --> F[Processing Workers]
    
    subgraph Processing Layer
        F --> G[Metadata DB]
        F --> H[Object Storage]
        F --> I[Search Index (Elasticsearch)]
    end

    subgraph Query Layer
        J[Query API] --> I
        J --> G
        J --> H
    end

    subgraph Monitoring & Logging
        K[Monitoring Services] --> B
        K --> F
        K --> J
    end
```

---

### **Component Details**

#### **Ingestion Layer**
- **API Gateway**: Serves as the single entry point for APIs (REST/GraphQL) and routes requests to the ingestion services.
- **CSV Uploader**: Allows users to upload bulk data in CSV format, which is parsed and normalized before being pushed to Kafka.
- **Event Listeners**: Consumes real-time event streams from systems like RabbitMQ or IoT devices and forwards normalized data to Kafka.

#### **Message Broker**
- **Kafka**: Decouples ingestion from processing, providing scalability and reliability. Supports partitioning for high throughput.

---

#### **Processing Layer**
1. **Workers**:
   - **Deduplication**: Generates hashes from source, timestamp, and content to identify duplicates.
   - **Enrichment**: Adds metadata like processing time, source system, and custom tags.
   - **Validation**: Ensures the data adheres to schema requirements.
   - **Transformation**: Converts media files (e.g., resizing images, extracting thumbnails).

2. **Database**:
   - Relational DB (PostgreSQL) for structured metadata.
   - Uses indexing for efficient filtering (e.g., department, source).

3. **Object Storage**:
   - Stores raw log/media files.
   - Uses versioning for updates and redundancy for reliability.

4. **Search Index**:
   - Elasticsearch provides fast search and filter capabilities.
   - Metadata fields like `source`, `tags`, and `timestamp` are indexed.

---

#### **Query Layer**
- **Query API**:
  - Accepts user queries for logs/media.
  - Supports filters like `date range`, `source`, and `tags`.
  - Uses paginated responses to optimize performance.

---

### **Detailed Sequence Diagram**
#### Ingestion Flow
```mermaid
sequenceDiagram
    participant Client
    participant API Gateway
    participant Ingestion Service
    participant Kafka
    participant Processing Worker
    participant Metadata DB
    participant Object Storage
    participant Search Index
    
    Client->>API Gateway: Send data (API/CSV/Event)
    API Gateway->>Ingestion Service: Forward data
    Ingestion Service->>Kafka: Push data to topic
    Kafka->>Processing Worker: Consume data
    Processing Worker->>Metadata DB: Store metadata
    Processing Worker->>Object Storage: Store raw file
    Processing Worker->>Search Index: Index metadata
    Processing Worker->>Kafka: Acknowledge message
```

---

#### Query Flow
```mermaid
sequenceDiagram
    participant User
    participant Query API
    participant Search Index
    participant Metadata DB
    participant Object Storage
    
    User->>Query API: Search for logs/media
    Query API->>Search Index: Search metadata
    Search Index->>Query API: Return matching metadata
    Query API->>Object Storage: Fetch raw files (if requested)
    Query API->>User: Return search results
```

---

### **Database Schema**

#### **1. Metadata DB (PostgreSQL)**:
```sql
CREATE TABLE logs (
    id SERIAL PRIMARY KEY,
    source VARCHAR(255),
    timestamp TIMESTAMP NOT NULL,
    log_message TEXT,
    metadata JSONB,
    hash VARCHAR(255) UNIQUE NOT NULL
);

CREATE TABLE media (
    id SERIAL PRIMARY KEY,
    source VARCHAR(255),
    timestamp TIMESTAMP NOT NULL,
    file_name VARCHAR(255),
    metadata JSONB,
    storage_url VARCHAR(255) UNIQUE NOT NULL,
    hash VARCHAR(255) UNIQUE NOT NULL
);
```

#### **2. Search Index (Elasticsearch)**:
```json
{
  "mappings": {
    "properties": {
      "source": { "type": "keyword" },
      "timestamp": { "type": "date" },
      "tags": { "type": "keyword" },
      "log_message": { "type": "text" },
      "metadata": { "type": "object" }
    }
  }
}
```

---

### **Low-Level Algorithms**

#### Deduplication
```java
String generateHash(String source, String logMessage, String timestamp) {
    String input = source + logMessage + timestamp;
    return Hashing.sha256().hashString(input, StandardCharsets.UTF_8).toString();
}
```

#### Query Handling
```java
public List<Log> searchLogs(String keyword, String source, Date startDate, Date endDate) {
    BoolQueryBuilder query = QueryBuilders.boolQuery()
        .must(QueryBuilders.matchQuery("log_message", keyword))
        .filter(QueryBuilders.termQuery("source", source))
        .filter(QueryBuilders.rangeQuery("timestamp").gte(startDate).lte(endDate));
    
    SearchResponse response = elasticsearchClient.search(
        new SearchRequest("logs").source(new SearchSourceBuilder().query(query))
    );
    return parseResponse(response);
}
```

#### File Storage
```java
public String uploadFile(String fileName, InputStream fileStream) {
    String storagePath = "s3://bucket-name/" + UUID.randomUUID().toString() + "-" + fileName;
    s3Client.putObject(new PutObjectRequest(storagePath, fileStream));
    return storagePath;
}
```

---

### **Scaling and Optimizations**
- **Ingestion Scaling**:
  - Scale horizontally by adding more ingestion services and Kafka partitions.
- **Processing Optimization**:
  - Use batch processing to reduce individual write operations.
- **Search Index Tuning**:
  - Shard Elasticsearch index based on high-cardinality fields like `source`.
- **Storage Optimization**:
  - Use lifecycle policies in object storage to move older files to cheaper storage tiers.

## Payments

To design a **payment system**, we need to address the requirements systematically while ensuring scalability, reliability, and fault tolerance. Below, I’ll break down the **architecture**, **database schema**, and key considerations for both functional and non-functional requirements. I'll also incorporate diagrams for better visualization.

---

### **System Architecture**

#### **High-Level Design**
1. **API Gateway**
   - Entry point for external systems to interact with the payment system.
   - Routes incoming requests to appropriate services (e.g., Payment Processing, Configuration Service).

2. **Configuration Service**
   - Manages hotel-level or global payment configurations.
   - Provides configuration data to the payment processing service.

3. **Payment Processing Service**
   - Core service that handles payment initiation and interaction with payment gateways.
   - Handles both synchronous and asynchronous communication with gateways.
   - Implements retry mechanisms and failure handling.

4. **Reconciliation Service**
   - Ensures consistency by reconciling payments during system outages or gateway failures.
   - Processes refunds or adjustments in cases of overcharges or partial payments.

5. **Fraud Detection and Risk Engine**
   - Detects blocked, insufficient funds, or fraudulent card usage.
   - Integrates with third-party fraud detection services.

6. **Payment Gateway Connector**
   - Abstracts the interaction with third-party gateways.
   - Supports multiple gateways for redundancy and load balancing.

7. **Database**
   - Stores payment transactions, configurations, and logs for auditing.

8. **Notification Service**
   - Notifies users about payment statuses, retries, or refunds.

---

#### **Detailed Architecture**
```mermaid
graph TD
    A[API Gateway] --> B[Configuration Service]
    A --> C[Payment Processing Service]
    B --> C
    C --> D[Payment Gateway Connector]
    D --> E[Primary Gateway]
    D --> F[Secondary Gateway]
    C --> G[Reconciliation Service]
    C --> H[Fraud Detection Engine]
    G --> I[Database]
    C --> I
    H --> I
    C --> J[Notification Service]
    G --> J
```

---

### **Database Schema**
We use an RDBMS (e.g., PostgreSQL) for strong consistency and indexing.

#### **Tables**
1. **Payments Table**
   - `id` (PK): Unique identifier for each payment.
   - `hotel_id`: Reference to the hotel for hotel-specific configurations.
   - `user_id`: Customer initiating the payment.
   - `amount`: Payment amount.
   - `currency`: Currency of the payment.
   - `status`: Payment status (`PENDING`, `SUCCESS`, `FAILED`, `REFUNDED`).
   - `payment_gateway_id`: Gateway used for the payment.
   - `created_at` and `updated_at`: Timestamps for record keeping.

2. **Configurations Table**
   - `hotel_id` (PK): Unique identifier for the hotel.
   - `gateway_priority`: Priority list of gateways.
   - `retry_policy`: Retry policies for failures (e.g., retry count, delay).
   - `webhook_url`: URL for async notifications.

3. **Fraud Checks Table**
   - `payment_id` (FK): Associated payment.
   - `is_fraudulent`: Boolean flag.
   - `reason`: Reason for flagging.

4. **Reconciliation Table**
   - `id` (PK): Unique identifier for reconciliation.
   - `payment_id` (FK): Associated payment.
   - `status`: `PENDING`, `COMPLETED`.
   - `remarks`: Details of reconciliation.

---

### **Handling Questions**

1. **Payment Configurations**
   - Store at the **hotel level** in the **Configurations Table** for flexibility.
   - Global fallback configurations can be applied when hotel-specific settings are unavailable.

2. **Interacting with the Payment Gateway**
   - **Async preferred:** Webhooks for status updates, reduces thread blocking.
   - **Sync for immediate operations:** Save responses and retry immediately if required.

3. **Latency with Third-Party Gateway**
   - **Sync:** Save response and retry immediately; ensure timeout mechanisms.
   - **Async:** Use webhooks and queue payment updates. Status updates are polled/retrieved asynchronously.

4. **Gateway Downtime**
   - **Retry logic:** Use exponential backoff and a retry queue.
   - **Failover mechanism:** Switch to secondary gateways.
   - **Reconciliation Service:** Periodically verify pending transactions with the gateway once it's back online.

5. **High Volume of Transactions**
   - Use sharded databases and distributed queues like **Kafka** to handle 2,000,000 transactions/day.
   - Implement rate-limiting at the API Gateway.

---

### **Soft Algorithms**

#### **Payment Processing (Async)**
1. Validate payment request using configurations.
2. Check fraud engine for risks.
3. Enqueue request to a processing queue (e.g., RabbitMQ or Kafka).
4. Send request to the primary gateway.
5. On webhook response:
   - Update the payment status in the database.
   - Trigger notifications.

#### **Retry Mechanism**
1. Use a retry queue for failed transactions.
2. Apply exponential backoff logic for retries.
3. Mark the transaction as `FAILED` after retry limits are exhausted.

#### **Reconciliation**
1. Fetch all `PENDING` payments.
2. Query the gateway or reconcile using webhook callbacks.
3. Update the status to `SUCCESS`, `FAILED`, or `REFUNDED`.
4. Trigger refund API if overcharges are detected.

---

### **Non-Functional Considerations**
1. **Highly Available:** 
   - Use active-active gateway configurations.
   - Deploy services across multiple regions.
2. **Write Heavy:** 
   - Optimize database writes with batching and sharding.
   - Use caching (e.g., Redis) for frequently accessed data.
3. **Low Latency Not Required:** 
   - Prioritize reliability over speed.
   - Use asynchronous processing where possible.


## Fraud Detection

Here’s how we can design a system for **bookings.com-like functionality**, addressing the requirements and constraints.

---

### **System Architecture**
We design the architecture to handle the following key components:
1. **Credit Card Validation**
   - API to check if a credit card is invalid or not.
   - Updates the fraud credit card list and notifies users with fraudulent bookings.

2. **Third-Party Gateway Integration**
   - Handles payment validation with external services (sync/async).

3. **Active Booking Updates**
   - Ensures fraudulent credit card usage triggers reservation status updates.

4. **Data Durability**
   - All updates to fraud credit cards and booking data are persisted reliably.

---

#### **High-Level System Components**
```mermaid
graph TD
    A[API Gateway] --> B[CC Validation Service]
    B --> C[Fraud Detection Service]
    B --> D[Third-Party Gateway Integration]
    C --> E[Fraud CC Database]
    C --> F[Active Reservations Service]
    F --> G[Bookings Database]
    G --> H[Notification Service]
```

---

### **Detailed Architecture**
#### **Key Components**
1. **API Gateway**
   - Acts as the entry point for all client requests.
   - Routes requests to the appropriate service (e.g., CC Validation, Booking Updates).

2. **Credit Card Validation Service**
   - Validates credit cards using rules and integration with a third-party gateway.
   - Flags invalid or fraudulent cards.

3. **Fraud Detection Service**
   - Compares incoming credit cards against the fraud database.
   - Updates the fraud database with newly detected fraud credit cards.

4. **Third-Party Gateway Integration**
   - Handles interaction with external payment gateways for validation.
   - Uses asynchronous communication (webhooks) to reduce latency.

5. **Active Reservations Service**
   - Updates the status of active reservations if fraudulent credit card usage is detected.

6. **Databases**
   - **Fraud CC Database:** Stores a list of all known fraudulent credit cards.
   - **Bookings Database:** Manages active bookings and their status.
   - **Encrypted CC Database:** Maps credit card IDs to their encrypted counterparts for secure storage.

7. **Notification Service**
   - Alerts users when reservations are updated due to fraud detection.

---

### **Storage and Throughput Considerations**
| **Component**           | **Data Volume**              | **Query Rate** |
|--------------------------|------------------------------|----------------|
| Fraud Credit Cards (T2)  | 320 MB (5 years)            | Low (< 10 QPS) |
| Active Bookings (T1)     | ~33 GB                      | High (Read/Write-heavy) |
| Encrypted CC (T3)        | ~16 GB                      | Medium (Read-heavy)     |

---

#### **Database Schema**
1. **Fraud_Credit_Cards**
   - `credit_card_id` (PK): Unique identifier.
   - `reason`: Reason for marking as fraud.
   - `created_at`: Timestamp of fraud detection.

2. **Bookings**
   - `reservation_id` (PK): Unique reservation ID.
   - `credit_card_id`: Associated credit card.
   - `check_in`: Check-in date.
   - `status`: Status of the reservation (`CONFIRMED`, `CANCELLED`, `FRAUD`).

3. **Encrypted_CC**
   - `credit_card_id` (PK): Unique identifier.
   - `encrypted_cc`: Encrypted credit card details.

---

### **Fault Tolerance and Availability**
1. **Highly Available**
   - Deploy services across multiple regions using load balancers.
   - Use multi-AZ databases for replication and failover.

2. **Low Latency**
   - Cache fraud CC checks using **Redis** or **Memcached** for fast reads.
   - Leverage asynchronous payment validation with webhooks to avoid blocking threads.

3. **Data Durability**
   - Use distributed databases (e.g., PostgreSQL, DynamoDB) with strong consistency for bookings.
   - Implement write-ahead logging (WAL) for durability.

---

### **Mermaid Diagrams**

#### **Credit Card Validation Flow**
```mermaid
graph TD
    A[API Gateway] --> B[CC Validation Service]
    B --> C{Fraud Check?}
    C -- Yes --> D[Fraud Detection Service]
    D --> E[Update Fraud DB]
    D --> F[Active Reservations Service]
    F --> G[Bookings Database]
    C -- No --> H[Third-Party Gateway]
    H --> I[Response to Client]
```

---

#### **Fraud Detection and Booking Update Flow**
```mermaid
graph TD
    A[Fraud Detection Service] --> B[Fraud CC Database]
    A --> C[Active Reservations Service]
    C --> D{Is Reservation Active?}
    D -- Yes --> E[Update Booking Status]
    D -- No --> F[Skip Update]
    E --> G[Bookings Database]
    G --> H[Notification Service]
```
## Sync with Partners

### Design for Syncing Room Availability with Partners

This system will manage room availability syncing across Online Travel Agencies (OTAs), ensuring fresh data and seamless availability handling under varying conditions, while also addressing potential outages and special constraints like the celebrity problem.

---

### **Core Functional Requirements and Design**

#### 1. **Sync Hotel Room Availability with OTAs**
- **Solution**: Use an event-driven architecture with **message queues** for asynchronous updates to partners.
- **Flow**:
  - Updates to availability are triggered by changes in the source system.
  - Changes are published to a queue (e.g., Kafka or RabbitMQ).
  - Each OTA subscribes to relevant events for processing.

---

#### 2. **Show Availability for a Hotel**
- **Solution**: Use a **read-optimized cache layer** (e.g., Redis) for fetching availability data by `hotel_id` and `date`.
- **Flow**:
  - On request, fetch data from the cache.
  - If unavailable, fetch from the database and update the cache.

---

#### 3. **Handle OTA Downtime**
- **Solution**: Implement a **retry mechanism** with exponential backoff.
- **Flow**:
  - If an OTA is down, mark it in a downtime registry.
  - Retry syncing at increasing intervals, but don't delay other OTA updates.

---

#### 4. **Solve Celebrity Problem**
- **Problem**: Handling high-profile bookings to prevent overexposure.
- **Solution**:
  - Use **special flagging** for high-profile customers in the system.
  - Sync availability for flagged rooms through a **separate queue** with stricter access controls.

---

#### 5. **Rate Limiter**
- **Solution**: Use a **rate-limiting service** (e.g., Redis with sliding window counters) to ensure compliance with OTA APIs.
- **Flow**:
  - Track request counts per partner in a rolling time window.
  - Throttle requests exceeding thresholds.

---

#### 6. **Handle Unavailability**
- **Solution**: Fallback mechanisms:
  - Serve cached data with an appropriate staleness warning.
  - Use historical patterns to estimate availability as a temporary measure.

---

### **Non-Functional Requirements**

1. **Data Freshness**:
   - Use **real-time event streams** for updates.
   - Use short-lived cache TTL (e.g., a few minutes) to avoid stale data.

2. **High Availability**:
   - Deploy the service in **multi-AZ clusters** with failover mechanisms.
   - Use replication in the database and message queues.

3. **Low Latency**:
   - Cache frequently accessed data (e.g., popular hotels).
   - Optimize read paths with indexes and denormalized data structures.

---

### **Traffic and Storage Considerations**

1. **Unique Platforms**: 1,500
2. **Partners**: 350,000
3. **Data**:
   - Availability per hotel: \(10^6\) hotels × \(10 \, \text{dates}\) × 64 bytes ≈ 640 MB per batch.
   - Cached availability: Store only hot data in Redis with eviction policies.

4. **QPS**:
   - Sync updates: Assume \(100 \, \text{QPS}\).
   - Read requests: \(10^4 \, \text{QPS}\) with caching.

---

### **System Architecture**

#### **Components**

1. **API Gateway**:
   - Handles incoming availability sync and query requests.
   - Performs basic rate limiting.

2. **Availability Sync Service**:
   - Processes room availability updates.
   - Publishes changes to the **Message Queue** for partner-specific updates.

3. **Availability Query Service**:
   - Reads from the cache or database for availability data.

4. **Cache Layer**:
   - Stores frequently accessed availability data (e.g., Redis).

5. **Database**:
   - Stores all availability data.
   - Partitioned by hotel and date for efficient querying.

6. **Message Queue**:
   - Manages update distribution to OTAs (e.g., Kafka).

7. **Rate Limiter**:
   - Enforces OTA-specific rate limits.

---

### **Mermaid Diagrams**

#### **High-Level Architecture**
```mermaid
graph TD
    A[API Gateway] --> B[Availability Sync Service]
    B --> C[Cache Layer (Redis)]
    B --> D[Database (PostgreSQL)]
    B --> E[Message Queue (Kafka)]
    E --> F[Partner Sync Workers]
    G[Availability Query Service] --> C
    G --> D
```

---

#### **Availability Sync Workflow**
```mermaid
sequenceDiagram
    participant Source as Source System
    participant Sync as Sync Service
    participant MQ as Message Queue
    participant Partner as Partner OTA
    Source->>Sync: Trigger room availability update
    Sync->>MQ: Publish availability change
    MQ->>Partner: Notify with availability data
    Partner->>MQ: ACK/Retry on failure
```

---

#### **Availability Query Workflow**
```mermaid
sequenceDiagram
    participant User as User
    participant API as Query API
    participant Cache as Cache Layer
    participant DB as Database
    User->>API: Request availability (hotel_id, date)
    API->>Cache: Lookup availability
    Cache-->>API: Cache hit? Return result
    API->>DB: On cache miss, query DB
    DB-->>API: Return availability
    API-->>User: Respond with availability
    API->>Cache: Update cache with result
```

---

### **Scaling and Fault Tolerance**

1. **Caching**:
   - Use **Redis Cluster** for horizontal scaling.
   - Evict stale data to manage memory efficiently.

2. **Database Sharding**:
   - Partition by `hotel_id` to distribute load across nodes.

3. **Retry Logic**:
   - Exponential backoff for OTA failures.

4. **Rate Limiting**:
   - Throttle requests using Redis or NGINX rate limiters.

5. **High Availability**:
   - Deploy services and queues in multiple regions.
   - Use circuit breakers for OTA API integrations.

## Design Messaging

### **Design for Messaging Systems**

This design facilitates sending messages related to creation, modification, and cancellation events to partners, while maintaining configurations for communication channels, supporting internationalization, and ensuring secure and reliable delivery.

---

### **Core Functional Requirements and Solutions**

#### 1. **Send Message for Creation, Modification, and Cancellation**
- **Solution**: Implement an **event-driven architecture**:
  - Events (creation, modification, cancellation) trigger messages.
  - Use a **message queue** (e.g., Kafka or RabbitMQ) to decouple producers and consumers.

---

#### 2. **Save Multiple Configurations for Communication Channels**
- **Solution**:
  - Store configurations in the `t1` table.
  - Use a priority field to decide the order of communication channels.
  - Include retries for failed attempts.

---

#### 3. **Internationalization**
- **Solution**:
  - Use a `t3` table to store templates in different languages.
  - Match the template's `language` field with the partner's preferences.

---

#### 4. **Ensure Only Once Sending of Messages**
- **Solution**:
  - Use **idempotency keys** for message deduplication.
  - Alternatively, wait for an **acknowledgment (ACK)** from the partner before marking a job as complete.

---

#### 5. **Encryption of Sensitive Data**
- **Solution**:
  - Encrypt sensitive fields using **AES encryption** before storing or sending.
  - Manage keys using a secure key management system (KMS).

---

### **Non-Functional Requirements**

1. **High Availability**:
   - Deploy the system across **multi-region clusters**.
   - Use replication in message queues and databases.

2. **Defined Latency**:
   - Leverage **caching** for templates and configurations.
   - Optimize the processing pipeline with distributed workers.

---

### **Database Design**

1. **Table Definitions**:
   - `t1`: Stores partner-specific communication configurations.
   - `t2`: Logs messages sent to partners with retry and status tracking.
   - `t3`: Maintains templates for messages in different languages.

2. **Schemas**:
   ```sql
   CREATE TABLE t1 (
       hotel_id BIGINT NOT NULL,
       communication_channel VARCHAR(255) NOT NULL,
       communication_address VARCHAR(255) NOT NULL,
       priority INT NOT NULL,
       retries INT DEFAULT 0
   );

   CREATE TABLE t2 (
       job_id BIGINT PRIMARY KEY,
       hotel_id BIGINT NOT NULL,
       template_id BIGINT NOT NULL,
       template_data JSONB,
       communication_channel VARCHAR(255) NOT NULL,
       status VARCHAR(50) DEFAULT 'pending'
   );

   CREATE TABLE t3 (
       template_id BIGINT PRIMARY KEY,
       language VARCHAR(10) NOT NULL,
       message TEXT NOT NULL
   );
   ```

---

### **System Architecture**

#### **Components**

1. **Event Producer**:
   - Generates events (creation, modification, cancellation) and sends them to the message queue.

2. **Messaging Service**:
   - Consumes events and processes messages.
   - Fetches configurations from `t1` and templates from `t3`.
   - Sends messages to the appropriate channel.

3. **Partner Communication Handler**:
   - Manages sending messages to partners based on `t1` configurations.
   - Handles retries and marks jobs as complete upon ACK.

4. **Database**:
   - Stores configurations, message logs, and templates.

5. **Encryption Service**:
   - Encrypts sensitive data before transmission or storage.

---

### **Message Flow**

```mermaid
sequenceDiagram
    participant Producer as Event Producer
    participant Queue as Message Queue
    participant Service as Messaging Service
    participant Partner as Partner System
    Producer->>Queue: Publish event (creation/modification/cancellation)
    Queue->>Service: Consume event
    Service->>Database: Fetch configurations and templates
    Service->>Partner: Send message
    Partner-->>Service: ACK/Retry
    Service->>Database: Update status in `t2`
```

---

### **Mermaid Diagram: System Architecture**

```mermaid
graph TD
    A[Event Producer] -->|Events| B[Message Queue]
    B --> C[Messaging Service]
    C --> D[Database]
    C --> E[Partner Communication Handler]
    E --> F[Partner System]
    D --> C
```

---

### **Scalability and Fault Tolerance**

1. **Message Queue**:
   - Use **partitioned queues** (e.g., Kafka) for scalability.
   - Enable **replication** for fault tolerance.

2. **Database**:
   - Use **read replicas** for scaling reads.
   - Partition `t2` by `hotel_id` for better write performance.

3. **Messaging Service**:
   - Deploy multiple instances with a load balancer.
   - Use **retry queues** for failed messages.

4. **Encryption**:
   - Integrate with a KMS (e.g., AWS KMS) for secure key storage.

5. **Monitoring**:
   - Use observability tools (e.g., Prometheus, Grafana) to track message delivery and retries.


#### Design Booking.com

Designing a system like Booking.com involves creating a scalable, highly available, and low-latency architecture that handles hotel room availability, user bookings, search, payments, and communication with multiple partners. Below is a comprehensive system design for Booking.com.

---

### **Functional Requirements**

1. **Search**:
   - Users can search for hotels by location, date, number of guests, and price range.

2. **Booking**:
   - Allow users to book available rooms.
   - Handle overbooking and payment processing.

3. **Room Availability**:
   - Sync real-time room availability with partner hotels.

4. **Payments**:
   - Process payments securely and support multiple payment methods.

5. **User Management**:
   - Allow users to manage their profiles, preferences, and booking history.

6. **Partner Integration**:
   - Sync data (room availability, pricing) with partner systems.

---

### **Non-Functional Requirements**

1. **Scalability**:
   - Handle millions of daily searches, bookings, and updates.

2. **High Availability**:
   - Ensure minimal downtime for a seamless user experience.

3. **Low Latency**:
   - Fast response times for search and booking.

4. **Data Consistency**:
   - Ensure accurate room availability across systems.

5. **Security**:
   - Secure user data and payment transactions.

---

### **Core Components**

1. **Frontend Services**:
   - **Web App** and **Mobile App** for user interactions.
   - **APIs** for communication with backend services.

2. **Backend Services**:
   - **Search Service**: Handles search queries and filters.
   - **Booking Service**: Manages reservations and ensures consistency.
   - **Payment Service**: Processes payments securely.
   - **User Service**: Manages user profiles and preferences.
   - **Partner Service**: Syncs data with hotel systems.

3. **Database**:
   - **User Data**: Stores user profiles, preferences, and booking history.
   - **Booking Data**: Stores reservation details.
   - **Hotel Data**: Stores room availability, pricing, and descriptions.
   - **Partner Data**: Stores partner configurations and communication logs.

4. **Message Queue**:
   - For asynchronous communication between services (e.g., Kafka or RabbitMQ).

5. **Caching**:
   - Use caching for frequently accessed data like hotel details and availability.

6. **Load Balancer**:
   - Distribute traffic across multiple servers.

7. **Monitoring and Logging**:
   - Tools like Prometheus and Grafana for monitoring.
   - ELK Stack for logging and troubleshooting.

---

### **System Architecture**

```mermaid
graph TD
    User[User Devices] --> API[Frontend APIs]
    API --> LB[Load Balancer]
    LB --> SearchService[Search Service]
    LB --> BookingService[Booking Service]
    LB --> PaymentService[Payment Service]
    LB --> UserService[User Service]
    LB --> PartnerService[Partner Service]
    SearchService --> Cache[Cache (Redis/Memcached)]
    SearchService --> HotelDB[Hotel Database]
    BookingService --> BookingDB[Booking Database]
    PaymentService --> PaymentGateway[Payment Gateway]
    UserService --> UserDB[User Database]
    PartnerService --> PartnerDB[Partner Database]
    PartnerService --> MQ[Message Queue]
    PartnerService --> HotelDB
```

---

### **Component Details**

#### **1. Search Service**
- **Input**: Location, dates, number of guests, filters.
- **Output**: List of hotels with availability and pricing.
- **Data Sources**:
  - Cached hotel metadata (Redis/Memcached).
  - Real-time availability from the hotel database or partner services.
- **Optimization**: Use inverted indexes and precomputed ranking scores.

#### **2. Booking Service**
- **Flow**:
  - Validate availability.
  - Create a reservation.
  - Deduct inventory in real-time.
- **Consistency**:
  - Use distributed locks to prevent overbooking.
- **Retry Mechanism**:
  - Handle transient errors with retries.

#### **3. Payment Service**
- **Flow**:
  - Securely process payments via third-party gateways.
  - Support multiple currencies and payment methods.
- **Fault Tolerance**:
  - Use async processing for retries in case of gateway failures.

#### **4. Partner Service**
- **Functionality**:
  - Sync room availability and pricing with hotels.
  - Use rate limiting to prevent overwhelming partner APIs.
- **Celebrity Problem**:
  - Implement data partitioning by partner for scalability.

#### **5. User Service**
- **Functionality**:
  - Manage user accounts, preferences, and loyalty points.
  - Handle login and authentication.

---

### **Database Design**

1. **Hotel Database (SQL)**:
   - `hotels`: `hotel_id`, `name`, `location`, `rating`.
   - `rooms`: `room_id`, `hotel_id`, `type`, `price`, `availability`.

2. **Booking Database (SQL)**:
   - `bookings`: `booking_id`, `user_id`, `hotel_id`, `room_id`, `check_in`, `check_out`, `status`.

3. **User Database (SQL)**:
   - `users`: `user_id`, `name`, `email`, `password_hash`.

4. **Partner Database (SQL)**:
   - `partners`: `partner_id`, `name`, `configurations`.

---

### **Scaling Strategies**

1. **Read-Heavy Operations**:
   - Use **read replicas** for search and availability queries.
   - Preload hotel metadata in cache.

2. **Write Operations**:
   - Partition the database by region or hotel ID for horizontal scaling.

3. **Message Queues**:
   - Handle async operations like payment retries or partner updates.

4. **Global Traffic Management**:
   - Deploy the system across multiple regions with CDNs.

---

### **Fault Tolerance**

1. **Retries**:
   - For transient errors in partner APIs or payment gateways.

2. **Fallbacks**:
   - Use cached availability data if real-time updates fail.

3. **Circuit Breakers**:
   - Prevent cascading failures by disabling problematic services temporarily.

---

### **Mermaid Diagram: Booking Flow**

```mermaid
sequenceDiagram
    participant User as User
    participant API as Frontend API
    participant Search as Search Service
    participant Booking as Booking Service
    participant Payment as Payment Service
    participant Partner as Partner Service
    User->>API: Search Hotels
    API->>Search: Query Availability
    Search->>Partner: Fetch Availability (Real-Time)
    Search-->>API: Return Results
    User->>API: Make a Booking
    API->>Booking: Create Reservation
    Booking->>Partner: Confirm Availability
    Booking-->>API: Booking Successful
    API->>Payment: Process Payment
    Payment->>Partner: Payment Confirmation
```








