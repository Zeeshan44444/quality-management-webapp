# Online Student Service Request Web Application

This code base supports the Assessment Item 3 quality-management report. It implements a simple three-tier web application for student service requests and includes configuration for SonarCloud/SonarQube-style analysis.

## Group Members

| Name | Student ID |
|---|---:|
| Kamruzzaman | 65841 |
| Mohammed Dawood | 65789 |
| Srujan Burre | 65926 |
| Kenil Chetan Gevariya | 65395 |

## Implemented Functional Requirements

- Student registration and login using email and password.
- Student service request submission with request type, description and document metadata.
- Mandatory-field validation before request creation.
- Unique request reference number generation.
- Staff/admin status update workflow: Submitted, In Review, Pending Student Action, Approved, Rejected and Closed.
- Appointment booking linked to a service request.
- Audit trail for registration, login, request creation, status change and appointment booking.
- Management summary report for pending, completed and average response time.

## Technology Stack

- Node.js
- Express.js
- HTML, CSS and browser JavaScript frontend
- In-memory data store for demonstration and testing
- Jest and Supertest for automated tests and coverage
- SonarCloud configuration through `sonar-project.properties`

## How to Run Locally

1. Install Node.js 20 or later.
2. Open this folder in terminal.
3. Install dependencies:

```bash
npm install
```

4. Start the application:

```bash
npm start
```

5. Open the browser:

```text
http://localhost:3000
```

## Default Staff Login

```text
Email: admin@college.edu
Password: Admin@12345
```

Students can register from the web page.

## Run Tests and Generate Coverage

```bash
npm test
```

This creates `coverage/lcov.info`, which SonarCloud can import for coverage reporting.

## SonarCloud Setup

1. Create a GitHub repository and upload this full project folder.
2. In SonarCloud, click **Analyze a new project** and select the repository.
3. In SonarCloud account security settings, generate a token.
4. In GitHub repository settings, add a repository secret named `SONAR_TOKEN`.
5. Push changes to the `main` branch.
6. GitHub Actions will run tests and send analysis results to SonarCloud.

## Quality Management Notes

This project is intentionally modular so that SonarCloud can analyse reliability, maintainability, security, coverage and duplication. The route layer handles HTTP requests, the service layer contains business rules, the utility layer handles password hashing, reference generation and validation, and the data layer centralises application state for the prototype.
