# Variable, Class, Method, & Interface Naming Conventions

## 1. Camel Case for Local Variables and Method Parameters
- Local variables and method parameters should be written in camel case, starting with a lowercase letter.
- **Examples**:
  - `int totalAmount;`
  - `string userName;`
  - `bool isActive;`

## 2. Pascal Case for Public Properties and Fields
- Public properties and fields should be written in Pascal case, starting with an uppercase letter.
- **Examples**:
  - `public string FirstName { get; set; }`
  - `public int Age { get; set; }`

## 3. Use Meaningful and Descriptive Names
- Variable and method names should be meaningful and descriptive to make the code easier to understand.
- **Examples**:
  - `string customerEmail;`
  - `int numberOfItems;`

## 4. Boolean Variables Should Indicate True/False Meaning
- Boolean variables should use names that clearly indicate a true/false value.
- **Examples**:
  - `bool isValid;`
  - `bool hasPermission;`
  - `bool canUpdate;`
  - `bool isComplete;`

## 5. Plural for Collections or Arrays
- Collections and arrays should use plural names.
- **Examples**:
  - `List<int> orders;`
  - `string[] userNames;`

## 6. Avoid Hungarian Notation
- Avoid using Hungarian notation, which includes type information in the variable name (e.g., `strName`, `intCount`).
- **Examples**:
  - `string name;`
  - `int count;`

## 7. Private Fields (Underscore Prefix)
- Private fields should have an underscore prefix to distinguish them from local variables and method parameters.
- **Examples**:
  - `private string _firstName;`
  - `private int _orderCount;`

## 8. Constants Variables
- Names representing constants (final variables) must be all uppercase with underscores separating words.
- **Examples**:
  - `TOTAL_ROOM`
  - `ITERATIONS_NO`

## 9. Class Naming Convention
- **Pascal Case**: Class names should use Pascal case, starting with an uppercase letter.
- **Meaningful Names**: Class names should clearly describe their purpose or functionality.
- **Examples**:
  - `public class CustomerService`
  - `public class OrderProcessor`
  - `public class InventoryManager`

## 10. Method Naming Convention
- **Pascal Case**: Method names should use Pascal case, starting with an uppercase letter.
- **Action-Oriented**: Method names should be verbs or verb phrases to represent actions.
- **Clear and Descriptive**: The method name should clearly describe what the method does.
- **Examples**:
  - `public void ProcessOrder()`
  - `public bool ValidateUser()`
  - `public IEnumerable<Customer> GetAllCustomers()`

## 11. Interface Naming
- **Prefix with "I"**: Interface names should start with the letter "I" followed by a noun or noun phrase in Pascal case.
- **Examples**:
  - `public interface IOrderProcessor`
  - `public interface ICustomerRepository`
  - `public interface ILogger`

## 12. Use of Async Suffix for Asynchronous Methods
- **Async Suffix**: For methods that are asynchronous, the method name should end with the suffix "Async".
- **Examples**:
  - `public async Task ProcessOrderAsync()`
  - `public async Task<IEnumerable<Customer>> GetAllCustomersAsync()`


# File Naming Conventions

## 1. For Model Files
- **File Name Should Match Model Class Name**: The file name should exactly match the name of the model class it contains, following Pascal case.
- **Example**:
  - `Customer.cs` for `public class Customer`
  - `Order.cs` for `public class Order`
  - `Product.cs` for `public class Product`

## 2. For Data Transfer Objects (DTOs)
- **DTO Suffix**: If a model is used for data transfer (such as an API model or a view model), add the `Dto` suffix to distinguish it from domain models.
- **Examples**:
  - `CustomerDto.cs` for a customer data transfer object.
  - `ProductDto.cs` for a product data transfer object.

## 3. For View Models
- **ViewModel Suffix**: For models that are specifically used to shape data for a view (such as in MVC or Razor Pages), add the `ViewModel` suffix.
- **Examples**:
  - `CustomerViewModel.cs` for a model used in a view.
  - `OrderViewModel.cs` for a model shaping data for an order page.

## 4. For Validation Models
- **Validation Suffix**: If the model is specifically for validation purposes (e.g., input validation in a form), it can have a `Validation` suffix.
- **Examples**:
  - `CustomerValidation.cs` for customer-specific validation logic.
  - `OrderValidation.cs` for order-specific validation logic.

