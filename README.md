# Job Application Tracker

A full-stack web application for managing job applications and tracking recruitment progress.

就職活動における応募情報や選考状況を管理するフルスタックWebアプリケーションです。

---

## Overview

Job Application Tracker is a full-stack web application for managing job applications and tracking recruitment progress. Users can organize their applications through an interactive Kanban-style board.

就職活動における応募情報や選考状況を管理するフルスタックWebアプリケーションです。カンバン形式のボードを使って、応募状況を視覚的に管理できます。

The application includes session-based authentication and ownership-based access control to help protect users' personal application data.

セッションベースの認証とユーザーごとのアクセス制御を実装し、応募情報を安全に管理できるようにしています。

## Features

### 1. User Authentication

- User registration and login
- Session-based authentication
- Password hashing with BCrypt
- CSRF protection
- User-specific data access

**Registration**

<img src="./demo/register.gif" width="350" />

**Login**

<img src="./demo/login.gif" width="350" />

### 2. Application Management

- Create new job applications
- View application details
- Edit existing application information
- Delete applications
- Record company names, positions, application dates, and notes

**Add Application**

<img src="./demo/add-application.gif" width="350" />

**Edit Application**

<img src="./demo/edit-application.gif" width="350" />

**Delete Application**

<img src="./demo/delete-application.gif" width="350" />

### 3. Application Tracking

- Kanban-style application board
- Organize applications by recruitment status
- Move applications between stages using drag and drop
- Search applications by company name

**Drag and Drop**

<img src="./demo/drag-and-drop.gif" width="350" />

**Search Applications**

<img src="./demo/search.gif" width="350" />

---

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite, CSS |
| Backend | Java 21, Spring Boot, Spring Data JPA |
| Database | MySQL |
| Authentication | HTTP Session, BCrypt |
| Security | CSRF Protection, Ownership-based Access Control, Cookie Security, Content Security Policy |
| Infrastructure | Docker, Docker Compose |
| Communication | REST API |

## Architecture

The application follows a frontend-backend architecture with separate components for the frontend, backend, and database.

**Frontend**
- React handles the user interface and application state.
- Communicates with the backend through REST APIs.

**Backend**
- Spring Boot handles business logic and API requests.
- Spring Data JPA manages database operations.
- Handles authentication, session management, and authorization.

**Database**
- MySQL stores user accounts and job application records.
- Each application is associated with its owner through a user relationship.

**Container Environment**
- Docker Compose manages the frontend, backend, and database services.
- Containers communicate through a dedicated Docker network.
- Environment variables are used to manage configuration.
- Database data is persisted using a Docker volume.

## Security

Security has been considered in both application development and the container environment.

アプリケーションの開発だけでなく、実行環境のセキュリティにも配慮しています。

**Application Security**

- BCrypt password hashing — BCryptによるパスワードのハッシュ化
- Session-based authentication with Spring Security — Spring Securityを利用したセッションベースの認証
- CSRF protection — CSRF対策
- Ownership-based authorization — ユーザーごとのデータアクセス制御
- SameSite and HttpOnly cookie settings — CookieのSameSite・HttpOnly設定
- Content Security Policy (CSP) — CSPによるスクリプトなどの読み込み元の制限

**Container Security**

- Non-root user (`appuser`) — root権限を使用しないコンテナ実行
- Dropped Linux capabilities — 不要なLinux capabilitiesの削除
- No privilege escalation — 権限昇格の防止
- Read-only filesystem — 読み取り専用ファイルシステム
- `tmpfs` for temporary writable storage — 一時的な書き込み領域へのtmpfsの使用
- Restricted MySQL application user — 必要な権限に制限したMySQLアプリケーションユーザーの使用

These measures follow the principle of least privilege and help reduce the potential impact of a security compromise.

最小権限の原則を意識し、コンテナやデータベースに必要以上の権限を与えないことで、万が一侵害された場合の影響を抑えることを目指しています。

## What I Learned

- Building a full-stack application using React and Spring Boot
- Designing and implementing REST APIs
- Managing frontend and backend communication
- Implementing session-based authentication and authorization
- Understanding password hashing and CSRF protection
- Configuring secure cookie settings and HTTP security headers
- Designing relational database structures
- Managing multi-container environments with Docker Compose
- Applying container security practices and the principle of least privilege

## Future Improvements

- Application sorting and advanced filtering
- Recruitment deadlines and email tracking
- To-do and memo features
- AI-powered job description analysis
- Cloud deployment using AWS

---

## Running Locally with Docker

### Prerequisites

- Git
- Docker Desktop (including Docker Compose)

### 1. Clone the repository

```bash
git clone https://github.com/HanKwan/Job-application-tracker.git
cd Job-application-tracker
```

### 2. Build and start the application

Navigate to the backend directory, where the Docker Compose file is located.

```bash
cd backend
docker compose up --build
```

This command builds the frontend and backend images, starts the containers, and initializes the MySQL database.

### 3. Access the application

Once the containers are running, open the frontend in your browser:

- **Application:** http://localhost:5173

The React frontend communicates with the Spring Boot backend through REST APIs running on port `8080`.

### 4. Stop the application

Press `Ctrl + C` in the terminal, then run:

```bash
docker compose down
```

Database data is stored in a Docker volume and is preserved when the containers are stopped and removed.
