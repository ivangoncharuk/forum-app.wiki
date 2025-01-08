## Diagram

![image](https://github.com/user-attachments/assets/5e154981-72c6-4870-a204-d2978ef7751d)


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
    * board_id : INT [FK -> boards.id]
    * title : VARCHAR(255) [IDX]
    * body : TEXT [IDX]
    * image_url : TEXT
    * tripcode : VARCHAR(255)
    * session_id : VARCHAR(255)
    * status : VARCHAR(50)
    * created_at : TIMESTAMP
    * expires_at : TIMESTAMP
}

entity "replies" {
    * id : INT [PK]
    * thread_id : INT [FK -> threads.id]
    * parent_reply_id : INT [FK -> replies.id]
    * body : TEXT [IDX]
    * image_url : TEXT
    * tripcode : VARCHAR(255)
    * session_id : VARCHAR(255)
    * created_at : TIMESTAMP
}

entity "reactions" {
    * id : INT [PK]
    * target_type : VARCHAR(50) -- 'thread' or 'reply'
    * target_id : INT -- ID of the target thread or reply
    * type : VARCHAR(50) -- e.g., 'like', 'dislike'
    * session_id : VARCHAR(255)
    * created_at : TIMESTAMP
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
    * target_type : VARCHAR(50)
    * target_id : INT
    * created_at : TIMESTAMP
}

entity "flags" {
    * id : INT [PK]
    * target_type : VARCHAR(50)
    * target_id : INT
    * reason : TEXT
    * resolved_by : INT [FK -> moderators.id]
    * created_at : TIMESTAMP
    * resolved_at : TIMESTAMP
}

entity "audit_logs" {
    * id : INT [PK]
    * action : TEXT
    * actor_type : VARCHAR(50) -- 'user', 'moderator', or 'system'
    * actor_id : INT -- Can link to moderators if needed
    * target_type : VARCHAR(50)
    * target_id : INT
    * created_at : TIMESTAMP
}

entity "sessions" {
    * id : INT [PK]
    * session_id : VARCHAR(255) [IDX]
    * ip_address : TEXT
    * user_agent : TEXT
    * created_at : TIMESTAMP
    * last_active : TIMESTAMP
}

boards ||--o{ threads : "has many"
threads ||--o{ replies : "has many"
threads ||--o{ reactions : "has many"
replies ||--o{ reactions : "has many"
moderators ||--o{ moderation_logs : "has many"
moderators ||--o{ flags : "resolves"
moderators ||--o{ audit_logs : "logs actions"
'sessions ||--o{ threads : "tracks"
'sessions ||--o{ replies : "tracks"
'sessions ||--o{ reactions : "tracks"
@enduml
```