## 5. Use Descriptive Names for Files Containing Multiple Classes
- If a file contains multiple related classes (e.g., in smaller, helper files), the file name should still be descriptive and indicate the overall purpose of the file.
- **Examples**:
  - `OrderHelpers.cs` for various helper methods related to orders.
  - `CustomerExtensions.cs` for extension methods related to customers.

## 6. For Controller Files
- **Controller Suffix**: ASP.NET Core controllers should have the `Controller` suffix to differentiate them from other types of classes.
- **Example**:
  - `CustomerController.cs`
  - `ProductController.cs`

## 7. For Test Files
- **Test File Naming Convention**: Test files should mirror the structure of the code files they are testing. Add a `.Tests` suffix to the project name and use the same file structure.
- **Examples**:
  - `CustomerServiceTests.cs` for testing `CustomerService.cs`
  - `OrderProcessorTests.cs` for testing `OrderProcessor.cs`

## 8. Avoid Special Characters and Spaces
- **Use Only Letters, Numbers, and Underscores**: Avoid using special characters, spaces, or punctuation marks in file names. Stick to alphanumeric characters and underscores.
- **Correct**: `CustomerService.cs`, `Order_Processor.cs`
- **Incorrect**: `Customer Service.cs`, `Order-Processor.cs`

## 9. Keep File Names Short but Descriptive
- **Concise and Descriptive**: While it's important to be descriptive, file names should also remain concise. Avoid overly long names while making sure they still convey the purpose of the file.
- **Example**:
  - **Good**: `OrderManager.cs`
  - **Bad**: `OrderManagementSystemProcessingHandlerLogic.cs`

## 10. For View Files (MVC or Razor Pages)
- **Page/File Name Matches Class or Action**: For view files in ASP.NET Core MVC or Razor Pages, file names should match the associated controller action or Razor Page name.
- **Examples**:
  - `Index.cshtml` for the `Index` action in the `HomeController`.
  - `ProductDetail.cshtml` for a Razor Page associated with product details.

## 11. For Configuration Files
- **Configuration File Naming**: Configuration files should reflect their contents or the settings they define.
- **Examples**:
  - `appsettings.json` for general application configuration settings.
  - `appsettings.Development.json` for development-specific configuration.

# Branch Naming Conventions

## 1. Use Hyphenated, Lowercase Names
- **Lowercase Letters**: Branch names should be written in all lowercase letters to maintain consistency and prevent errors.
- **Hyphens for Separation**: Use hyphens (`-`) to separate words within the branch name.
- **Examples**:
  - `feature/user-authentication`
  - `bugfix/login-error`
  - `hotfix/payment-issue`

