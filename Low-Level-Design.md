How to design?

* SOLID Principles
* Lower Coupling - Objects and classes do not know much about each other
* Low Data Flow - Passing messages from one object to other is as minimum as possible
* Hide as much information as possible

Approach

* Clarify Requirements
* Identify Entities
* ER Diagram
* Class Design
* Sequence Diagrams
* API Specs
* Implementation
* Exception handling


## Parking lot
## Snakes and Ladders
## Book My Show
## ATM
## Elevator System
## Vending Machine
## Hotel Management
## Car Pooling
## Car Rental

1. ER Diagram
An ER Diagram represents the relationships between different entities in the system. Below are the key entities and their relationships in a car rental service:

Entities:
Customer: Stores information about customers.

Attributes: customer_id, name, email, phone_number, license_number, address
Car: Represents the cars available for rent.

Attributes: car_id, make, model, year, registration_number, status, rental_rate
Rental: Represents the rental transactions.

Attributes: rental_id, rental_date, return_date, total_amount, status
Payment: Represents the payment information for rentals.

Attributes: payment_id, payment_date, amount, payment_method, rental_id
Invoice: Represents invoices generated for each rental.

Attributes: invoice_id, rental_id, invoice_date, total_amount
Location: Represents the locations where cars are available.

Attributes: location_id, address, city, state, zip_code
Car_Location: A junction table that represents the many-to-many relationship between Car and Location.

Attributes: car_location_id, car_id, location_id
Reservation: Represents the reservations made by customers.

Attributes: reservation_id, customer_id, car_id, start_date, end_date, status
Relationships:
A Customer can make multiple Reservations.
A Car can be associated with multiple Locations through Car_Location.
A Reservation results in a Rental.
A Rental generates an Invoice.
A Payment is made for a Rental.


