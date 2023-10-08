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

- 사용자가 보는 화면을 구현하는 코드로 이루어져 있습니다.
- 사용자에게 서버에서 받은 데이터를 보여주고, 사용자의 입력을 받아들입니다.
- 만약 사용자의 어떠한 입력이 비즈니스 로직과 관련되어 있다면, 해당 동작을 수행하는 메서드는 모두 ViewModel 내부에서 가져옵니다. 만약 사용자의 어떠한 입력이 딱히 비즈니스 로직과 관련되어 있지 않다면, 해당 동작을 수행하는 메서드는 뷰 내부에 선언해서 사용합니다.

### ViewModel

- View와 UseCase(비즈니스 로직)을 이어주는 중개자입니다.
- View에서 보여줘야 할 데이터를 가지고 있는 영역이며, View에서 발생한 사용자의 입력이 비즈니스 로직과 관련되어 있다면 해당 메서드는 모두 ViewModel 내부에 선언되어 있어야 합니다.

### Stream

- ViewModel 상태 공유의 필요성
    - ViewModel에서 가장 문제가 되는 것은 ViewModel 끼리의 상태 공유입니다. ViewModel은 너무 커선 안되고, 어느정도의 분리가 필요합니다. 예를 들자면, 사용자의 개인정보와 사용자가 작성한 글 목록 모두, 사용자의 정보에 해당하기 때문에 하나의 ViewModel에서 관리할 수 있습니다. 하지만 두 정보를 하나의 ViewModel로 관리하는 것은 ViewModel을 비대하게 하고, 의존성을 너무 높이는 문제가 있습니다. 따라서 두 정보는 각각의 ViewModel로 분리하는 것이 적절할 것입니다.
    - 하지만 ViewModel을 나눔으로써, 분명 여러 개의 ViewModel이 동시에 업데이트되어야하는 경우도 존재합니다. 예시가 바로 생각나지 않아 여기 작성하지는 못하지만, 해당 경우가 존재함은 공감하시리라 봅니다. 그러나 Flutter에서는 Provider로 ViewModel을 사용할 때 context가 필요하기 때문에, 뷰모델끼리 상태를 공유하는 것이 분명 어려운 점이 있습니다. context를 범용적으로 사용하기 위해 navigatorKey를 사용하는 것도, Flutter 자체를 잘 활용하지 못한다는 생각이 듭니다.
- Stream을 이용한 ViewModel 상태 공유
    - 따라서, ViewModel 끼리 상태 공유가 필요하다면 Stream을 이용하기로 결정했습니다. 만약 특정 데이터가 여러 뷰모델의 데이터를 모두 업데이트해야할 필요가 있다면, 해당 데이터를 Stream에 넣어주고, 각각의 뷰모델들이 Stream을 구독해서 상태를 업데이트합니다.
    - 즉, Stream은 여러 ViewModel이 상태를 공유할 수 있도록 이어주는 중개자 역할을 수행합니다.
- Stream을 이용한 데이터 호출과 화면 렌더링의 분리
    - 또한 Stream을 사용하면 데이터 호출 로직과 화면 렌더링 로직을 분리할 수 있습니다. 구현 방식은 다음과 같습니다.
        1. View에서 사용자 입력을 받아, ViewModel이 UseCase를 통해 데이터 호출.
        2. UseCase는 서버에서 데이터를 받으면, 이 데이터를 Stream에 넣음.
            - 예시
                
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
                
        3. ViewModel은 Stream을 구독하고 있다가, 데이터가 들어오면 화면을 렌더링.
    - 위와 같이 뷰모델은 1번에서 데이터를 요청하고, 3번에서 데이터가 들어왔을 때 화면을 렌더링하여 두 로직을 분리할 수 있습니다.

### UseCase

- UseCase란, 이 앱에서 필요한 기능을 정의해놓은 기능 명세서라고 생각하시면 됩니다. 모든 기획 의도는 UseCase에 잘 담겨있어야 합니다.
- 만약 코딩을 조금 할 줄 아는 기획자가 코드를 확인하고 싶어한다면, UseCase를 보여주어서 기획을 확인할 수 있도록 해야합니다.
- UseCase는 최대한 명확하고 간결해야합니다.
- **UseCase는 뷰모델에서만 호출되어야 합니다. View에서 UseCase를 호출하는 경우는 존재해서는 안됩니다.** UseCase는 내부에서 service_interface, repository_interface를 호출합니다.

### Repository Interface

- Repository란, 서버에서 db에 접근하는 기능을 이용할 때의 영역으로 정의내렸습니다.
- 의존성 역전을 위해 abstrace class로 선언했기 때문에, “repository interface”라 이름지었습니다.
- 예시로, 현재 repository interface에는 admin_repostory, demand_repository, member_repository, work_history_repository가 있습니다.

### Repository Implements

- 추상 클래스의 집합인 Repository Interface를 상속해서, 실제 기능을 구현합니다. 이를 통해, Domain Layer에서는 Repository의 실제 내부 구현을 알지 않고도 비즈니스 로직을 사용할 수 있습니다.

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
- Security Measures:  Implement standard security practices, including but not limited to, using HTTPS, protecting against SQL injection and Cross-site Scripting (XSS), and securing user data.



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



