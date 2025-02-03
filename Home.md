# NEPR (Web News Provenance)

## Project Description
NEPR is a web platform that models and manages the provenance of online newspaper articles by allowing users to track the origins, modifications, and relationships between articles. The system enables **querying, visualization, and recommendation of news articles** while ensuring transparency and traceability. It supports **multilingual content**, integrating textual and multimedia formats such as images, podcasts, and videos. 

All content is structured according to **metadata models like DCMI (Dublin Core Metadata Initiative) and IPTC (International Press Telecommunications Council) Standards**, alongside a **Social Semantic Web Thesaurus** to provide better classification and retrieval. 

The system also includes **RDF-based semantic annotation** and allows users to **retrieve provenance information** via a **SPARQL endpoint**, ensuring structured, linked, and queryable data.

---

## Technologies Used

### Backend (Flask)
- **Framework:** Flask, a lightweight Python web framework, is used to create the backend services and REST API endpoints.
- **Authentication:** JWT-based authentication is implemented using `flask_jwt_extended`, securing API requests.
- **Database:** PostgreSQL is used for relational data storage, handling structured metadata efficiently.
- **RDF Data Handling:** RDF data is stored and queried using a **SPARQL-based triple store**, enabling structured knowledge representation.
- **Web Scraping:** The `BeautifulSoup` and `Goose3` libraries are used to extract structured data from news websites, allowing automated ingestion of articles.

### Frontend (Angular)
- **Framework:** The frontend is built using **Angular 15.2**, providing a modular and scalable user interface.
- **Material UI:** Angular Material is integrated for UI components, ensuring a consistent and responsive design.
- **State Management:** The application state is managed using **RxJS and NgRx**, allowing efficient handling of user interactions and API responses.

### Data Handling
- **RDF & JSON-LD**: RDF (Resource Description Framework) is used to store metadata, following schema.org concepts, ensuring structured and linked data.
- **SPARQL Endpoint**: The system allows **SPARQL queries** to retrieve provenance data dynamically, providing deep integration with the Linked Data ecosystem.

---

## Key Features

### Provenance Tracking
- Each article is stored with **metadata that captures its source, publication date, authors, modifications, and references to other articles**.
- Uses **SPARQL queries** to retrieve provenance history and display article relationships.

### Multimedia Content Management
- Supports **articles, images, videos, and podcasts**.
- Metadata extraction follows **IPTC and DCMI standards**.

### Multi-language Support
- News articles are analyzed and stored with **language tags**.
- Language detection is implemented using `langdetect` and `SpaCy`.

### Recommendation Engine
- Articles are clustered based on **TF-IDF similarity and cosine distance**.
- Users receive article suggestions based on **semantic similarity and topic modeling**.

---

## Data Sources

- **DBpedia & Wikidata**: Used to **enhance article metadata** with structured, linked data.
- **Semantic Web Thesaurus**: Improves content classification and search capabilities.
- **Online News Aggregators**: News articles are scraped from trusted sources to create a **knowledge graph** of news relationships.

---

## Architecture

### Microservices Approach
- **Backend services** are implemented in Flask, each handling a specific functionality:
  - **User authentication**
  - **Article scraping and ingestion**
  - **SPARQL query processing**
  - **Recommendation engine**

- **Frontend is decoupled**, allowing independent updates.

### Cloud Deployment
- **AWS EC2** hosts the application backend and database.
- **SPARQL server (e.g., Apache Jena Fuseki)** is hosted separately to handle RDF queries.

---

## Development Practices

### Source Code Management
- **GitHub is used for version control.** 
- The repository follows a **feature-branching model**, with **pull requests and code reviews** before merging into the main branch.

### Test Driven Development (TDD)
- **Unit tests:** Implemented for backend services using `pytest` and for frontend components using `Jasmine/Karma`.


---

## **Documentation and Resources**

### **API Documentation**
The NEPR API provides endpoints for handling **user authentication, provenance tracking, and RDF-based knowledge representation**. The API follows **RESTful principles** and integrates **SPARQL queries** for linked data management.

#### **Authentication**
The authentication system uses **JWT (JSON Web Tokens)** to ensure secure user login and session management.

- **Endpoints:**
  - `POST /api/auth/register` – Register a new user.
  - `POST /api/auth/login` – Authenticate a user and return an access token.
  - `GET /api/auth/me` – Retrieve user profile details.
  - `POST /api/auth/refresh` – Refresh the JWT token for extended session usage.

#### **SPARQL Query Formats**
The system supports **SPARQL 1.1** queries for retrieving structured provenance data.

- **Examples of supported queries:**
  - Fetching an article’s **source** and **modification history**.
  - Retrieving **related articles** based on metadata relationships.
  - Searching for articles in a **specific language** or from a **particular publisher**.
  - Querying **multimedia content metadata** associated with articles.

#### **CRUD Operations for Articles and Users**
The API allows **Create, Read, Update, and Delete (CRUD)** operations for managing articles and user data.

- **Article Management:**
  - `POST /api/articles` – Create a new article.
  - `GET /api/articles/{id}` – Retrieve an article by ID.
  - `PUT /api/articles/{id}` – Update an article’s metadata.
  - `DELETE /api/articles/{id}` – Remove an article from the database.

- **User Management:**
  - `GET /api/users/{id}` – Retrieve user profile information.
  - `PUT /api/users/{id}` – Update user details.
  - `DELETE /api/users/{id}` – Deactivate or delete a user account.

---

### **User Guide**
The **User Guide** provides detailed instructions on how to interact with the NEPR platform, from searching for articles to querying provenance data.

#### **Searching for Articles**
- Users can search for news articles using:
  - Keywords and **full-text search**.
  - **Filters** (date range, publisher, language).
  - **Category-based recommendations**.
  
#### **Querying Provenance Data**
- Users can retrieve **provenance information** of an article through the SPARQL endpoint.
- The provenance system provides:
  - **Source tracking** – Where and when the article was originally published.
  - **Edit history** – Modifications and updates made to the article.
  - **Cross-references** – Links to other related articles.

#### **Generating Visual Graphs of Article Relationships**
- The system provides a **graph-based visualization** of article connections.
- Uses **Vis.js** and **D3.js** to display:
  - **Relationships between different news sources**.
  - **Editorial changes** across different versions of an article.
  - **Common entities (e.g., persons, organizations) between articles**.

#### **Managing User Preferences**
- Users can **customize** their experience by:
  - **Saving favorite articles**.
  - **Adjusting recommendation settings** based on browsing history.
  - **Selecting preferred languages and publishers** for personalized content.

---


