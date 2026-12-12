# Social App Backend

A backend project for a social app built with Java and Spring Boot.

## What I Built
- User management: REST APIs to create, view, update, and delete user profiles.
- Post management: REST APIs to create posts for existing users, list posts, and update or delete them.
- Comments: REST APIs to add comments to existing posts, view comments, and update or delete them.

## Tech Stack
- Java 21
- Spring Boot
- Spring Data JPA
- Maven

## Run Locally

**Prerequisites:** Git, Java 21, and a running MySQL server. The Maven Wrapper is included.

1. In MySQL Workbench, create a fresh database:

   ```sql
   CREATE DATABASE IF NOT EXISTS social_app_local;
   ```

2. Open PowerShell, clone the repository, and start the app:

   ```powershell
   git clone https://github.com/kaushar-mecaps/social-app-backend.git
   cd social-app-backend

   $env:SPRING_DATASOURCE_URL = 'jdbc:mysql://localhost:3306/social_app_local'
   $env:SPRING_DATASOURCE_USERNAME = 'YOUR_MYSQL_USERNAME'
   $env:SPRING_DATASOURCE_PASSWORD = 'YOUR_MYSQL_PASSWORD'

   .\mvnw.cmd spring-boot:run
   ```

   Replace the username and password placeholders with your local MySQL credentials. Hibernate creates the tables in the fresh database on startup.

3. Open `http://localhost:8080/comment/` in your browser or Postman. If no comments have been added yet, the response is `[]`.

  
## API Example: List Comments

Once the app is running locally, send a GET request to list comments:

```bash
curl.exe http://localhost:8080/comment/
```

The API returns a JSON array. If no comments have been added, the response is `[]`.
