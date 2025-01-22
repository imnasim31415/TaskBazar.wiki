# TaskBazar UML Diagram

This is the UML diagram for TaskBazar, a marketplace where **Freelancers** and **Clients** interact. The diagram includes entities such as **Freelancer**, **Client**, **Review**, **Portfolio**, **Task**, and **Skill**, showing their relationships.

## UML Diagram

```mermaid
classDiagram
    class Freelancer {
        +int Freelancer_Id
        +string User_Name
        +string Name
        +string Phone_No
        +string Address
        +string Email
        +string Password
        +array Skill
        +string NID
        +string Bank_Account
        +string Image
        +float Rating
        +bool Availability
        +array Completed_Tasks
        +float Total_Earnings
        +array Portfolio
    }

    class Client {
        +int Client_Id
        +string User_Name
        +string Name
        +string Phone
        +string Address
        +string Email
        +string Password
        +string NID
        +string Image
    }

    class Review {
        +int Review_Id
        +int Freelancer_Id
        +int Client_Id
        +string Description
        +int Rating
    }

    class Portfolio {
        +string Image
        +string Description
        +string Links
        +int Skill_Id
    }

    class Task {
        +int Task_Id
        +string Timeline
        +string Description
        +float Total_Payment
        +string Payment_Option
        +string Status
    }

    class Skill {
        +int Skill_Id
        +string Skill_Title
        +string Skill_Description
        +array Freelancer
    }

    Freelancer "1" -- "0..*" Review : writes >
    Client "1" -- "0..*" Review : writes >
    Freelancer "1" -- "0..*" Task : creates >
    Client "1" -- "0..*" Task : assigns >
    Freelancer "0..*" -- "0..*" Portfolio : has >
    Freelancer "0..*" -- "0..*" Skill : skilled in >
    Skill "1" -- "0..*" Freelancer : requires >
    Freelancer "0..*" -- "0..*" Portfolio : displays >
    Portfolio "1" -- "1" Skill : belongs to >
