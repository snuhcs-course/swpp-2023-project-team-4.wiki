# Document Revision History
v1.0 - 2023.10.08 Initial version

# System Design
## Frontend
### System Architecture
![flutter_firebase_django.png](https://firebasestorage.googleapis.com/v0/b/swpp-dev.appspot.com/o/flutter_firebase_django.png?alt=media&token=b3c4f42c-8e3e-4314-bfe4-410053176d28&_gl=1*1opc7gl*_ga*MTc4MDIxOTg1My4xNjcxMzUwMDk3*_ga_CW55HF8NVT*MTY5NjY0NzYwNS44LjEuMTY5NjY0NzczOC42MC4wLjA.)

### Implementation Details
![flutter_compose.png](https://firebasestorage.googleapis.com/v0/b/swpp-dev.appspot.com/o/frontend_compose.png?alt=media&token=137b7bcd-b3ff-4a98-b625-a77622e9b33b&_gl=1*1sqs7g4*_ga*MTc4MDIxOTg1My4xNjcxMzUwMDk3*_ga_CW55HF8NVT*MTY5NjY0NzYwNS44LjEuMTY5NjY0ODA4Mi42MC4wLjA.)

### App Architecture
![flutter_frontend.png](https://firebasestorage.googleapis.com/v0/b/swpp-dev.appspot.com/o/frontend_architecture.png?alt=media&token=445210cc-c542-49bb-b81d-577b69858416&_gl=1*15mujyn*_ga*MTc4MDIxOTg1My4xNjcxMzUwMDk3*_ga_CW55HF8NVT*MTY5NjY0NzYwNS44LjEuMTY5NjY0Nzk5OS42MC4wLjA.)

### View
- The code is comprised of implementations of the screens that users see.
- It displays data received from the server to the users and accepts user inputs.
- If any user input is related to business logic, the methods performing those actions are all taken from within the ViewModel.
- If a user's input is not particularly related to business logic, the methods performing those actions are declared and used within the View.


### ViewModel

- The ViewModel acts as a mediator connecting the View and UseCase (business logic). 
- It holds the data to be displayed in the View, and if a user's input from the View is related to business logic, the methods related to those inputs should be declared within the ViewModel.

### Stream

- The Necessity of sharing ViewModel States
    - The main issue with ViewModel is the need for sharing states between ViewModels. A ViewModel shouldn't be too large, and some degree of separation is necessary. For example, the user’s personal information and the list of posts written by the user can both be managed within a single ViewModel since they pertain to user information. However, managing both sets of information within one ViewModel makes it cumbersome and creates problems due to high dependencies. Therefore, it would be appropriate to manage these sets of information in separate ViewModels.
    - However, by dividing the ViewModel, there are definitely cases where multiple ViewModels need to be updated simultaneously. Although I can't think of an example off the top of my head to write here, you would agree that such cases exist. However, in Flutter, using Provider for ViewModel requires context, making it difficult to share states between ViewModels. Using navigatorKey to use context universally also feels like not fully utilizing Flutter itself.
- State Sharing Between ViewModels Using Stream
    - Therefore, if there is a need for ViewModels to share states, we have decided to use Stream. If specific data needs to be data in multiple ViewModels, the data is placed in a Stream, and each ViewModel subscribes to the Stream to update their states.
    - In other words, Stream acts as a mediator that allows multiple ViewModels to share states.
- Separation of Data Calls and Screen Rendering Using Stream
    - Additionally, using Stream allows for the separation of data call logic and screen rendering logic. The implementation method is as follows:
        1. The View receives user input, and the ViewModel makes a data call through the UseCase.
        2. Once the UseCase receives data from the server, it places this data into a Stream.
            - Example
                
                ```dart
                class FetchMembersUseCase {
                  final MemberRepository memberRepository;
                
                  const FetchMembersUseCase({
                    required this.memberRepository,
                  });
                
                  Future<void> call() async {
                    final memberDTOListStatus = await memberRepository.fetchMembers();
                    if (memberDTOListStatus.isFail) {
                
                      return;
                    }
                
                    final List<MemberDTO> memberDTOList = memberDTOListStatus.data;
                    final List<Member> memberList = memberDTOList.map((e) => Member.fromMemberDTO(e)).toList();
                
                    MemberListStream.add(memberList);
                  }
                }
                ```
                
        3. The ViewModel subscribes to the Stream and renders the screen when data is received
    - As stated above, the ViewModel requests data at step 1 and renders the screen at step 3 when data is received, thus separating the two logics.

### UseCase

- A UseCase can be thought of as a specification document that defines the functions needed in this app. All planning intentions should be well encapsulated in the UseCase.
- If a planner who knows a bit of coding wants to check the code, they should be able to confirm the plan by looking at the UseCase.
- UseCases should be as clear and concise as possible.
- **UseCases should only be called from the ViewModel. **They should not be called from the View. UseCases call service_interface and repository_interface internally.

### Repository Interface

- A Repository is defined as the area used when accessing the database from the server.
-  It is named "repository interface" because it is declared as an abstract class for the inversion of dependency.
- For example, the current repository interface includes admin_repository, demand_repository, member_repository, and work_history_repository.

### Repository Implements

- The Repository Interface, a collection of abstract classes, is inherited to implement actual functions. Through this, the Domain Layer can use business logic without knowing the actual internal implementation of the Repository.

## Backend
### System Architecture
![image](https://github.com/snuhcs-course/swpp-2023-project-team-4/assets/55523393/19439c71-9f33-4e11-b89d-0b7507517fcf)
- Controller (Server-Side Logic):
    - Processes requests from the client, executes business logic, interacts with the model, and sends back the response.
    - Implement using backend frameworks ‘Django’.
- Model (Data Handling):
    - Responsible for data retrieval, storage, and processing.
    - Interacts with databases, external APIs, or other data sources.
    - Implement using ORM tools, database drivers, or data handling libraries.
- Database
    - Stores users’ emotional state records, investment decisions, and other relevant data.
    - Consider using SQL databases ‘MySQ’L for structured data, or NoSQL databases MongoDB for flexible data schema.

### Class Diagrams and Data Models
![image](https://github.com/snuhcs-course/swpp-2023-project-team-4/assets/55523393/39a62de4-cfa0-4a1f-b6fb-a98a92ef1830)

### Implementation Details
**1. APIs (Application Programming Interfaces):**
- User API:
    - Endpoint: /api/user
    - Methods:
        - GET /:id: Retrieves user data based on User ID.
        - POST /create: Creates a new user with the given data.
        - PUT /update/:id: Updates user data for the specified User ID.
    
- Emotion Data API:
    - Endpoint: /api/emotion
    - Methods:
        - GET /:id: Retrieves emotion data for a specific user.
        - POST /create: Logs new emotion data entry for a user.
        - PUT /update/:id: Updates a specific emotion data entry.

- Investment Data API:
    - Endpoint: /api/investment
    - Methods:
        - GET /:id: Retrieves investment data for a specific user.
        - POST /create: Logs new investment data entry for a user.
        - PUT /update/:id: Updates a specific investment data entry.

**2. External Libraries:**
- Backend: Mongoose: An ODM library for MongoDB and Node.js, which manages relationships between data, provides schema validation, and translates between objects in code and representation in MongoDB.
- Database: MongoDB: A NoSQL database that uses JSON-like documents with optional schemas. Good for flexibility and scalability.


# Testing Plan (starting from Iteration 3)
**1. Unit Testing & Integration Testing:**

Framework:
- Backend: Mocha & Chai: Mocha provides a test-running environment, while Chai offers various assertion styles.
- Coverage Goals: Aim for at least 80% code coverage for both frontend and backend components.
- Procedure: Integration Testing, create tests that cover the interaction between multiple units (e.g., function calls, data flow).

**2. Acceptance Testing:**
- User Case 1: User Registration & Login
    - As a: new user,
    - I want to: register and log in to the app,
    - So that: I can use the personalized features of the app.
- User Case 2: Recording Emotion Data
    - As a: registered user,
    - I want to: record my daily emotion state easily,
    - So that: the app can analyze my emotion trends over time.
- User Case 3: Viewing Investment Recommendations
    - As a: registered user,
    - I want to: receive and view personalized investment recommendations,
    - So that: I can make informed investment decisions based on my emotion state.
- User Case 4: Tracking Investment Performance
    - As a: registered user,
    - I want to: track the performance of my past investments,
    - So that: I can understand how well I’ve done and learn from past decisions.



