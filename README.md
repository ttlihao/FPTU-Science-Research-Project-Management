# FPTU Science Research Project Management (SRPM)

A back-end Web API for managing scientific research projects at FPT University, from project announcement and proposal submission through appraisal, execution, funding requests and published results.

> **Deployment status:** the project was deployed to Azure with CI/CD through GitHub Actions. The Azure account has since expired, so there is no live instance.

## Table of contents

- [Project documentation](#project-documentation)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [User roles](#user-roles)
- [Features](#features)
  - [Authentication and accounts](#authentication-and-accounts)
  - [Research fields and majors](#research-fields-and-majors)
  - [Projects and proposals](#projects-and-proposals)
  - [Milestones and tasks](#milestones-and-tasks)
  - [Appraisal and evaluation](#appraisal-and-evaluation)
  - [AI-assisted review](#ai-assisted-review)
  - [Documents and signatures](#documents-and-signatures)
  - [Funding transactions](#funding-transactions)
  - [Project results](#project-results)
  - [Notifications](#notifications)
  - [Dashboard](#dashboard)
  - [System administration](#system-administration)
- [Getting started](#getting-started)
- [Team](#team)

## Project documentation

The [Final Project Report](SU25SE098_Final%20Project%20Report_SRPM.docx) (project code SU25SE098, Word, about 77 MB) covers the project introduction, management plan, software requirements, design and testing. Download the file to read it.

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | ASP.NET Core 8 Web API |
| Database | SQL Server with Entity Framework Core 8 |
| Authentication | JWT bearer tokens, Google sign-in |
| Real-time | SignalR |
| AI | OpenAI chat and embedding models |
| File storage | Azure Blob Storage |
| Secrets | Azure Key Vault |
| Email | FluentEmail (SMTP) with Razor templates |
| Mapping and docs | Mapster, Swagger |

## Architecture

The solution has three layers:

```
SRPM/
├── SRPM_APIServices    # Controllers, middleware, startup and dependency injection
├── SRPM_Services       # Business logic, request/response models, AI, email, background jobs
└── SRPM_Repositories   # EF Core models, DbContext, repositories, Unit of Work
```

Long-running work, such as AI evaluation, runs in an in-process background queue. Clients can check or cancel a job through `/api/background-task/{taskId}`.

## User roles

| Role | Main responsibilities |
| --- | --- |
| Staff | Creates projects and administers the system |
| Host Institution | Creates research projects |
| Principal Investigator | Enrolls in a project, submits a proposal, leads the team and requests funding |
| Researcher | Takes part in project work and tasks |
| Appraisal Council | Evaluates proposals and project stages |

## Features

### Authentication and accounts
- Google sign-in, with allowed email domains set in the system configuration
- Email and password login
- Password reset using a one-time code (OTP) sent by email
- Role switching between Principal Investigator and Researcher
- Account and user-role management, including activate and deactivate

### Research fields and majors
- Manage research fields and majors
- Link projects to majors and tags

### Projects and proposals
- Create, search, update and delete research projects
- Principal Investigators enroll in an open project to create a proposal
- Approving a proposal rejects the other submitted proposals for the same project and notifies the teams
- "My projects" view based on the signed-in user's role

### Milestones and tasks
- Break a project into milestones and tasks
- Assign members to tasks and track status (To Do, In Progress, Completed, Overdue)
- Create milestones and tasks from document content

### Appraisal and evaluation
- Create appraisal councils and assign them to projects
- Multi-stage evaluation, starting with outline approval
- Individual evaluations from each reviewer

### AI-assisted review
- Scores a proposal out of 100 on five criteria: purpose and significance (10), methodology (20), content and expected outcomes (40), team capability (20) and budget (10)
- Summarizes long documents in chunks before review
- Checks similarity against other projects using text embeddings and cosine similarity
- Runs in the background and can be regenerated

### Documents and signatures
- Upload and manage project documents
- View a researcher's science CV
- Sign documents with a signature image; its SHA-256 hash is stored and used for later validation
- Upload, retrieve and delete images in Azure Blob Storage

### Funding transactions
- Principal Investigators request funds for a project or evaluation stage
- The amount must match the declared cost and fall within the configured range
- List, view and update transaction status

### Project results
- Record project results and their publications

### Notifications
- Real-time notifications over SignalR (`/notificationhub`)
- Email notifications
- Read status for each user

### Dashboard
- System, project, transaction and milestone statistics
- Council, user-role and major distribution
- Time-series data

### System administration
- Configurable settings, such as allowed email domains and funding limits
- Global exception handling

## Getting started

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server
- An OpenAI API key
- An SMTP account for email
- An Azure Storage connection string (only for image upload)

### 1. Clone

```bash
git clone https://github.com/ttlihao/FPTU-Science-Research-Project-Management.git
cd FPTU-Science-Research-Project-Management/SRPM
```

### 2. Turn off Azure Key Vault for local runs

In `SRPM_APIServices/Program.cs`, comment out the `builder.Configuration.AddAzureKeyVault(...)` block.

### 3. Add configuration

Create `SRPM_APIServices/appsettings.json`.

```json
{
  "ProdConnection": "Server=localhost;Database=SRPM;Trusted_Connection=True;TrustServerCertificate=True",
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=SRPM;Trusted_Connection=True;TrustServerCertificate=True"
  },
  "Jwt": {
    "Key": "<random string, at least 32 characters>",
    "Issuer": "SRPM",
    "Audience": "SRPM"
  },
  "OpenAI-APIKey": "<your OpenAI key>",
  "OpenAI": { "ChatModel": "gpt-4o-mini", "EmbeddingModel": "text-embedding-3-small" },
  "FluentEmail": { "Address": "<sender email>", "Host": "smtp.gmail.com", "Port": 587 },
  "FluentEmail-AppPassword": "<app password>",
  "storage-account-key": "<Azure Storage connection string>",
  "AllowedEmailDomain": "fe.edu.vn",
  "ErrorRedirectUrl": "http://localhost:5173/error",
  "WebsiteURL": "http://localhost:5173"
}
```

### 4. Create the database

```bash
dotnet tool install --global dotnet-ef --version 8.*
cd SRPM_Repositories
dotnet ef migrations add InitialCreate
dotnet ef database update
cd ..
```

The database starts empty. Add the roles, the allowed email domain and the funding limits before using the related features.

### 5. Run

```bash
dotnet run --project SRPM_APIServices
```

Open `/swagger` on the address shown in the terminal. JSON fields and routes use kebab-case.

## Team

| Member | Role |
| --- | --- |
| [@ttlihao](https://github.com/ttlihao) | Developer |
| Hoang | Back-end developer |