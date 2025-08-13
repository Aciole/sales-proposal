## Proposta inicial

### EventStorming
```mermaid
graph TD
    %% Define classes for visual styling of Event Storming elements
    classDef commandStyle fill:#ADD8E6,stroke:#3CB371,stroke-width:2px,color:#000;
    classDef aggregateStyle fill:#ebbd07,stroke:#6495ED,stroke-width:2px,color:#000;
    classDef eventStyle fill:#db780d,stroke:#DAA520,stroke-width:2px,color:#000;
    classDef readmodelStyle fill:#90EE90,stroke:#A9A9A9,stroke-width:2px,color:#000;
    classDef ruleStyle fill:#a40ddb,stroke:#DC143C,stroke-width:2px,color:#000;
    classDef externalIdentityStyle fill:#eb07d8,stroke:#B0C4DE,stroke-width:2px,color:#000;


    %% Commands (Green) - Actions initiated by a user or external system
    subgraph Commands
        C1[Command: Register New Sale]:::commandStyle
        C2[Command: Modify Existing Sale]:::commandStyle
        C3[Command: Cancel Sale]:::commandStyle
        C4[Command: Cancel Specific Sale Item]:::commandStyle
    end

    %% Aggregate (Light Blue) - Domain entity that orchestrates logic
    subgraph Sale Aggregate
        A1[Aggregate: Sale]:::aggregateStyle
        BR1[Business Rule: Purchases over 4 identical items = 10% discount]:::ruleStyle
        BR2[Business Rule: Purchases between 10 and 20 identical items = 20% discount]:::ruleStyle
        BR3[Business Rule: Not possible to sell over 20 identical items]:::ruleStyle
        BR4[Business Rule: Purchases below 4 items = No discount]:::ruleStyle
    end

    %% External Identities (Very Light Blue) - Entities from other domains
    subgraph External Identities
        IE1[Customer]:::externalIdentityStyle
        IE2[Branch]:::externalIdentityStyle
        IE3[Product]:::externalIdentityStyle
    end

    %% Domain Events (Yellow) - What happened in the past (fact)
    subgraph Domain Events
        E1[Event: Sale Created]:::eventStyle
        E2[Event: Sale Modified]:::eventStyle
        E3[Event: Sale Cancelled]:::eventStyle
        E4[Event: Item Cancelled]:::eventStyle
    end

    %% Read Models (Gray) - Data optimized for querying
    subgraph Read Models
        R1[Read Model: 
        Detailed Sales Record Fields: 
        Sale Number, 
        Date, 
        Customer, 
        Total Sale Amount, 
        Branch,
        Products Sold, 
        Quantities, 
        Unit Prices, 
        Discounts, 
        Total Amount per Item, 
        Status Cancelled/Not Cancelled]:::readmodelStyle
    end
    %% Flow between elements
    C1 --> A1
    C2 --> A1
    C3 --> A1
    C4 --> A1

    A1 -- uses --> IE1
    A1 -- uses --> IE2
    A1 -- uses --> IE3
    A1 -- applies --> BR1
    A1 -- applies --> BR2
    A1 -- applies --> BR3
    A1 -- applies --> BR4

    A1 -- emits --> E1
    A1 -- emits --> E2
    A1 -- emits --> E3
    A1 -- emits --> E4

    E1 --> R1
    E2 --> R1
    E3 --> R1
    E4 --> R1

    %% Links for event publishing (differential)
    E1 -- [Optional: Publish Event] --> P1[Publish to Message Broker]
    E2 -- [Optional: Publish Event] --> P1
    E3 -- [Optional: Publish Event] --> P1
    E4 -- [Optional: Publish Event] --> P1

    P1 -- (Log or Convenient Method) --> L1[Logging System]
```

### Casos de Uso
```mermaid
graph TD
    %% Classes para estilizar o diagrama de Caso de Uso
    classDef actorStyle fill:#A9D18E,stroke:#70AD47,stroke-width:2px,color:#000;
    classDef usecaseStyle fill:#D9E1F2,stroke:#5B9BD5,stroke-width:2px,color:#000;
    
    %% Ator
    Actor[Ator: Seller]:::actorStyle

    %% Casos de Uso (representados como retângulos)
    subgraph Sales API
        UC1[Caso de Uso: Register New Sale]:::usecaseStyle
        UC2[Caso de Uso: Modify Sale]:::usecaseStyle
        UC3[Caso de Uso: Cancel Sale]:::usecaseStyle
        UC4[Caso de Uso: Cancel Specific Sale Item]:::usecaseStyle 
        UC5[Caso de Uso: Query Sales Records]:::usecaseStyle
    end

    %% Conexões do Ator com os Casos de Uso
    Actor --> UC1
    Actor --> UC2
    Actor --> UC3
    Actor --> UC4
    Actor --> UC5 
```

