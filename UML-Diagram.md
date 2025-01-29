# Database Schema Documentation  

This document provides a detailed description of all tables and their relationships in the system.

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
    User ||--o{ JobPost : "ClientId"

    JobPost ||--o{ JobPostSkill : "JobPostId"
    Skill ||--o{ JobPostSkill : "SkillId"

    User ||--o{ JobConfirmed : "FreelancerID"

    Transaction ||--|| JobConfirmed : "JobConfirmId"

    User ||--o{ JobPostInterestedFreelancer : "FreelancerId"
    JobPost ||--o{ JobPostInterestedFreelancer : "JobPostId"
    JobPost ||--|| JobConfirmed: "JobPostID"


    Review ||--|| JobConfirmed : "JobConfirmedId"

```
### 1. **User**  
Stores user-related information.

| Column     | Type       | Description                                      |
|-----------|-----------|--------------------------------------------------|
| Id        | long (PK)  | Unique identifier for the user.                 |
| UserName  | text       | Unique username for the user.                   |
| Name      | text       | Full name of the user.                          |
| Phone     | text       | Contact phone number.                           |
| Address   | text       | Residential address.                            |
| Email     | text       | Email address of the user.                      |
| Password  | text       | Encrypted password.                             |
| NID       | text       | National ID number.                             |
| Role      | enum       | Role of the user (e.g., Client, Freelancer).    |
| Image     | text       | Profile picture (URL).                          |
| Rating    | float      | User’s rating based on job reviews.             |
| IsAvailable | boolean  | Availability status of the user.                |

**Relationships:**
- A **User** can have multiple **BankAccounts** (One-to-Many).
- A **User** can participate in multiple **Conversations** (One-to-Many).
- A **User** can send multiple **Messages** (One-to-Many).
- A **User** can have multiple **Portfolios** (One-to-Many).
- A **User** can receive multiple **Notifications** (One-to-Many).
- A **User** can post multiple **JobPosts** (One-to-Many).
- A **User** can be associated with multiple **FreelancerSkills** (Many-to-Many).
- A **User** can be interested in multiple **JobPosts** (Many-to-Many).
- A **User** can be assigned to multiple **JobConfirmed** (One-to-Many).

---


### 2. **JobConfirmed**  
Stores details of confirmed job postings.

| Column       | Type       | Description                                      |
|-------------|-----------|--------------------------------------------------|
| Id          | long (PK)  | Unique identifier for the confirmed job.        |
| JobPostId   | long (FK)  | Foreign key referencing **JobPost**.            |
| TransactionId | long (FK) | Foreign key referencing **Transaction**.        |
| StartTime   | TimeStamp  | The start time of the job.                      |
| EndTime     | TimeStamp  | The end time of the job.                        |
| JobStatus   | Enum       | Status of the job (e.g., ongoing, completed).   |
| FreelancerId | long (FK) | Foreign key referencing **User** (Freelancer).  |

**Relationships:**
- A **JobConfirmed** is linked to one **JobPost** (Many-to-One).
- A **JobConfirmed** is linked to one **Transaction** (One-to-One).
- A **JobConfirmed** is assigned to one **Freelancer** (Many-to-One).

---


### 3. **Conversation**  
Stores user-to-user conversations.

| Column    | Type      | Description                                   |
|----------|----------|-----------------------------------------------|
| Id       | long (PK) | Unique identifier for the conversation.       |
| User1Id  | long (FK) | Foreign key referencing **User**.             |
| User2Id  | long (FK) | Foreign key referencing **User**.             |

**Relationships:**
- A **Conversation** involves two **Users** (Many-to-Many).
- A **Conversation** contains multiple **Messages** (One-to-Many).

---

### 4. **Message**  
Stores messages exchanged between users.

| Column       | Type      | Description                                    |
|-------------|----------|------------------------------------------------|
| Id          | long (PK) | Unique identifier for the message.            |
| ConversationId | long (FK) | Foreign key referencing **Conversation**.    |
| Content     | text      | The actual message content.                   |
| Timestamp   | DateTime  | The time the message was sent.                |
| Status      | Enum      | Message status (sent, delivered, read).       |
| SenderId    | long (FK) | Foreign key referencing **User**.             |

**Relationships:**
- A **Message** belongs to one **Conversation** (Many-to-One).
- A **Message** is sent by one **User** (Many-to-One).

---

### 5. **Portfolio**  
Stores freelancers' portfolios.

| Column       | Type      | Description                                      |
|-------------|----------|--------------------------------------------------|
| Id          | long (PK) | Unique identifier for the portfolio entry.      |
| FreelancerId | long (FK) | Foreign key referencing **User** (Freelancer).  |
| Image       | text      | Image showcasing work samples.                  |
| Description | text      | Description of the work.                        |
| Links       | text      | Related links to projects.                      |

**Relationships:**
- A **Portfolio** belongs to one **Freelancer** (Many-to-One).

---

### 6. **Review**  
Stores client and freelancer reviews.

| Column                     | Type       | Description                                    |
|---------------------------|-----------|----------------------------------------------|
| Id                        | long (PK)  | Unique identifier for the review.            |
| JobConfirmId              | long (FK)  | Foreign key referencing **JobConfirmed**.    |
| ClientReviewDescription   | text       | Review given by the client.                  |
| ClientRating              | float      | Rating given by the client.                  |
| FreelancerReviewDescription | text     | Review given by the freelancer.              |
| FreelancerRating          | float      | Rating given by the freelancer.              |

**Relationships:**
- A **Review** belongs to one **JobConfirmed** (One-to-One).

---

### 7. **Skill**  
Stores available skills.

| Column     | Type      | Description                           |
|-----------|----------|---------------------------------------|
| SkillId   | long (PK) | Unique identifier for the skill.     |
| Title     | text      | Name of the skill.                   |
| Description | text    | Description of the skill.            |

**Relationships:**
- A **Skill** can be associated with multiple **FreelancerSkills** (One-to-Many).
- A **Skill** can be required by multiple **JobPostSkills** (One-to-Many).

---

### 8. **FreelancerSkill**  
Stores the relationship between freelancers and skills.

| Column       | Type      | Description                                    |
|-------------|----------|------------------------------------------------|
| SkillId     | long (FK) | Foreign key referencing **Skill**.             |
| FreelancerId | long (FK) | Foreign key referencing **User** (Freelancer). |

**Relationships:**
- A **FreelancerSkill** connects **Users** and **Skills** (Many-to-Many).

---

### 9. **Notification**  
Stores system notifications for users.

| Column       | Type      | Description                                    |
|-------------|----------|------------------------------------------------|
| Id          | long (PK) | Unique identifier for the notification.        |
| Title       | text      | Notification title.                            |
| Description | text      | Notification message.                          |
| Time        | DateTime  | Time the notification was sent.                |
| UserId      | long (FK) | Foreign key referencing **User**.              |

**Relationships:**
- A **Notification** belongs to one **User** (Many-to-One).

---

### 10. **JobPost**  
Stores job postings.

| Column         | Type       | Description                                      |
|---------------|-----------|--------------------------------------------------|
| Id            | long (PK)  | Unique identifier for the job post.             |
| ClientId      | long (FK)  | Foreign key referencing **User** (Client).      |
| JobTitle      | text       | Title of the job.                               |
| JobDescription | text      | Detailed job description.                       |
| JobPostTime   | TimeStamp  | Time when the job was posted.                   |
| Deadline      | integer    | Deadline for the job.                           |
| Budget       | float      | Proposed budget for the job.                    |
| Status       | Enum       | Status of the job post (open, closed, ongoing). |

**Relationships:**
- A **JobPost** belongs to one **Client** (Many-to-One).
- A **JobPost** can have multiple **JobPostSkills** (One-to-Many).
- A **JobPost** can have multiple interested **Freelancers** (Many-to-Many).
- A **JobPost** can lead to one **JobConfirmed** (One-to-One).

---
### 11. **JobPostSkill**  
Stores the relationship between job posts and required skills.

| Column    | Type      | Description                                   |
|----------|----------|-----------------------------------------------|
| Id       | long (PK) | Unique identifier for the job post skill.    |
| JobPostId | long (FK) | Foreign key referencing **JobPost**.        |
| SkillId  | long (FK) | Foreign key referencing **Skill**.           |

**Relationships:**
- A **JobPostSkill** connects **JobPosts** and **Skills** (Many-to-Many).

---

### 12. **BankAccount**  
Stores the bank account details of users.

| Column         | Type      | Description                                  |
|---------------|----------|----------------------------------------------|
| AccountNumber | long (PK) | Unique bank account number.                 |
| UserId        | long (FK) | Foreign key referencing **User**.           |
| Amount        | float     | Current balance of the user.                |

**Relationships:**
- A **BankAccount** belongs to one **User** (Many-to-One).
- A **BankAccount** can be involved in multiple **Transactions** (One-to-Many).

---

### 13. **Transaction**  
Stores transaction details related to job payments.

| Column                | Type       | Description                                   |
|----------------------|-----------|---------------------------------------------|
| Id                   | long (PK)  | Unique identifier for the transaction.     |
| JobConfirmedId       | long (FK)  | Foreign key referencing **JobConfirmed**.  |
| Timestamp            | TimeStamp  | The time of the transaction.               |
| PaymentMethod        | Enum       | Payment method (e.g., Bank, Card, Mobile).|
| SenderAccountNumber  | long (FK)  | Foreign key referencing **BankAccount**.   |
| ReceiverAccountNumber | long (FK)  | Foreign key referencing **BankAccount**.   |
| TransactionType      | Enum       | Type of transaction (Client-TB,TB-Freelancer,TB-Client). |

**Relationships:**
- A **Transaction** is associated with one **JobConfirmed** (One-to-One).
- A **Transaction** is sent from one **BankAccount** (Many-to-One).
- A **Transaction** is received by one **BankAccount** (Many-to-One).

---

### 14. **JobPostInterestedFreelancer**  
Stores the relationship between job posts and freelancers who are interested.

| Column       | Type      | Description                                      |
|-------------|----------|--------------------------------------------------|
| JobPostId   | long (FK) | Foreign key referencing **JobPost**.            |
| FreelancerId | long (FK) | Foreign key referencing **User** (Freelancer).  |

**Relationships:**
- A **Freelancer** can be interested in multiple **JobPosts** (Many-to-Many).
- A **JobPost** can have multiple interested **Freelancers** (Many-to-Many).

---

