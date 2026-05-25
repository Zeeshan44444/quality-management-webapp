# Quality Management Web Application

This repository contains the source code for the **Online Student Service Request Web Application** used in the Assessment 3 Quality Management Report and Presentation.

## Group Members

| Name | Student ID |
|---|---:|
| Kamruzzaman | 65841 |
| Mohammed Dawood | 65789 |
| Srujan Burre | 65926 |
| Kenil Chetan Gevariya | 65395 |

## System Scope

The application supports the main functions discussed in the quality management report:

- student registration and login
- service request submission
- unique reference number generation
- staff/admin request status updates
- appointment booking
- audit trail records
- management reporting summary
- SonarCloud quality analysis
- unit and API tests for coverage

## Run Locally

```bash
npm install
npm start
```

Open the app in a browser:

```text
http://localhost:3000
```

## Demo Staff Login

```text
Email: admin@college.edu
Password: Admin@12345
```

## Run Tests and Generate Coverage

```bash
npm test
```

The coverage report is generated in:

```text
coverage/lcov.info
```

## SonarCloud Setup

This repository includes:

```text
sonar-project.properties
.github/workflows/sonarcloud.yml
```

Before running the GitHub Action, add this repository secret in GitHub:

```text
SONAR_TOKEN
```

The configured SonarCloud organization is:

```text
kamruzzaman
```

The configured project key is:

```text
kamruzzaman_quality-management-webapp
```

If SonarCloud shows a different project key in Project Information, update `sonar-project.properties` accordingly.
