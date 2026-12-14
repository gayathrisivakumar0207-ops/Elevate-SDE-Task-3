# Certificate Issuing & Verification Platform – Backend

## About the Project

This project is a backend application that allows users to submit certificate applications, track their application status, and verify certificates. Admins can approve, reject, and revoke certificates.

## Technologies Used

Node.js

Express.js

JavaScript

## Backend

REST API

JWT Authentication

Express Middleware

## Database

- SQLite
- Tables: Applications, Certificates, Admins

## How the Application Works

1. Users submit applications with their personal details.

2. The system generates a unique Application ID.

3. Users can track their application status.

4. Admin logs in to view applications.

5. Admin approves or rejects applications.

6. When approved, a certificate is automatically generated.

7. Users can verify certificates using the Certificate ID.

8. Admin can revoke issued certificates.

## Input

Name

Phone Number

Gender

City

State

Admin Username and Password

Application ID / Certificate ID

## Output

Application submission confirmation and Application ID

Application status (Pending, Approved, Rejected)

Certificate details and verification status (Valid, Revoked)

Admin login confirmation

## What I Learned

Gained knowledge of backend development.

Improved my understanding of API creation and integration.

Learned to store and manage data using SQLite.

Understood how admin authentication works.

Practiced testing and debugging APIs.

Improved my problem-solving and coding skills.
