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

#### Stateless Services

Services like login, signup, user profile, etc. These services will be behind load balancer.
Most important - **Service Discovery** - It gives the client a list of DNS host names of chat servers that the client could connect to.

#### Stateful Services

Chat Service - Client would not switch the chat server as long as the server is still available. 
Service Discovery coordinates to avoid server overloading.

#### Third Party Integration - Push notification Integration

### Scalability

Limiting Factor - Number of concurrent connections that a server can handle.



 