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

  
## API Example: List Comments

Once the app is running locally, send a GET request to list comments:

```bash
curl.exe http://localhost:8080/comment/
```

The API returns a JSON array. If no comments have been added, the response is `[]`.
