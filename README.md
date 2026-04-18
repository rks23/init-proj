# Boilerplate Architecture Walkthrough

We've completely successfully orchestrated the transition to your desired architecture. You now have a solid template utilizing **Java Spring Boot**, **Hibernate**, and **Expo React Native** that works across Mobile, Desktop, and Web.

> [!NOTE]
> The previous `frontend` and `backend` codebases have NOT been deleted. They were safely renamed to `frontend-legacy` and `backend-legacy` so that you have all of your existing business logic and UI files securely backed up.

## 1. Spring Boot Backend Boilerplate
The new backend is structured as a scalable, generic Spring Boot API project targeting Java 17 using Maven.
It's currently located in the `backend` directory.

### Key Capabilities Installed
1. **Hibernate Auto Migration**: Configured in `src/main/resources/application.yml` leveraging `ddl-auto: update`. Your JPA entities (like our boilerplate `User` entity) will dynamically synchronize their schema to your local PostgreSQL database.
2. **Robust JWT Authentication**:
   - `SecurityConfig.java`: Houses the secure stateless endpoints layout.
   - `JwtUtil.java` & `JwtAuthenticationFilter.java`: Provide automated issuing, extraction, and validation of Web Tokens.
   - `AuthController.java`: Includes predefined APIs for `/api/auth/login` and `/api/auth/register`.

To run the backend locally, change directory into `backend` and use your Maven wrapper:
```bash
./mvnw spring-boot:run
```

## 2. React Native (Expo) Frontend Boilerplate
The new frontend is a blank canvas built on Expo SDK 54 with Web rendering support activated out-of-the-box. It's located in the `frontend` directory.

### Key Capabilities Installed
1. **Cross-Platform**: By relying on Expo, this boilerplate will package cleanly for Android and iOS devices, while also supporting Web deployments cleanly via `react-native-web`.
2. **Rich Aesthetic Prototype**: We seeded `App.js` with a beautiful Glassmorphism Dark Mode login interface, ensuring our foundations keep to a premium design philosophy.
3. **API Integration**: We included template `fetch` logic indicating how to connect cleanly back to your Spring Boot's JWT Auth Controller on Localhost.

To run the frontend for web development, change directory into `frontend`:
```bash
npm run web
```
*(Or `npm run ios` / `npm run android` for mobile targeting.)*

> [!TIP]
> This boilerplate is currently minimal to maximize reusability across any future project! Simply clone the backend and frontend folders into your future projects as standard skeletons.
