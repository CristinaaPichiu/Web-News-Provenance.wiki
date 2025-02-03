# NEPR (Web News Provenance)

## Project Description
NEPR is a web platform designed to model and manage the provenance of online newspaper articles, enabling operations such as querying, visualizing, and recommending content. The application focuses on ensuring the transparency and traceability of news sources, integrating textual and multimedia content— including pictures, illustrations, podcasts, and videos. Content is available in multiple languages and organized according to metadata and classification models such as DCMI and ITPC Standards, along with a Social Semantic Web Thesaurus.

## Technologies Used

### Backend
- **Flask**: A micro web framework written in Python used for handling backend operations, API creation, and serving the SPARQL endpoint.

### Frontend
- **Angular**: A platform for building web applications. Angular is used to develop the front end of the NEPR platform, providing a dynamic and responsive user interface.

### Data Handling
- **RDF and JSON-LD**: Used for structuring and linking the data, with concepts from schema.org.
- **SPARQL Endpoint**: Enables complex queries over data, retrieving, and manipulating the provenance information stored in RDF format.

## Features

- **Provenance Tracking**: Each article's origin and history are traceable through detailed metadata.
- **Multimedia Content Management**: Supports various media types, structured by metadata standards.
- **Multi-language Support**: Articles and content are accessible in various languages, enhancing the application's global usability.
- **Recommendation Engine**: Suggests articles based on user preferences and browsing history.

## Data Sources

- **DBpedia and Wikidata**: Utilized for augmenting the articles with linked open data to provide a richer context.
- **Social Semantic Web Thesaurus**: Enhances the semantic analysis of the content.

## Architecture

- **Microservices Architecture**: Utilizing Flask to handle backend services and Angular for frontend development, ensuring modularity and scalability.
- **Cloud Deployment**: Discuss the deployment model, whether on AWS, Azure, or another cloud service, to ensure scalability and performance.

## Development Practices

- **Source Code Management**: Using GitHub for version control and collaboration.
- **Test Driven Development (TDD)**: Ensures reliability and minimizes bugs through comprehensive testing before code is deployed.

## Project Evaluation

- **Creativity and Impact**: Evaluates the social impact and innovative aspects of the project.
- **Teamwork**: Contributions from each team member are documented, emphasizing collaboration.

## Documentation and Resources

- **API Documentation**: Detailed description of API endpoints, including parameters, request/response formats, and usage examples.
- **User Guide**: Instructions on how to use the platform, including troubleshooting and tips for effective search and content management.