ER Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ RESERVATION : makes
    CUSTOMER {
        int customer_id
        string name
        string email
        string phone_number
        string license_number
        string address
    }

    RESERVATION {
        int reservation_id
        int customer_id
        int car_id
        date start_date
        date end_date
        string status
    }

    CAR ||--o{ RESERVATION : reserved
    CAR ||--o{ CAR_LOCATION : available_at
    CAR {
        int car_id
        string make
        string model
        int year
        string registration_number
        string status
        float rental_rate
    }

    LOCATION ||--o{ CAR_LOCATION : includes
    LOCATION {
        int location_id
        string address
        string city
        string state
        string zip_code
    }

    RENTAL ||--o| RESERVATION : results_in
    RENTAL ||--o| INVOICE : generates
    RENTAL ||--o| PAYMENT : includes
    RENTAL {
        int rental_id
        date rental_date
        date return_date
        float total_amount
        string status
    }

    INVOICE {
        int invoice_id
        int rental_id
        date invoice_date
        float total_amount
    }

    PAYMENT {
        int payment_id
        date payment_date
        float amount
        string payment_method
        int rental_id
    }

    CAR_LOCATION {
        int car_location_id
        int car_id
        int location_id
    }

```

Class Diagram

3. Class Diagram
A Class Diagram outlines the structure of the system in terms of classes and relationships.

Key Classes:
Customer:

Attributes: customer_id, name, email, phone_number, license_number, address
Methods: register(), login(), makeReservation(), viewReservations()
Car:

Attributes: car_id, make, model, year, registration_number, status, rental_rate
Methods: getAvailableCars(), updateStatus()
Rental:

Attributes: rental_id, rental_date, return_date, total_amount, status
Methods: createRental(), calculateAmount(), generateInvoice()
Payment:

Attributes: payment_id, payment_date, amount, payment_method, rental_id
Methods: processPayment()
Invoice:

Attributes: invoice_id, rental_id, invoice_date, total_amount
Methods: generateInvoice()
Location:

Attributes: location_id, address, city, state, zip_code
Methods: getCarsAtLocation()
Reservation:

Attributes: reservation_id, customer_id, car_id, start_date, end_date, status
Methods: createReservation(), cancelReservation()

```mermaid
classDiagram
    class Customer {
        +int customer_id
        +string name
        +string email
        +string phone_number
        +string license_number
        +string address
        +register()
        +login()
        +makeReservation()
        +viewReservations()
    }

    class Car {
        +int car_id
        +string make
        +string model
        +int year
        +string registration_number
        +string status
        +float rental_rate
        +getAvailableCars()
        +updateStatus()
    }

    class Rental {
        +int rental_id
        +date rental_date
        +date return_date
        +float total_amount
        +string status
        +createRental()
        +calculateAmount()
        +generateInvoice()
    }

    class Payment {
        +int payment_id
        +date payment_date
        +float amount
        +string payment_method
        +int rental_id
        +processPayment()
    }

    class Invoice {
        +int invoice_id
        +int rental_id
        +date invoice_date
        +float total_amount
        +generateInvoice()
    }

    class Location {
        +int location_id
        +string address
        +string city
        +string state
        +string zip_code
        +getCarsAtLocation()
    }

    class Reservation {
        +int reservation_id
        +int customer_id
        +int car_id
        +date start_date
        +date end_date
        +string status
        +createReservation()
        +cancelReservation()
    }

    Customer --> Reservation : makes
    Car --> Reservation : reserved
    Reservation --> Rental : results_in
    Rental --> Invoice : generates
    Rental --> Payment : includes
    Location --> Car : available_at

```

Data Flow Diagram (DFD)

2. Data Flow Diagram (DFD)
A DFD illustrates the flow of data within the system and its interactions with external entities.

Levels:
Level 0 (Context Diagram):

External Entities: Customer, Admin
System: Car Rental System
Data Flows: Customer data, Rental requests, Payments, Car availability, etc.
Level 1:

Processes:

Customer Registration/Login: Handles user authentication and registration.
Car Search and Reservation: Allows customers to search for available cars and make reservations.
Rental Processing: Manages the car rental process including generating rental agreements.
Payment Processing: Handles payments for rentals.
Car Return and Invoice Generation: Manages the car return process and generates invoices.
Data Stores:

Customer Data Store
Car Data Store
Rental Data Store
Payment Data Store
Reservation Data Store


```mermaid
flowchart TD
    Customer[Customer] -->|Registers| Process1[Customer Registration/Login]
    Customer -->|Searches Cars| Process2[Car Search and Reservation]
    Process2 -->|Books Car| DataStore1[Reservation Data Store]
    Process1 --> DataStore2[Customer Data Store]
    Process2 --> DataStore3[Car Data Store]

    Process2 -->|Starts Rental| Process3[Rental Processing]
    Process3 --> DataStore4[Rental Data Store]

    Process3 -->|Makes Payment| Process4[Payment Processing]
    Process4 --> DataStore5[Payment Data Store]

    Process3 -->|Returns Car| Process5[Car Return and Invoice Generation]
    Process5 --> DataStore6[Invoice Data Store]

    Admin[Admin] -->|Manages Cars| DataStore3
    Admin -->|Views Reports| Process6[Reporting]

```


## Splitwise
## Rate Limiter
## TypeHead
## File Systems
## Cricbuzz
## LinkedIn
## Distributed Cache


### 1. **Class Diagram**
The Class Diagram shows the main classes involved in a distributed cache system.

```mermaid
classDiagram
    class CacheNode {
        +String id
        +Map~String, String~ cacheData
        +int maxCapacity
        +String getData(String key)
        +void putData(String key, String value)
        +void evict()
    }

    class LoadBalancer {
        +List~CacheNode~ nodes
        +CacheNode getNodeForKey(String key)
    }

    class DataShard {
        +String id
        +String keyRange
        +CacheNode primaryNode
        +List~CacheNode~ replicaNodes
    }

    class EvictionPolicy {
        <<interface>>
        +void evict(CacheNode node)
    }

    class LRUPolicy {
        +void evict(CacheNode node)
    }

    class ConsistentHashing {
        +CacheNode getNodeForKey(String key)
    }

    CacheNode "1" --> "1" EvictionPolicy : uses
    LoadBalancer "1" --> "many" CacheNode : distributes to
    DataShard "1" --> "1" CacheNode : has primary
    DataShard "1" --> "many" CacheNode : replicates to
    EvictionPolicy <|-- LRUPolicy
    LoadBalancer "1" --> "1" ConsistentHashing : uses
```

### 2. **Sequence Diagram**
The Sequence Diagram shows how a client interacts with the distributed cache system to retrieve and store data.

```mermaid
sequenceDiagram
    participant Client
    participant LoadBalancer
    participant CacheNode
    participant DataShard

    Client->>LoadBalancer: Request Data (key)
    LoadBalancer->>CacheNode: Route to CacheNode
    CacheNode->>CacheNode: Check if key exists
    alt Key Exists
        CacheNode-->>Client: Return Cached Data
    else Key Missing
        CacheNode->>DataShard: Request Data from DataShard
        DataShard-->>CacheNode: Data Response
        CacheNode->>CacheNode: Store Data in Cache
        CacheNode-->>Client: Return Data
    end
```

### 3. **Component Diagram**
The Component Diagram shows the main components of the distributed cache system.

```mermaid
flowchart TB
    Client -->|Request| LoadBalancer
    LoadBalancer -->|Routes| CacheNode1
    LoadBalancer -->|Routes| CacheNode2
    LoadBalancer -->|Routes| CacheNodeN
    CacheNode1 -->|Replicates| DataShard1
    CacheNode2 -->|Replicates| DataShard2
    CacheNodeN -->|Replicates| DataShardN
```

### 4. **Deployment Diagram**
The Deployment Diagram shows the physical deployment of the system components across different servers.

```mermaid
graph TD
    subgraph Server1
        CacheNode1
    end
    subgraph Server2
        CacheNode2
    end
    subgraph ServerN
        CacheNodeN
    end
    Client --> LoadBalancer
    LoadBalancer --> Server1
    LoadBalancer --> Server2
    LoadBalancer --> ServerN
    Server1 --> DataShard1
    Server2 --> DataShard2
    ServerN --> DataShardN
```

### 5. **ER Diagram**
The ER Diagram illustrates the entities involved in the distributed cache system and their relationships.

```mermaid
erDiagram
    CACHE_NODE {
        String id PK
        int maxCapacity
    }

    DATA_SHARD {
        String id PK
        String keyRange
        String primaryNode FK
    }

    EVICTION_POLICY {
        String policy_id PK
        String policy_type
    }

    CACHE_NODE ||--|{ DATA_SHARD: hosts
    CACHE_NODE ||--|{ EVICTION_POLICY: uses
```

---

These diagrams provide a comprehensive overview of the Distributed Cache system architecture. You can further customize or extend these diagrams as per your specific requirements.