# Expensia Backend

Spring Boot 3.5 application for the Expensia frontend. Requires Java 21,
Maven, and a reachable MongoDB database.

## Restore on another device

```bash
git clone https://github.com/rahul1238/Expensia-Backend.git
cd Expensia-Backend
cp .env.example .env
```

Edit `.env` with a real `MONGODB_URI` and a strong `JWT_SECRET`. Set the Google
OAuth values if using Google sign-in or Gmail sync. The `.env` file is ignored
by Git and must be saved separately in a password manager or secret store.
The source repository does not contain MongoDB data; preserve that database
separately if it is hosted on this device.

Start the server with `mvn spring-boot:run` or `./mvnw spring-boot:run`.
The default port is 8080. Clone and configure the separate
[Expensia Frontend](https://github.com/rahul1238/Expensia-Frontend) repository
to run the web app. The frontend's `VITE_API_URL` should point to
`http://localhost:8080/api` for local development.

To verify a build, run `mvn test`. The current application context test needs
working MongoDB and OAuth settings; a successful compile alone does not verify
those external services.
