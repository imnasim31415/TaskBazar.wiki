```mermaid

erDiagram
    JobConfirmed {
        long Id PK
        long JobPostId FK
        long TransactionId FK
        TimeStamp StartTime
        TimeStamp EndTime
        Enum JobStatus
        long FreelancerId FK
    }

    User {
        long Id PK
        text UserName
        text Name
        text Phone
        text Address
        text Email
        text Password
        text NID
        enum Role
        BYTEA Image
        float Rating
        boolean IsAvailable
    }

    Conversation {
        long Id PK
        long User1Id FK
        long User2Id FK
    }

    Message {
        long Id PK
        long ConversationId FK
        text Content
        DateTime Timestamp
        Enum Status
        long SenderId FK
    }

    Portfolio {
        long Id PK
        long FreelancerId FK
        text Image
        text Description
        text Links
    }

    Review {
        long Id PK
        long JobConfirmId FK

        text ClientReviewDescription
        float ClientRating
        text FreelancerReviewDescription
        float FreelancerRating
    }

    Skill {
        long SkillId PK
        text Title
        text Description
    }

    FreelancerSkill {
        long SkillId FK
        long FreelancerId FK
    }

    Notification {
        long Id PK
        text Title
        text Description
        DateTime Time
        long UserId FK
    }

    JobPost {
        long Id PK
        long ClientId FK
        text JobTitle
        text JobDescription
        TimeStamp JobPostTime
        integer Deadline
        float Budget
        Enum Status
    }

    JobPostSkill {
        long Id PK
        long JobPostId FK
        long SkillId FK
    }

    BankAccount {
        long AccountNumber PK
        long UserId FK
        float Amount 
    }

    Transaction {
        long Id PK
        Type JobConfirmedID FK
        TimeStamp Timestamp
        Enum PaymentMethod
        long SenderAccountNumber FK
        long ReceiverAccountNumber FK
        Enum TransactionType
    }

    JobPostInterestedFreelancer {
        long JobPostId
        long FreelancerId
    }


    %% Relationships
    BankAccount ||--o{ Transaction : "SenderAccountNumber"
    BankAccount ||--o{ Transaction : "ReceiverAccountNumber"

    User ||--|| BankAccount : "UserID"

    User ||--o{ Conversation : "User1Id"
    User ||--o{ Conversation : "User2Id"
    Conversation ||--|{ Message : "ConversationId"
    User ||--o{ Message : "SenderId"

    User ||--o{ FreelancerSkill : "Id"
    Skill ||--|{ FreelancerSkill : "SkillId"
    User ||--o{ Portfolio : "PortfolioId"
    User ||--o{ Notification : "UserId"
    User ||--o{ JobPost : "UserId"

    JobPost ||--o{ JobPostSkill : "JobPostId"
    Skill ||--o{ JobPostSkill : "SkillId"

    User ||--o{ JobConfirmed : "FreelancerID"

    Transaction ||--|| JobConfirmed : "JobConfirmId"

    User ||--o{ JobPostInterestedFreelancer : "UserId"
    JobPost ||--o{ JobPostInterestedFreelancer : "JobPostId"
    JobPost ||--|| JobConfirmed: "JobPostID"


    Review ||--|| JobConfirmed : "JobConfirmedId"

```
