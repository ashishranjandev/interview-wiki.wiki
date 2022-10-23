Examples



## Chat System

### Points to clarify

* 1 on 1 or Group Based
* Clients - Mobile or Desktop - Single or Multiclient?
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

Responisibility - e.g. Apache Zookeeper

* recommend best chat server for a client on criteria like geolocation, server capacity
* 