### Register New Sale(UC1)
```mermaid
sequenceDiagram
    participant Seller 
    participant API
    participant SaleAggregate as Sale Aggregate
    participant ReadModel as Read Model
    
    Seller->>API: POST /sales {data}
    activate API
    note over API: 1. Valida a requisição
    
    API->>SaleAggregate: Command: Register New Sale
    activate SaleAggregate
    
    note over SaleAggregate: 2. Aplica Business Rules<br>3. Cria a Venda e emite Evento
    
    SaleAggregate-->>API: Event: Sale Created
    deactivate SaleAggregate
    
    note over API: 4. Persiste o Evento no Event Store
    
    API->>ReadModel: Update Read Model with Event data
    
    API-->>Seller: HTTP 201 Created {sale_number}
    deactivate API
    
    note right of ReadModel: O Read Model é atualizado de forma assíncrona<br>para consultas futuras.
```

### Modify Sale (UC2)
```mermaid
sequenceDiagram
    participant Seller
    participant API
    participant SaleAggregate as Sale Aggregate
    participant ReadModel as Read Model
    
    Seller->>API: PUT /sales/{sale_id} {updated_data}
    activate API
    note over API: 1. Valida a requisição e 'sale_id'
    
    API->>SaleAggregate: Command: Modify Existing Sale
    activate SaleAggregate
    
    note over SaleAggregate: 2. Carrega a Venda<br>3. Aplica Business Rules na modificação<br>4. Atualiza a Venda e emite Evento
    
    SaleAggregate-->>API: Event: Sale Modified
    deactivate SaleAggregate
    
    note over API: 5. Persiste o Evento no Event Store
    
    API->>ReadModel: Update Read Model with Event data
    
    API-->>Seller: HTTP 200 OK
    deactivate API
    
    note right of ReadModel: O Read Model é atualizado de forma assíncrona<br>para consultas futuras.
```

### Cancel Sale (UC3)
```mermaid
sequenceDiagram
    participant Seller 
    participant API
    participant SaleAggregate as Sale Aggregate
    participant ReadModel as Read Model

    Seller->>API: DELETE /sales/{sale_id} OR PUT /sales/{sale_id}/cancel
    activate API
    note over API: 1. Valida a requisição e 'sale_id'
    
    API->>SaleAggregate: Command: Cancel Sale
    activate SaleAggregate
    
    note over SaleAggregate: 2. Carrega a Venda<br>3. Marca a Venda como Cancelada<br>4. Emite Event: Sale Cancelled
    
    SaleAggregate-->>API: Event: Sale Cancelled
    deactivate SaleAggregate
    
    note over API: 5. Persiste o Evento no Event Store
    
    API->>ReadModel: Update Read Model with Event data
    
    API-->>Seller: HTTP 200 OK
    deactivate API
    
    note right of ReadModel: O Read Model é atualizado de forma assíncrona<br>para consultas futuras.
```

### Cancel Specific Sale Item (UC4)
```mermaid
sequenceDiagram
    participant Seller 
    participant API
    participant SaleAggregate as Sale Aggregate
    participant ReadModel as Read Model
    
    Seller->>API: PATCH /sales/{sale_id}/items/{item_id}/cancel
    activate API
    note over API: 1. Valida a requisição, 'sale_id' e 'item_id'
    
    API->>SaleAggregate: Command: Cancel Specific Sale Item
    activate SaleAggregate
    
    note over SaleAggregate: 2. Carrega a Venda e Item<br>3. Marca o Item como Cancelado<br>4. Recalcula totais/descontos da Venda<br>5. Emite Event: Item Cancelled
    
    SaleAggregate-->>API: Event: Item Cancelled
    deactivate SaleAggregate
    
    note over API: 6. Persiste o Evento no Event Store
    
    API->>ReadModel: Update Read Model with Event data
    
    API-->>Seller: HTTP 200 OK
    deactivate API
    
    note right of ReadModel: O Read Model é atualizado de forma assíncrona<br>para consultas futuras, refletindo o item cancelado<br>e os novos totais da venda.
```

### Query Sales Records (UC5)
```mermaid
sequenceDiagram
    participant Seller 
    participant API
    participant ReadModel as Read Model
    
    Seller->>API: GET /sales OR GET /sales/{sale_id}
    activate API
    note over API: 1. Valida a requisição e parâmetros de busca (opcionais)
    
    API->>ReadModel: Query Sales Data (e.g., by ID, date range, customer)
    activate ReadModel
    
    ReadModel-->>API: Returns Sales Data
    deactivate ReadModel
    
    API-->>Seller: HTTP 200 OK {sales_data}
    deactivate API
    
    note right of ReadModel: O Read Model é otimizado para consultas,<br>fornecendo dados de forma eficiente.
```