## 2. Branch Type Prefixes
- **Prefix Branch Names Based on Type**: Prefix the branch name with a keyword to indicate the type of work being done. This helps identify the purpose of the branch.
  - **feature/**: For new features or enhancements.
  - **bugfix/**: For fixing bugs.
  - **hotfix/**: For urgent or critical fixes.
  - **refactor/**: For refactoring code.
  - **release/**: For preparing a release.
  - **chore/**: For maintenance tasks or other non-functional changes.
  
- **Examples**:
  - `feature/user-profile`
  - `bugfix/signup-validation`
  - `hotfix/payment-processing-error`
  - `refactor/login-methods`
  - `release/v1.2.0`
  - `chore/cleanup-dependencies`

## 3. Use Descriptive Names
- **Be Specific and Descriptive**: Branch names should clearly indicate the purpose of the branch. Avoid vague names like `feature1` or `bugfix2`.
- **Examples**:
  - **Good**: `feature/order-history-page`
  - **Bad**: `feature/1`

## 4. Avoid Special Characters and Spaces
- **Use Only Alphanumeric Characters and Hyphens**: Avoid using spaces, underscores, or special characters in branch names.
- **Correct**: `feature/landing-page`
- **Incorrect**: `feature/landing page`, `feature/landing_page`

## 5. Keep Branch Names Short and Readable
- **Concise**: While being descriptive, branch names should also be concise. Avoid overly long branch names that are hard to read or type.
- **Examples**:
  - **Good**: `feature/login-screen`
  - **Bad**: `feature/create-a-login-screen-with-all-the-user-fields-and-validation`

## 6. Avoid Personal Names or Identifiers
- **Team-Oriented Naming**: Branch names should focus on the task or feature, not the person working on it. This ensures that the branch names are clear and relevant to the whole team.
- **Examples**:
  - **Good**: `feature/user-dashboard`
  - **Bad**: `johns-feature-user-dashboard`

## 7. Keep Consistency Across Projects
- **Standardize Naming Across Projects**: If you are working on multiple repositories or projects, try to keep the branch naming convention consistent across all of them. This makes it easier for developers to switch between repositories.


# Commit Message Conventions

## 1. Use Imperative Mood
- **Imperative Sentences**: Commit messages should be written in the **imperative mood**, as if giving an order or instruction. This is consistent with Git's default commit messages.
  - **Examples**:
    - `Add user authentication`
    - `Fix login error`
    - `Refactor order processing logic`

## 2. Start with a Short, Descriptive Summary
- **Brief and Concise**: The first line of the commit message should be a short, one-line summary of the change (usually less than 50 characters).
- **Example**:
  - **Good**: `Add user profile page`
  - **Bad**: `Added a new page for user profile that shows details`

## 3. Use a Blank Line Between Summary and Description
- **Separate Summary and Description**: If the commit requires further explanation, add a blank line after the summary, followed by a more detailed description of the change. This is optional but recommended for more complex commits.
  - **Example**:
    ```
    Add user profile page
    
    Created a new page to display user details, including name, email, and profile picture.
    The page is linked from the dashboard and includes basic validation for data.
    ```

## 4. Keep the Commit Message Under 72 Characters Per Line
- **Line Length**: For readability, the commit message should be wrapped to 72 characters per line. This makes it easier to read in different Git tools and when viewing the Git history in the terminal.
  - **Example**:
    ```
    Refactor order processing logic to improve performance

    Optimized the way orders are processed to reduce response time by caching
    frequently accessed data. Refactored the database query logic and added
    performance tests.
    ```

## 5. Be Specific and Focused
- **One Purpose Per Commit**: Each commit should have a single, clear purpose. Avoid combining multiple changes into one commit. This makes it easier to understand what was changed and why.
  - **Examples**:
    - **Good**: `Fix bug in user authentication flow`
    - **Bad**: `Fix bug and refactor login logic`

## 6. Use Present Tense
- **Present Tense**: Commit messages should be written in the present tense, as they describe what the commit does to the codebase.
  - **Examples**:
    - `Add login validation`
    - `Refactor checkout process`
    - `Fix button alignment on dashboard`
  
## 7. Capitalize the First Letter of the Commit Message
- **Consistent Capitalization**: Start the commit message with a capital letter for consistency and readability.
  - **Examples**:
    - **Good**: `Add new feature to user profile`
    - **Bad**: `add new feature to user profile`


# Pull Request Conventions


## 1. Use Descriptive PR Titles
- **Clear and Concise**: The title of the pull request should be brief yet descriptive of the changes being made. It should allow the reviewer to quickly understand the purpose of the PR.
- **Format**: Use a consistent format that clearly indicates the type of change (e.g., feature, bug fix, documentation).
  - **Examples**:
    - `feat: Add user authentication functionality`
    - `fix: Correct login error handling`
    - `docs: Update README with new setup instructions`
    - `refactor: Refactor order processing logic`

## 2. Keep PRs Focused and Small
- **One Purpose Per PR**: A PR should address a single, focused change (e.g., a new feature, a bug fix, or a refactor). Large, unfocused PRs are harder to review and can lead to missed issues.
- **Examples**:
  - **Good**: `fix: Correct product display bug`
  - **Bad**: `fix: Fix product bug, refactor checkout, and update docs`


## 3. Use Labels for Better Categorization
- **Labels**: If your repository uses GitHub labels, apply relevant labels to the pull request. This helps categorize PRs (e.g., `bug`, `enhancement`, `documentation`, `help wanted`, etc.).

## 4. Ensure the Branch is Up-to-Date
- **Sync with Main Branch**: Before submitting a pull request, make sure your branch is up-to-date with the target branch (usually `main` or `develop`). This ensures that your changes are based on the most recent code and minimizes merge conflicts.

## 5. Provide Context for Complex Changes
- **Explain Complex Code**: If the code changes are complex or require specific knowledge, provide additional context to help the reviewer understand the reasoning behind certain choices.
- **Example**:
  ```
  The logic in the `OrderService` was refactored to handle edge cases related to payment failures. This involved restructuring the `PaymentGateway` interface to allow for retries.
  ```
