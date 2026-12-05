# Cloud File Management System

A full-stack cloud-based web application built with React and Node.js, integrating AWS services for file storage and database management. The project demonstrates cloud application development, REST API integration, authentication, and scalable storage architecture.

## Project Overview

The Cloud File Management System provides a web-based interface for users to interact with application data and manage files through cloud infrastructure.

The application consists of two main components:

- **Frontend:** A React-based interface for user interaction, data management, and file operations.
- **Backend:** A Node.js and Express server that handles API requests, authentication, database operations, and AWS service integration.

## Features

- User authentication using JSON Web Tokens (JWT).
- RESTful API development with Node.js and Express.
- File upload and storage using AWS S3.
- Database integration for application data management.
- CRUD operations through the React frontend.
- Client-server communication using Axios.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, Axios, React Router |
| Backend | Node.js, Express.js |
| Authentication | JWT |
| Database | PostgreSQL (AWS RDS) / DynamoDB |
| Cloud Storage | AWS S3 |
| Version Control | Git, GitHub |

## Project Architecture

The application follows a client-server architecture:

1. Users interact with the React frontend.
2. The frontend sends HTTP requests to the Express backend.
3. The backend handles authentication and application logic.
4. AWS S3 manages file storage.
5. The database stores and retrieves application data.

## Getting Started

### Prerequisites

- Node.js and npm
- Git
- AWS account with the required permissions
- AWS S3 bucket
- PostgreSQL or DynamoDB configuration

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/alishban18/cloud-file-management-system.git
cd cloud-file-management-system
```

**2. Install backend dependencies**

```bash
cd backend
npm install
```

**3. Configure environment variables**

Create a `.env` file in the backend directory and configure the required values:

```env
PORT=5000
JWT_SECRET=your_jwt_secret
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=your_aws_region
AWS_S3_BUCKET=your_bucket_name
DATABASE_URL=your_database_connection_string
```

Use only the variables required by your implementation. Never commit actual credentials or secrets to GitHub.

**4. Start the backend**

```bash
node server.js
```

**5. Install and start the frontend**

Open another terminal:

```bash
cd frontend
npm install
npm start
```

## Project Structure

```text
cloud-file-management-system/
├── frontend/
│   ├── src/
│   └── package.json
├── backend/
│   ├── server.js
│   ├── routes/
│   ├── controllers/
│   └── package.json
└── README.md
```

*The structure above is illustrative; adjust it to match the actual repository.*

## Learning Outcomes

- Full-stack web application development.
- REST API design and integration.
- Cloud storage integration using AWS S3.
- Database connectivity and management.
- Authentication and application security fundamentals.
- Client-server architecture and cloud computing concepts.

## License

This project was developed as part of an academic cloud computing project.
