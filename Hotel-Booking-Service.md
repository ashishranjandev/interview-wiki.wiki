Creating a low-level design (LLD) for the entire system you've described is a complex task that typically involves breaking down the components into smaller modules, defining their responsibilities, and specifying how they interact with each other. Here's a simplified LLD for the core components of the hotel booking system:

**1. User Interface (UI):**
   - Collects user input for check-in, check-out, the number of adults, and rooms.
   - Sends a request to the Search Service.

**2. Search Service:**
   - Validates user input and generates a search query.
   - Queries the Database for available hotels matching the criteria.
   - Sends the list of hotels to the Hotels Ranking Service.

**3. Hotels Ranking Service:**
   - Receives the list of hotels from the Search Service.
   - Utilizes user-specific data and general factors to rank the hotels.
   - Factors in user footprints, budget preferences, city size, IP address, etc., to compute a personalized ranking score for each hotel.
   - Sorts the hotels by their ranking score and sends the ordered list to the UI.

**4. Database:**
   - Stores data related to hotels, user profiles, booking history, amenities, and more.
   - Provides a query interface for the Search Service.

**5. Personalization Engine:**
   - Responsible for processing user profiles and behavior.
   - Utilizes machine learning or algorithms to determine the personalized ranking modulation for each user.

**6. External Data Sources:**
   - Accesses external data sources, such as location information based on IP addresses or real-time pricing data from hotels.

**Interactions between Components:**
- The UI sends a user's search criteria to the Search Service.
- The Search Service queries the Database to retrieve a list of available hotels and sends it to the Hotels Ranking Service.
- The Hotels Ranking Service uses the Personalization Engine to determine personalized rankings.
- The Hotels Ranking Service combines various factors and sends a sorted list of hotels back to the UI.

**Data Flow:**
- User input travels from the UI to the Search Service.
- Hotel data flows from the Database to the Search Service and then to the Hotels Ranking Service.
- Rankings and hotel recommendations are sent back to the UI.

This is a simplified low-level design, and in a real-world scenario, each component would have more detailed specifications, including APIs, data structures, and algorithms. Additionally, data security, error handling, and scalability considerations would be part of the design. The actual implementation may vary depending on the technologies and frameworks chosen for each component.


```mermaid
classDiagram
  class User {
    - id
    - name
    - email
    + makeBooking()
  }
  
  class Hotel {
    - id
    - name
    - location
  }
  
  class Booking {
    - id
    - checkInDate
    - checkOutDate
  }
  
  class SearchService {
    + searchHotels()
  }
  
  class HotelsRankingService {
    + rankHotels()
  }
  
  class Database {
    + queryHotels()
    + saveBooking()
  }
  
  class PersonalizationEngine {
    + personalizeRanking()
  }

  User -- Booking: Makes
  User -- PersonalizationEngine: Uses
  SearchService -- Database: Queries
  SearchService -- HotelsRankingService: Sends Data
  HotelsRankingService -- PersonalizationEngine: Uses
  Booking -- Hotel: For
  Hotel -- Database: Stores

```

```mermaid
classDiagram
  class Hotel {
    +HotelID: INT
    +Name: STRING
    +Address: STRING
    +Rating: FLOAT
    +Price: DECIMAL
    +City: STRING
  }

  class User {
    +UserID: INT
    +Username: STRING
    +Email: STRING
    +Budget: DECIMAL
    +Preferences: STRING
  }

  class Booking {
    +BookingID: INT
    +CheckInDate: DATE
    +CheckOutDate: DATE
  }

  class Review {
    +ReviewID: INT
    +Rating: INT
    +Comment: TEXT
  }

  Hotel --> Booking : 1..*
  Booking --> User : 1
  Review --> User : 1
  Review --> Hotel : 1

```

```mermaid
graph TD
  subgraph PROCESS
    A[Search Service] -->|User Input| B[Hotel Ranking Service]
    B -->|Hotel Data| C[User Profile Service]
    B -->|User Data| D[Booking Service]
    D -->|Booking Data| E[Search Service]
    D -->|User Data| F[Review Service]
    F -->|Review Data| C
  end

  subgraph DATA
    G[Hotel Database]
    H[User Database]
    I[Booking Database]
    J[Review Database]
  end

  A -->|Hotel Data| G
  A -->|User Data| H
  C -->|User Data| H
  E -->|Booking Data| I
  F -->|Review Data| J

```