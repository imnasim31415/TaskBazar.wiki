# TaskBazar UML Diagram

This is the UML diagram for TaskBazar, a marketplace where **Freelancers** and **Clients** interact. The diagram includes entities such as **Freelancer**, **Client**, **Review**, **Portfolio**, **Task**, and **Skill**, showing their relationships.

## UML Diagram

```mermaid

erDiagram
    Job_Confirmed {
        long Id PK
        long job_post_id
        long Transaction_Id
        TimeStamp Start_Time
        TimeStamp End_Time
        Enum Job_Status
        long Freelancer_Id
    }

    Conversation {
        long Id PK
        long Freelancer_Id FK
        long Client_Id FK
    }

    Freelancer {
        long Id PK
        text User_Name
        text Name
        text Phone_no
        text Address
        text Email
        text Password
        long Skill_Id FK
        text NID
        text Bank_account
        BYTEA Image
        float Rating
        boolean Is_Available
        array Task_Id
        integer Total_Earning
        long Portfolio_Id FK
    }

    Client {
        long Id PK
        text User_Name
        text Name
        text Phone
        text Address
        text Email
        text Password
        text NID
        BYTEA Image
    }

    Portfolio {
        long Id PK
        long Freelancer_Id FK
        text Image
        text Description
        long Skill_Id FK
        text Links
    }

    Task {
        long Id PK
        Enum Status
        text Description
        integer Total_Payment
        Enum Payment_Method
        Date Start_Date
        Date End_Date
        Type Client_Id FK
        Type Freelancer_Id FK
    }

    Review {
        long Id PK
        long Task_Id FK
        long Freelancer_Id FK
        long Client_Id FK
        text Client_Review_Description
        float Client_Rating
        text Freelancer_Review_Description
        float Freelancer_Rating
    }

    Skill {
        long Skill_Id PK
        text Title
        text Description
        Type Freelancer_Id FK
    }

    Freelancer_Skill {
        long Skill_Id FK
        long Freelancer_Id FK
    }

    Notification {
        long Id PK
        text Title
        text Description
        DateTime Time
        long Client_Id FK
        long Freelancer_Id FK
    }

    Job_Post {
        long Id PK
        long Client_Id FK
        text Job_Title
        text Job_Description
        TimeStamp Job_Post_Time
        integer Deadline
        float Budget
        text Skill_Tags
        Enum Status
    }

    Transaction {
        long Id PK
        Type job_confirm_id FK
        TimeStamp Timestamp
        Enum Payment_Method
        text Sender_Account_Info
        Enum Transaction_Type
    }

    Job_Post_Interested_Freelancer {
        long Job_Post_Id
        long Freelancer_Id
    }

    Message {
        long Conversation_Id FK
        long Id PK
        text Content
        DateTime Timestamp
        Enum Status
        Enum Sender_Type
    }

    %% Relationships
    Job_Confirmed ||--o{ Freelancer : "Freelancer_Id"
    Conversation ||--o| Freelancer : "Freelancer_Id"
    Conversation ||--o| Client : "Client_Id"
    Freelancer ||--o| Portfolio : "Portfolio_Id"
    Freelancer ||--o{ Freelancer_Skill : "Id"
    Freelancer_Skill ||--o| Skill : "Skill_Id"
    Skill ||--o| Portfolio : "Skill_Id"
    Task ||--o| Client : "Client_Id"
    Task ||--o| Freelancer : "Freelancer_Id"
    Review ||--o| Task : "Task_Id"
    Review ||--o| Client : "Client_Id"
    Review ||--o| Freelancer : "Freelancer_Id"
    Notification ||--o| Client : "Client_Id"
    Notification ||--o| Freelancer : "Freelancer_Id"
    Job_Post ||--o| Client : "Client_Id"
    Job_Post_Interested_Freelancer ||--o| Freelancer : "Freelancer_Id"
    Job_Post_Interested_Freelancer ||--o| Job_Post : "Job_Post_Id"
    Message ||--o| Conversation : "Conversation_Id"
    Transaction ||--o| Job_Confirmed : "job_confirm_id"
