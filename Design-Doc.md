# Purpose 📚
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
        C1 --> C2[Build Go App]
        C2 --> C3[Run Unit Tests]
        C3 --> C4[Trivy Security Scanning]
        C3 --> C5[SonarQube Static Code Analysis]
    end

    subgraph CD["Continuous Deployment (CD)"]
        C5 --> D1[Build Docker Image]
        C4 --> D1
        D1 --> D2[Push to Container Registry]
    end

    CI-->|Fail| E[PR Blocked]
    CD-->|Fail| E
    
    D2 -->|Success| F[PR Approved & Merged]
    F --> H[Deploy to Environment]
```

## Useful References

### Monitoring
- https://medium.com/devbulls/prometheus-monitoring-with-golang-c0ec035a6e37

### CI/CD
- https://septio.medium.com/integrating-sonarqube-with-github-actions-automating-golang-code-quality-checks-76ee15a67bce

### UI
- https://www.figma.com/design/ivXgwh02fhguWQ1lMgcWJO/JustJio?node-id=0-1&p=f&t=nuT3KbUfK2SvlrWf-0