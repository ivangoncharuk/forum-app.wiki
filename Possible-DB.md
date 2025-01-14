## Diagram

<img width="1093" alt="image" src="https://github.com/user-attachments/assets/9ca034b6-7b2f-4efa-befc-4e9768506dd6" />



## PlantUML
```plantuml
@startuml
entity "boards" {
    * id : INT [PK]
    * name : VARCHAR(50)
    * description : TEXT
    * created_at : TIMESTAMP
}

entity "threads" {
    * id : INT [PK]
    * board_id : INT [FK -> boards.id] [IDX]
    * title : VARCHAR(255) [IDX]
    * body : TEXT
    * image_url : TEXT
    * tripcode : VARCHAR(255)
    * session_id : VARCHAR(255)
    * status : VARCHAR(50) -- ENUM: 'active', 'archived', 'deleted'
    * created_at : TIMESTAMP
    * expires_at : TIMESTAMP
    * deleted_at : TIMESTAMP [NULLABLE]
}

entity "replies" {
    * id : INT [PK]
    * thread_id : INT [FK -> threads.id] [IDX]
    * parent_reply_id : INT [FK -> replies.id] [NULLABLE]
    * body : TEXT
    * image_url : TEXT
    * tripcode : VARCHAR(255)
    * session_id : VARCHAR(255)
    * created_at : TIMESTAMP
    * deleted_at : TIMESTAMP [NULLABLE]
}

entity "moderators" {
    * id : INT [PK]
    * username : VARCHAR(50)
    * password_hash : TEXT
    * role : VARCHAR(50)
    * created_at : TIMESTAMP
}

entity "moderation_logs" {
    * id : INT [PK]
    * moderator_id : INT [FK -> moderators.id]
    * action : TEXT
    * target_type : VARCHAR(50) -- ENUM: 'thread', 'reply', 'user'
    * target_id : INT
    * created_at : TIMESTAMP
}

entity "flags" {
    * id : INT [PK]
    * target_type : VARCHAR(50) -- ENUM: 'thread', 'reply'
    * target_id : INT
    * reason : TEXT
    * resolved_by : INT [FK -> moderators.id]
    * created_at : TIMESTAMP
    * resolved_at : TIMESTAMP
}

boards ||--o{ threads : "has many"
threads ||--o{ replies : "has many"
moderators ||--o{ moderation_logs : "has many"
moderators ||--o{ flags : "resolves"
@enduml
```