# JustJio`s Wiki 📚
> Documenting the design choices and fixes to encountered bugs.

## Architecture
```mermaid
flowchart TD
    subgraph Backend
        ApiServer[API Server]
        WsServer[Websocket Server]
        MessageQueue[KafkaBroker]
        Database[PostgreSQL]
        
        ApiServer -->|Message| MessageQueue
        MessageQueue -->|Message| WsServer
        
        ApiServer -->|SQL| Database
    end
    
    subgraph Frontend
        WebApp[React Web App]
        
        WebApp -->|REST| ApiServer
        WebApp -->|WebSocket| WsServer
    end
```

## CI/CD Pipeline
```mermaid
flowchart LR
    A[GitHub PR Opened/Updated] --> B[Trigger CI/CD Pipeline]
    
    subgraph CI["Continuous Integration (CI)"]
        B --> C1[Run Linter & Formatter]
        C1 --> C2[Run Unit Tests]
        C2 --> C3[Trivy Security Scanning]
        C3 --> C4[SonarQube Static Code Analysis]
    end

    subgraph CD["Continuous Deployment (CD)"]
        C4 --> D1[Build Docker Image]
        D1 --> D2[Push to Container Registry]
    end

    C2 -->|Fail| E[Report Failure]
    C3 -->|Fail| E
    C4 -->|Fail| E
    D1 -->|Fail| E
    D2 -->|Fail| E
    
    D2 -->|Success| F[Notify Success]
    E --> G[PR Blocked]
    F --> H[PR Approved & Merged]
    H --> I[Deploy to Environment]
```