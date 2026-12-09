# Security Review - Smart Task Manager

## 1. User Access Levels

- Member: Can create, view, update, and delete their own tasks.
- Manager: Can manage tasks belonging to team members.
- Admin: Has full access to users, tasks, and system settings.

## 2. Sensitive Endpoints

- POST /users
- GET /users
- GET /tasks
- POST /tasks
- PUT /tasks/{id}
- DELETE /tasks/{id}

All sensitive endpoints must verify authentication and authorization.

## 3. Security Risks

1. Unauthorized Access
2. Weak Passwords
3. Privilege Escalation
4. Data Leakage
5. Input Validation Attacks

## 4. Security Solutions

- Use authentication and authorization checks.
- Use secure password hashing.
- Validate user roles on the server.
- Restrict access to private information.
- Validate all user inputs.

## Conclusion

The Smart Task Manager should use secure authentication,
role-based access control, and input validation to protect
user data.
