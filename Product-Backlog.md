Product Backlog

## 1. Functional Requirements (FRs)
*Features and functions the system must support.*

| ID | User Story / Requirement Description | Priority | Sprint | Status | Linked Issue |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-01** | As a user, I want to register with an email so I can access the system. | 🔴 High | Sprint 1 | **Done** | [#14](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/14) |
| **FR-02** | As a Student, I want to be able to create/read/complete tasks | 🟡 Medium | Sprint 1 | **Done** | [#17](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/17) |
| **FR-03** | As a Student, I want my assignments to be automatically ranked by what is due first | 🟡 Medium | Sprint 1 | **Done** | [#18](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/18) |
| **FR-04** | As a Student, I want to access my pomodoro so that I know how long i should study and take a break. | 🟡 Medium | Sprint 1 | **Done** | [#19](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/19) |
| **FR-05** | As a Student, I want to view my session history so that I can work on previous assignments I did not finish. | 🟡 Medium | Sprint 1 | **Done** | [#20](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/20) |
| **FR-06** | As a Student, I want my assignments to be automatically prioritized by due date and grade weight, so that I can focus on the most important tasks first. | 🟡 Medium | Sprint 2 | **Done** | [#27](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/27) |
| **FR-07** | As a Student, I want to be able to edit my tasks in case anything changes, like the due date. | 🟡 Medium | Sprint 2 | **Done** | [#28](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/28) |
| **FR-08** | As a Student, I want to be able to configure my pomodoro length to meet my needs. | 🟡 Medium | Sprint 2 | **Done** | [#29](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/29) |
| **FR-10** | As a Student, I want to know what assignment i should work on next based on its priority. | 🟡 Medium | Sprint 2 | **Done** | [#30](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/30) |
| **FR-11** | As a Student, I want to be notified of when my timer is up, when assignments are due, and other important aspects | 🟡 Medium | Sprint 2 | **Done** | [#46](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/46) |
| **FR-12** | As a Student, I want an indicator of when I have made progress | 🟡 Medium | Sprint 2 | **Done** | [#47](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/47) |
| **FR-13** | As a Student, I want to a recap of what I have worked on for this week, so that i can refresh my mind. | 🟡 Medium | Sprint 2 | **Done** | [#48](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/48) |
| **FR-14** | As a Student, I want to know how many days I have checked into the app. or have performed tasks. | 🟡 Medium | Sprint 2 | **Done** | [#49](https://github.com/UNO-CSCI4830/ProcrastinAide/issues/49) |

## 2. Non-Functional Requirements (NFRs)
*System attributes such as security, reliability, performance, and maintainability.*

| ID | Requirement Description | Priority | Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-01** | Route Security & State Consistency: The application must utilize Route Guards to prevent unauthorized access to protected pages and maintain a persistent Authentication State Signal across all client-side navigation. | 🔴 High | **Met** | N/A |
| **NFR-02** | Data Security: Firestore Security Rules must be configured so that a logged-in student can only read and write their own task data. | 🔴 High | **Met** | Verified via Security Rules Unit Test |
| **NFR-03** | Data Availability: Trivia questions must be loaded from a local JSON file to ensure instant access without requiring an API call or internet connection. | 🟡 Medium | **Met** | Constraint: Content must be filtered to exclude sensitive topics|
| **NFR-04** | Offline Availability: The application must allow users to initiate and complete a Pomodoro study session and access locally cached tasks while the device has zero network connectivity. | 🔴 High | **Met** | N/A |
| **NFR-05** | Session Recoverability: The system must persist the state of an active session (remaining time and current task) upon termination, allowing the user to resume exactly where they left off. | 🟡 Medium | **In Progress** | N/A|
