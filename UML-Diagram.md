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
    Freelancer ||--o{ Portfolio : "Portfolio_Id"
    Freelancer ||--o{ Freelancer_Skill : "Id"
    Freelancer_Skill ||--o| Skill : "Skill_Id"
    Portfolio ||--o{ Portfolio_Skill : "Portfolio_Skill_Id"
    Portfolio_Skill ||--o| Skill : "Skill_Id"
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

```



# Database Schema Documentation

This document provides a detailed description of all tables and relationships in the database schema for the system.

---

## Table Definitions

### 1. `Freelancer`
**Description:** Contains details about freelancers.

| Column Name       | Data Type   | Description                                  |
|-------------------|-------------|----------------------------------------------|
| `Id`              | long        | Primary Key. Unique identifier for the freelancer. |
| `User_Name`       | text        | Unique username for the freelancer.          |
| `Name`            | text        | Full name of the freelancer.                 |
| `Phone_no`        | text        | Freelancer's phone number.                   |
| `Address`         | text        | Address of the freelancer.                   |
| `Email`           | text        | Freelancer's email address.                  |
| `Password`        | text        | Freelancer's password (encrypted).           |
| `Skill_Id`        | long        | Foreign Key. References `Skill`.             |
| `NID`             | text        | National ID of the freelancer.               |
| `Bank_account`    | text        | Bank account information.                    |
| `Image`           | BYTEA       | Profile picture.                             |
| `Rating`          | float       | Overall rating of the freelancer.            |
| `Is_Available`    | boolean     | Availability status (`true` or `false`).      |
| `Task_Id`         | Array(long) | List of task IDs assigned to the freelancer.  |
| `Total_Earning`   | integer     | Total earnings of the freelancer.            |
| `Portfolio_Id`    | long        | Foreign Key. References the freelancer's portfolio. |

**Relationships:**
- `Freelancer` has a one-to-many relationship with `Portfolio`:
  - `Freelancer ||--o{ Portfolio : "Portfolio_Id"`
- `Freelancer` has a one-to-many relationship with `Freelancer_Skill`:
  - `Freelancer ||--o{ Freelancer_Skill : "Id"`
- `Freelancer` has an optional-many relationship with `Job_Confirmed`:
  - `Job_Confirmed ||--o{ Freelancer : "Freelancer_Id"`
- `Freelancer` has a many-to-one relationship with `Task`:
  - `Task ||--o| Freelancer : "Freelancer_Id"`
- `Freelancer` has a many-to-one relationship with `Review`:
  - `Review ||--o| Freelancer : "Freelancer_Id"`
- `Freelancer` has a many-to-one relationship with `Notification`:
  - `Notification ||--o| Freelancer : "Freelancer_Id"`
- `Freelancer` has a many-to-one relationship with `Job_Post_Interested_Freelancer`:
  - `Job_Post_Interested_Freelancer ||--o| Freelancer : "Freelancer_Id"`

---

### 2. `Client`
**Description:** Contains details about clients.

| Column Name | Data Type | Description                        |
|-------------|-----------|------------------------------------|
| `Id`        | long      | Primary Key. Unique identifier.   |
| `User_Name` | text      | Unique username for the client.    |
| `Name`      | text      | Full name of the client.           |
| `Phone`     | text      | Client's phone number.             |
| `Address`   | text      | Address of the client.             |
| `Email`     | text      | Client's email address.            |
| `Password`  | text      | Client's password (encrypted).     |
| `NID`       | text      | National ID of the client.         |
| `Image`     | BYTEA     | Profile picture of the client.     |

**Relationships:**
- `Client` has a one-to-many relationship with `Conversation` via `Client_Id`.
- `Client` has a one-to-many relationship with `Job_Post` via `Client_Id`.

---

### 3. `Job_Confirmed`
**Description:** Tracks confirmed jobs, including the freelancer working on the job, start and end times, and job status.

| Column Name    | Data Type   | Description                                     |
|----------------|-------------|-------------------------------------------------|
| `Id`           | long        | Primary Key. Unique identifier for the job.     |
| `job_post_id`  | long        | Foreign Key. References the related job post.   |
| `Transaction_Id` | long      | References the related transaction.             |
| `Start_Time`   | TimeStamp   | Job start time.                                 |
| `End_Time`     | TimeStamp   | Job end time.                                   |
| `Job_Status`   | Enum        | Status of the job (`done`, `doing`).            |
| `Freelancer_Id` | long       | Foreign Key. References the freelancer assigned.|

**Relationships:**
- `Job_Confirmed` has an optional-many relationship with `Freelancer`:
  - `Job_Confirmed ||--o{ Freelancer : "Freelancer_Id"`
- `Job_Confirmed` has a one-to-many relationship with `Transaction`:
  - `Transaction ||--o| Job_Confirmed : "job_confirm_id"`

---

### 4. `Conversation`
**Description:** Represents conversations between freelancers and clients.

| Column Name      | Data Type | Description                                   |
|------------------|-----------|-----------------------------------------------|
| `Id`             | long      | Primary Key. Unique identifier for the conversation. |
| `Freelancer_Id`  | long      | Foreign Key. References the freelancer.       |
| `Client_Id`      | long      | Foreign Key. References the client.           |

**Relationships:**
- `Conversation` has a many-to-one relationship with `Freelancer`:
  - `Conversation ||--o| Freelancer : "Freelancer_Id"`
- `Conversation` has a many-to-one relationship with `Client`:
  - `Conversation ||--o| Client : "Client_Id"`
- `Message` has a many-to-one relationship with `Conversation`:
  - `Message ||--o| Conversation : "Conversation_Id"`

---

### 5. `Portfolio`
**Description:** Contains portfolio information for freelancers.

| Column Name   | Data Type | Description                        |
|---------------|-----------|------------------------------------|
| `Id`          | long      | Primary Key. Unique identifier.   |
| `Freelancer_Id` | long    | Foreign Key. References `Freelancer`. |
| `Image`       | text      | Image related to the portfolio.    |
| `Description` | text      | Description of the portfolio.      |
| `Skill_Id`    | long      | Foreign Key. References `Skill`.   |
| `Links`       | text      | External portfolio links.          |

**Relationships:**
- `Portfolio` has a one-to-many relationship with `Portfolio_Skill`:
  - `Portfolio ||--o{ Portfolio_Skill : "Portfolio_Skill_Id"`

---

### 6. `Task`
**Description:** Represents tasks assigned to freelancers by clients.

| Column Name     | Data Type   | Description                            |
|-----------------|-------------|----------------------------------------|
| `Id`            | long        | Primary Key. Unique identifier.       |
| `Status`        | Enum        | Task status.                          |
| `Description`   | text        | Description of the task.              |
| `Total_Payment` | integer     | Payment for the task.                 |
| `Payment_Method`| Enum        | Payment method used.                  |
| `Start_Date`    | Date        | Task start date.                      |
| `End_Date`      | Date        | Task end date.                        |
| `Client_Id`     | long        | Foreign Key. References `Client`.     |
| `Freelancer_Id` | long        | Foreign Key. References `Freelancer`. |

**Relationships:**
- `Task` has a many-to-one relationship with `Client`:
  - `Task ||--o| Client : "Client_Id"`
- `Task` has a many-to-one relationship with `Freelancer`:
  - `Task ||--o| Freelancer : "Freelancer_Id"`
- `Task` has a one-to-many relationship with `Review`:
  - `Review ||--o| Task : "Task_Id"`

---

### 7. `Review`
**Description:** Represents reviews provided by clients and freelancers.

| Column Name                   | Data Type | Description                           |
|-------------------------------|-----------|---------------------------------------|
| `Id`                          | long      | Primary Key. Unique identifier.      |
| `Task_Id`                     | long      | Foreign Key. References `Task`.      |
| `Freelancer_Id`               | long      | Foreign Key. References `Freelancer`.|
| `Client_Id`                   | long      | Foreign Key. References `Client`.    |
| `Client_Review_Description`   | text      | Review description by the client.    |
| `Client_Rating`               | float     | Rating provided by the client.       |
| `Freelancer_Review_Description` | text    | Review description by the freelancer.|
| `Freelancer_Rating`           | float     | Rating provided by the freelancer.   |

**Relationships:**
- `Review` has a many-to-one relationship with `Task`:
  - `Review ||--o| Task : "Task_Id"`
- `Review` has a many-to-one relationship with `Client`:
  - `Review ||--o| Client : "Client_Id"`
- `Review` has a many-to-one relationship with `Freelancer`:
  - `Review ||--o| Freelancer : "Freelancer_Id"`

---
### 8. `Skill`
**Description:** Represents skills that freelancers possess.

| Column Name  | Data Type | Description                        |
|--------------|-----------|------------------------------------|
| `Skill_Id`   | long      | Primary Key. Unique skill ID.      |
| `Title`      | text      | Title of the skill.               |
| `Description`| text      | Description of the skill.         |

**Relationships:**
- One-to-Many with `Freelancer_Skill`.

---

### 9. `Freelancer_Skill`
**Description:** A bridge table connecting freelancers and their skills.

| Column Name      | Data Type | Description                        |
|------------------|-----------|------------------------------------|
| `Skill_Id`       | long      | Foreign Key. References `Skill`.   |
| `Freelancer_Id`  | long      | Foreign Key. References `Freelancer`. |

**Relationships:**
- Many-to-One with `Skill`.

---

### 10. `Notification`
**Description:** Notifications sent to freelancers and clients.

| Column Name     | Data Type  | Description                        |
|-----------------|------------|------------------------------------|
| `Id`            | long       | Primary Key. Unique identifier.    |
| `Title`         | text       | Notification title.                |
| `Description`   | text       | Notification description.          |
| `Time`          | DateTime   | Notification timestamp.            |
| `Client_Id`     | long       | Foreign Key. References `Client`.  |
| `Freelancer_Id` | long       | Foreign Key. References `Freelancer`. |

**Relationships:**
- Many-to-One with `Client`.
- Many-to-One with `Freelancer`.

### 11. `Job_Post`
**Description:** Represents a job posting by a client.

| Column Name      | Data Type | Description                        |
|------------------|-----------|------------------------------------|
| `Id`             | long      | Primary Key. Unique job ID.       |
| `Client_Id`      | long      | Foreign Key. References `Client`. |
| `Job_Title`      | text      | Title of the job.                 |
| `Job_Description`| text      | Description of the job.           |
| `Job_Post_Time`  | TimeStamp | Timestamp when the job was posted.|
| `Deadline`       | integer   | Deadline for the job in days.     |
| `Budget`         | float     | Budget for the job.               |
| `Skill_Tags`     | text      | Tags related to the required skills.|
| `Status`         | Enum      | Status of the job post (e.g., Open, Closed).|

**Relationships:**
- One-to-Many with `Job_Post_Interested_Freelancer`.
- Many-to-One with `Client`.

---

### 12. `Transaction`
**Description:** Represents a financial transaction related to a job.

| Column Name        | Data Type | Description                        |
|--------------------|-----------|------------------------------------|
| `Id`               | long      | Primary Key. Unique transaction ID.|
| `job_confirm_id`   | long      | Foreign Key. References `Job_Confirmed`.|
| `Timestamp`        | TimeStamp | Timestamp of the transaction.     |
| `Payment_Method`   | Enum      | Method of payment (e.g., Credit Card, PayPal).|
| `Sender_Account_Info` | text    | Information about the sender’s account.|
| `Transaction_Type` | Enum      | Type of transaction (e.g., Payment, Refund).|

**Relationships:**
- Many-to-One with `Job_Confirmed`.

---

### 13. `Job_Post_Interested_Freelancer`
**Description:** Represents freelancers who are interested in a particular job post.

| Column Name       | Data Type | Description                        |
|-------------------|-----------|------------------------------------|
| `Job_Post_Id`     | long      | Foreign Key. References `Job_Post`.|
| `Freelancer_Id`   | long      | Foreign Key. References `Freelancer`.|

**Relationships:**
- Many-to-One with `Job_Post`.
- Many-to-One with `Freelancer`.

---

### 14. `Message`
**Description:** Represents a message sent within a conversation.

| Column Name       | Data Type  | Description                        |
|-------------------|------------|------------------------------------|
| `Conversation_Id` | long       | Foreign Key. References `Conversation`.|
| `Id`              | long       | Primary Key. Unique message ID.    |
| `Content`         | text       | Content of the message.            |
| `Timestamp`       | DateTime   | Timestamp when the message was sent.|
| `Status`          | Enum       | Status of the message (e.g., Sent, Delivered).|
| `Sender_Type`     | Enum       | Type of sender (e.g., Client, Freelancer).|

**Relationships:**
- Many-to-One with `Conversation`.

---
