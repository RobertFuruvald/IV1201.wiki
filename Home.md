# Architectural decisions

## Frontend
- **React**: Chosen for its component-based architecture, which makes it easier to build reusable UI elements and manage state efficiently.
- **Authentication Context**: Implemented to manage authentication-related state and logic in a centralized manner. This approach provides benefits such as centralized state management, global accessibility, encapsulation of authentication logic, ease of testing, and consistency in authentication-related tasks across the application.
- **Styling**: CSS3 is a standard for styling web pages, and using a preprocessor like SASS can enhance developer productivity by providing features like variables, nesting, and mixins.

## Frontend Architecture and Layers

### Architecture Overview
The frontend of our application follows a modular architecture, with components organized into distinct layers to promote separation of concerns and maintainability.

### Layers in Frontend

#### 1. Presentation Layer (React Components)
The presentation layer consists of React components, which represent the UI elements and user interactions of the application. Components are organized hierarchically and encapsulate both structure and behavior. They render UI elements and respond to user events, facilitating a dynamic and interactive user experience.

#### 2. State Management Layer (Context API)
The state management layer is responsible for managing application state and data flow within the frontend. In our application, we utilize the Context API provided by React to manage global state and share data between components efficiently. Contexts encapsulate shared state and provide a way to propagate changes throughout the component tree.

#### 3. Styling Layer (CSS/SASS)
The styling layer defines the visual appearance and layout of the application. We use CSS3 for styling web pages, with the option to use preprocessors like SASS to enhance developer productivity. Styling is modularized and scoped to individual components using CSS modules or styled-components, ensuring encapsulation and reusability.

#### 4. Authentication Layer (Authentication Context)
The authentication layer manages user authentication and authorization within the frontend. We implement an Authentication Context using React's Context API to centralize authentication-related state and logic. This approach provides benefits such as centralized state management, global accessibility, and ease of testing.

### Communication between Layers
Communication between layers in the frontend follows a unidirectional flow:
- React components in the presentation layer render UI elements and respond to user events.
- Components access and update application state through the Context API in the state management layer.
- Styling is applied to components using CSS/SASS, with modularization and encapsulation to ensure maintainability and reusability.
- Authentication state and logic are managed centrally through the Authentication Context, providing consistent authentication across the application.

### Scalability and Maintainability Considerations
Our frontend architecture promotes scalability and maintainability by:
- Separating concerns into distinct layers, allowing for modular development and easier maintenance.
- Centralizing state management with the Context API, reducing complexity and facilitating data flow throughout the component tree.
- Modularizing and scoping styling to individual components, ensuring encapsulation and reusability of styles.
- Implementing a centralized authentication layer with the Authentication Context, providing consistent authentication across the application.

## Backend
- **Java with Spring Boot**: Java is a widely-used, robust, and mature programming language suitable for building enterprise-grade applications. Spring Boot is a framework that simplifies the setup and development of Java-based applications by providing defaults and conventions.
    - **Build Tool Maven**: Maven is a widely-used build automation tool primarily for Java projects, including Spring Boot applications. This simplifies dependency management, project configuration, and build execution.
- **Spring Security**: Essential for securing backend APIs by providing authentication and authorization mechanisms.
- **PostgreSQL**: A powerful open-source relational database management system known for its reliability, scalability, and extensive feature set.
- **Hibernate**: A popular ORM tool for Java, Hibernate simplifies database interactions by abstracting away the details of SQL queries and allowing developers to work with objects directly.
- **CORS**: CORS is configured to only allow origin from the front-end app hosted at a different domain. The allowed methods implemented at the moment are GET and POST, this may change during development by using other methods. The headers that are allowed right now are only Content-type and Authorization.

## Backend Architecture and Layers

### Architecture Overview
The backend of our application follows the Model-View-Controller (MVC) architectural pattern, which provides a structured way to organize the application's components and separate concerns.

### Layers in Backend

#### 1. Presentation Layer (RestController)
The presentation layer consists of RestControllers, which are responsible for handling incoming HTTP requests, processing them, and returning appropriate responses. RestControllers serve as the entry points for client interactions and delegate business logic to service components.

#### 2. Service Layer
The service layer encapsulates business logic and orchestrates interactions between different components of the application. Services perform operations such as data validation, transformation, and business rule enforcement. They communicate with repositories to retrieve or persist data and ensure that business requirements are met.

#### 3. Persistence Layer (Repository)
The persistence layer is responsible for interacting with the database or external data sources. Repositories handle CRUD (Create, Read, Update, Delete) operations on entities and provide an abstraction layer that decouples the application from the underlying data storage mechanism. Repositories are typically implemented using Spring Data JPA or similar frameworks.

#### 4. Security Layer
The security layer ensures that the application's resources are protected and only accessible to authorized users. It includes components such as Spring Security configurations, authentication providers, and authorization mechanisms. Security interceptors intercept incoming requests and enforce access control policies based on user roles and permissions.

#### 5. Data Transfer Objects (DTO)
Data Transfer Objects (DTOs) are used to transfer data between different layers of the application. They encapsulate data transferred over the network and provide a way to abstract domain entities from external clients. DTOs help to maintain separation of concerns and reduce coupling between layers.

#### 6. Entity Layer
The entity layer represents the domain model of the application and consists of entity classes that map to database tables. Entities represent the core data entities and business objects in the application. They define the structure and behavior of the data managed by the application and are typically annotated with JPA annotations for persistence mapping.

### Communication between Layers
In our MVC architecture, communication between layers follows a structured flow:
- Incoming HTTP requests are routed to RestControllers in the presentation layer.
- RestControllers delegate request processing to service components in the service layer.
- Services interact with repositories in the persistence layer to perform CRUD operations on entities.
- Data is transferred between layers using DTOs, ensuring separation of concerns and abstraction of domain entities from external clients.

### Scalability and Maintainability Considerations
Our MVC architecture promotes scalability and maintainability by:
- Separating concerns into distinct layers, allowing for modular development and easier maintenance.
- Encapsulating business logic in services, facilitating code reuse and improving testability.
- Abstracting data access through repositories, enabling flexibility in data storage implementations and database schema changes.
- Enforcing security policies through the security layer, protecting sensitive resources and ensuring compliance with security requirements.

## DevOps
- **Git with GitHub**: Git is the industry-standard version control system, and GitHub provides a robust platform for hosting repositories and collaborating with other developers.
- **GitHub Actions**: Automates the CI/CD pipeline, allowing you to build, test, and deploy your application automatically whenever changes

## Data Migration
-Our plan is to copy over the existing database in its entirety. To account for incomplete data we wil provide the oportunity for previous account holders like for example applicants with only email addresses, to complete their accounts with all the missing data. This will either be implemented as a feature for the account holders to choose or as an automatic feature that captures login attempts to old accounts and require an account update. For recruiters we will add the possibility to add an email. For the existing passwords, we will encrypt them using a script since there are so few in this case. Another solution if there would be a greater number of unencrypted passwords would be to require all account holders with passwords to pick a new password and update the database with the new encrypted password.