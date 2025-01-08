## Diagram
![image](https://github.com/user-attachments/assets/3aa90bb7-9ea2-4d63-b8fb-4e6fb0a6d7d2)

## PlantUML

```plantuml
@startuml
actor Developer

cloud "GitHub" {
    component "Source Code Repository" as Repo
    component "GitHub Actions" as Actions
}

cloud "Vercel" {
    component "Frontend Deployment" as FrontendDeploy
}

cloud "Deno Deploy" {
    component "Backend Deployment" as BackendDeploy
}

database "PostgreSQL Database" as Database

Developer --> Repo : Push Changes
Repo --> Actions : Trigger CI/CD Pipeline

Actions --> FrontendDeploy : Deploy Next.js Frontend
Actions --> BackendDeploy : Deploy Deno Oak Backend

BackendDeploy --> Database : Read/Write Data
FrontendDeploy --> BackendDeploy : API Calls

@enduml
```