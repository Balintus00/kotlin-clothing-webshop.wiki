## System architecture

The distributed system will follow **client-server** architecture pattern. The client and the server should communicate with **GraphQL** protocol, when the client queries or modifies data, and with **Web API** in every other case (for instance when client authenticates). The backend component provides the main functionality, and to it thin clients can connect to provide this functionality on user interface to the users. The backend needs to connect to a persistent **database** to implement some of its functionality.

```mermaid
block-beta
  columns 3
  Client right<[" "]>(right) Backend
  space:2 down<[" "]>(down)
  space:2 Database[("Database")]

  classDef front fill:#669,stroke:#333;
  classDef back fill:#969,stroke:#333;
  class Client front
  class Backend,Database back
```
## Architecture of individual components (backend, client)

The architecture of the major components in the system is based on [Clean architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) and [Reactive programming](https://www.baeldung.com/cs/reactive-programming). The main reason for this improve the system's maintainability.

### Backend architecture

The backend is monolithic component. It implements layered architecture with 4 layers:
1. API layer
    - Contains the implementation of the published API, and the DTOs. Depends on Domain layer.
2. Domain layer
    - Contains business logic implementation. It has two types of classes, Services and Domain models.
3. Repository layer (Optional)
    - Contains the implementation of the logic of handling multiple data sources. Depends on the Domain layer.
    - For features, where one data source is used, this layer should be omitted.
4. Data source layer
    - Contains the implementation of specific data source usage and communication.

```mermaid
block-beta
  columns 2
  API:2
  space:2
  Domain:2
  space:2
  Repository:2
  space:2
  DataSource["Data source"]:2

  API-->Domain
  Repository-->Domain
  DataSource-->Repository

  classDef api fill:#333,stroke:#333;
  classDef domain fill:#900,stroke:#333;
  classDef repository fill:#099,stroke:#333;
  classDef data_source fill:#009,stroke:#333;
  class API api
  class Domain domain
  class Repository repository
  class DataSource data_source
```

### Client architecture

The client also implements layered architecture but with 5 layers. Components of different layers should use reactive communication to transfer data to the dependent layers.

The 5 layers are the following:

1. UI layer
    - Contains the implementation of UI, depends on View logic layer.
2. View logic layer
    - Contains the implementation the view logic (the states and actions of the view), depends on the domain and repository layer.
3. Domain layer
    - Contains domain models, that implements the business concepts. The most abstract layer.
4. Repository layer
    - Contains the implementation of the logic of handling multiple data sources. Depends on the Domain layer.
5. Data source layer
    - Contains the implementation of specific data source usage and communication.

```mermaid
block-beta
  columns 3
  UI:2 space:1
  space:3
  ViewLogic["View logic"]:2 space:1
  space:3
  space:2 Domain:1
  space:3
  Repository:2 space:1
  space:3
  DataSource["Data source"]:2 space:1

  UI-->ViewLogic
  ViewLogic-->Domain
  ViewLogic-->Repository
  Repository-->Domain
  DataSource-->Repository

  classDef ui fill:#090,stroke:#333;
  classDef view_logic fill:#990,stroke:#333;
  classDef domain fill:#900,stroke:#333;
  classDef repository fill:#099,stroke:#333;
  classDef data_source fill:#009,stroke:#333;
  class UI ui
  class ViewLogic view_logic
  class Domain domain
  class Repository repository
  class DataSource data_source
```

### Code sharing between backend and client

Common business logic container domain classes should be used by the backend and client component.

```mermaid
block-beta
  columns 5
  Client space:1 Domain space:1 Backend

  Client-->Domain
  Backend-->Domain

  classDef front fill:#669,stroke:#333;
  classDef domain fill:#900,stroke:#333;
  classDef back fill:#969,stroke:#333;
  class Client front
  class Domain domain
  class Backend back
```

### Modularization

Different features should be placed into a separate modules, let's call these feature modules. Each feature module should have a package hierarchy, that corresponds to the component's layered architecture.

## Database

The monolithic backend will connect to a single database. The database is a PostgreSQL instance.