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
## Unique Id Generator In Distributed Systems 
## Url Shortener 
## Web Crawler 
## Notification System 
## News Feed System 
## Search Autocomplete System 
## Youtube 
## Google Drive 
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









