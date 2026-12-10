# Smart Contact Manager (SCM)

A server-rendered contact-management web app built with **Spring Boot 3**, **Thymeleaf** and **MySQL**. Users sign up (or sign in with Google / GitHub), manage a personal address book, chat with other users, keep a to-do list and send email to contacts. An admin role gets a dashboard with usage analytics and user management.

## Features

**Authentication & accounts**
- Email + password registration (BCrypt-hashed) and form login
- OAuth2 login with **Google** and **GitHub**; profile picture is mirrored to Cloudinary for Google accounts
- Role-based redirect after login: `ROLE_ADMIN` → `/admin/dashboard`, everyone else → `/user/profile`
- Disabled accounts are rejected at login (form and OAuth)
- Profile view / edit with social links and profile picture upload

**Contacts** (`/user/contacts`)
- Add, view, edit, delete, delete-all; mark favourites
- Contact photo upload (Cloudinary, cropped to 500×500)
- Paginated list (10 per page) with search by name, email or phone
- **Excel import** (`.xlsx` / `.xls`) and **export** (`.xlsx`)
- Send an email to a contact via SMTP

**Messaging** (`/user/message`)
- One-to-one chat between registered users (messages stored in `messages` table)

**Dashboard / to-do** (`/user/dashboard`)
- Per-user stats (total / favourite contacts, last update) and an AJAX to-do list

**Feedback**
- Users submit a rating + message; top-rated feedback is shown on the public `/about` page

**Admin** (`/admin/**`, `ROLE_ADMIN` only)
- Charts (Chart.js): contacts per day / month / year, favourites vs. total, per-user share of contacts and to-dos, feedback rating distribution
- List, search, view, edit, enable/disable and delete users

## Tech stack

| Layer | Technology |
|---|---|
| Language / runtime | Java 17 |
| Framework | Spring Boot 3.3.1 (Web, Data JPA, Security, OAuth2 Client, Validation, Mail, Actuator, DevTools) |
| Templates | Thymeleaf |
| Database | MySQL 8 (Hibernate `ddl-auto=update`) |
| Media storage | Cloudinary (`cloudinary-http5` 2.0.0) |
| Spreadsheets | Apache POI 5.2.3 |
| Frontend | Tailwind CSS 3.4 + Flowbite 2.4, Font Awesome, SweetAlert2, Chart.js (CDN), vanilla JS |
| Build | Maven (wrapper included), Docker multi-stage build |
| Misc | Lombok |

## Project structure

```
.
├── pom.xml
├── Dockerfile
├── tailwind.config.js / package.json     # Tailwind build only
└── src/main
    ├── java/com/scm/scm
    │   ├── ScmApplication.java           # entry point + default admin seeding
    │   ├── config/                       # SecurityConfig, OAuth/login/failure handlers, Cloudinary bean
    │   ├── controllers/                  # Page, User, Contact, Message, Todo, Feedback, Admin, Auth, Api
    │   ├── entities/                     # User, Contact, Message, Todo, Feedback, SocialLink, Providers
    │   ├── forms/                        # form-binding / validation DTOs
    │   ├── helpers/                      # constants, Excel helper, session messages, misc utils
    │   ├── repository/                   # Spring Data JPA repositories
    │   └── services/ (+ impl/)           # business logic, email, image upload, UserDetailsService
    └── resources
        ├── application.properties
        ├── templates/                    # Thymeleaf views (public, user/, admin/, fragments/)
        └── static/ (css, js, images)
```

## Route overview

| Path | Access | Purpose |
|---|---|---|
| `/`, `/home`, `/about`, `/services`, `/contact`, `/login`, `/register` | public | marketing & auth pages |
| `/do-register` (POST), `/authenticate` (POST), `/do-logout` | public | register / login / logout |
| `/oauth2/authorization/{google,github}` | public | OAuth2 sign-in |
| `/user/profile`, `/user/edit`, `/user/dashboard`, `/user/feedback` | authenticated | profile, dashboard, feedback |
| `/user/contacts[/add\|/search\|/view/{id}\|/update/{id}\|/delete/{id}\|/delete/all\|/export\|/upload]` | authenticated | contact CRUD, import/export |
| `/user/message`, `/user/message/{receiverId}`, `POST /user/message/send`, `/user/message/mail/{contactId}` | authenticated | chat and email |
| `POST /user/dashboard/add`, `DELETE /user/dashboard/delete/{id}` | authenticated | to-do AJAX endpoints |
| `/admin/dashboard`, `/admin/manage`, `/admin/user/{view,edit,update,delete}` | `ROLE_ADMIN` | admin console |
| `GET /api/contacts/{id}` | public (see Known issues) | contact as JSON |

## Getting started

### Prerequisites
- JDK 17+
- MySQL 8 (local or hosted)
- A Cloudinary account, Google and GitHub OAuth apps, and an SMTP account (e.g. Gmail app password)
- Node.js (only if you change styles and need to rebuild Tailwind)

### 1. Configure

Edit `src/main/resources/application.properties` — **or better, override every value with environment variables** (Spring maps `SPRING_DATASOURCE_URL`, etc.):

```properties
server.port=8081

spring.datasource.url=jdbc:mysql://<host>:<port>/<db>
spring.datasource.username=<user>
spring.datasource.password=<password>

spring.security.oauth2.client.registration.google.client-id=<id>
spring.security.oauth2.client.registration.google.client-secret=<secret>
spring.security.oauth2.client.registration.google.scope=email,profile
spring.security.oauth2.client.registration.github.client-id=<id>
spring.security.oauth2.client.registration.github.client-secret=<secret>
spring.security.oauth2.client.registration.github.scope=email,profile

cloudinary.cloud.name=<name>
cloudinary.api.key=<key>
cloudinary.api.secret=<secret>

spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=<address>
spring.mail.password=<app-password>
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

OAuth redirect URIs to register: `http://localhost:8081/login/oauth2/code/google` and `http://localhost:8081/login/oauth2/code/github`.

Tables are created automatically (`spring.jpa.hibernate.ddl-auto=update`).

### 2. Run

```bash
./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run
```

App: <http://localhost:8081>

### 3. Default admin

On first start `ScmApplication` seeds an admin account (`admin@scm`) if none exists. The password is hard-coded in `ScmApplication.java` — **change it immediately** or replace the seeding with an env-driven value.

### 4. Build the JAR / Docker

```bash
./mvnw clean package -DskipTests
java -jar target/scm-0.0.1-SNAPSHOT.jar
```

```bash
docker build -t smart-contact .
docker run -p 8081:8081 \
  -e SPRING_DATASOURCE_URL=... -e SPRING_DATASOURCE_USERNAME=... -e SPRING_DATASOURCE_PASSWORD=... \
  smart-contact
```

> The `Dockerfile` has `EXPOSE 8080` but the app listens on `8081`; set `server.port` / `SERVER_PORT` accordingly or update the Dockerfile.

### 5. Rebuild CSS (only when editing Tailwind classes)

```bash
npm install
npx tailwindcss -i ./src/main/resources/static/css/input.css -o ./src/main/resources/static/css/output.css --watch
```

### Import file format

First sheet, header in row 1, columns in this order:

`Name | Email | Phone Number | Address | Picture | Description | Website Link | LinkedIn Link | Cloudinary Image PublicId`

The export endpoint produces exactly this layout, so an export can be re-imported.

## Data model

- **User** (`users`) — id (UUID), name, unique email, BCrypt password, role (`ROLE_USER` / `ROLE_ADMIN`), enabled flag, provider (`SELF` / `GOOGLE` / `GITHUB`), profile picture, social links; one-to-many **Contacts**.
- **Contact** — id, name, email, phone, address, picture, description, favourite flag, website / LinkedIn links, timestamps; unique per `(user, email)`.
- **Message** — sender id, receiver id, text, timestamp, read flag.
- **Todo** — task, created time, owner user id.
- **Feedback** — name, email, subject, message, rating (1–5), created time.

## Known issues / hardening checklist

Found while reading the code; worth fixing before any real deployment:

1. **Secrets are committed** in `application.properties` (database, Google/GitHub OAuth, Cloudinary, SMTP). Rotate all of them, remove them from the file and git history, and inject via environment variables or a secret manager.
2. **Default admin password** is hard-coded in `ScmApplication.java`.
3. **`GET /api/contacts/{id}` is public** (`anyRequest().permitAll()`) with `@CrossOrigin("*")` — anyone who knows or guesses a contact id can read it. Restrict to `/user/**`-style authentication and check ownership.
4. **CSRF protection is disabled** in `SecurityConfig` while state-changing actions use `GET` (e.g. `/admin/user/delete/{id}`, `/user/contacts/delete/{id}`).
5. **Email verification is disabled**: registration sets `enabled=true` immediately, and the verification link helper is hard-coded to `http://localhost:8081`.
6. **`node_modules/` and a `bin/` build directory are committed**; add them to `.gitignore` and remove from the repo.
7. Tests: only the default `contextLoads` test exists.
8. Hibernate `ddl-auto=update` and `show-sql=true` are set for all environments; use migrations (Flyway/Liquibase) and quieter logging in production.

## License

No license file is included in the repository.
