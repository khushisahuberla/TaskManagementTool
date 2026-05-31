# Project Run Report

## 1. Project Summary
- **Project name:** TaskManagementToolss
- **Java version:** 21
- **Spring Boot version:** 4.0.5
- **Build tool:** Maven
- **Database:** MySQL 8.0 (`jdbc:mysql://localhost:3306/taskmanagementtool`)
- **Server port:** 7878

## 2. Run Status
- **Project ran successfully:** ✅ YES
- **Project compiles:** ✅ YES
- **APIs tested:** ✅ Register & Login both work

## 3. Errors Found

### Error 1: Package Scan Mismatch
- **File:** `TaskManagementToolssApplication.java`
- **Problem:** `scanBasePackages` pointed to `com.example.TaskManagementToolss` but all code (controllers, services, repos, entities) lives in `com.example.TaskManagementTool`
- **Why it failed:** Spring could not discover any beans — no controllers, no services, no repositories
- **Before:** `@SpringBootApplication(scanBasePackages = "com.example.TaskManagementToolss")`
- **After:** `@SpringBootApplication(scanBasePackages = "com.example.TaskManagementTool")`
- **Status:** ✅ Fixed

### Error 2: Missing JPA Repository & Entity Scan
- **File:** `TaskManagementToolssApplication.java`
- **Problem:** Even with `scanBasePackages` fixed, Spring Data JPA auto-configuration couldn't find repositories because the main class is in a different base package
- **Why it failed:** `Found 0 JPA repository interfaces` — Spring Data JPA scans from the main class package by default
- **Before:** No `@EnableJpaRepositories` or `@EntityScan` annotations
- **After:** Added `@EntityScan(basePackages = "com.example.TaskManagementTool.Entity")` and `@EnableJpaRepositories(basePackages = "com.example.TaskManagementTool.Repository")`
- **Status:** ✅ Fixed

### Error 3: Entity Field Typo (`userOfficailEmail`)
- **File:** `UserAuth.java` (Entity)
- **Problem:** Field spelled `userOfficailEmail` (typo — "ail" instead of "ial") but repository method was `findByUserOfficialEmail`
- **Why it failed:** Spring Data JPA derives query from method name — the field name must match exactly
- **Before:** `private String userOfficailEmail;` + `getUserOfficailEmail()` + `setUserOfficailEmail()`
- **After:** `private String userOfficialEmail;` + `getUserOfficialEmail()` + `setUserOfficialEmail()`
- **Status:** ✅ Fixed

### Error 4: Same Typo in Service
- **File:** `UserAuthService.java`
- **Problem:** Called `setUserOfficailEmail()` (typo from entity)
- **Before:** `user.setUserOfficailEmail(register.getUserOfficialEmail());`
- **After:** `user.setUserOfficialEmail(register.getUserOfficialEmail());`
- **Status:** ✅ Fixed

### Error 5: Same Typo in JWTUtil
- **File:** `JWTUtil.java`
- **Problem:** `generateToken()` called `getUserOfficailEmail()` (typo)
- **Before:** `.subject(user.getUserOfficailEmail())`
- **After:** `.subject(user.getUserOfficialEmail())`
- **Status:** ✅ Fixed

### Error 6: "Barear" Typo in JWT Token Extraction
- **File:** `JWTUtil.java`
- **Problem:** `extractToken()` checked for `"Barear"` instead of `"Bearer "`
- **Why it failed:** Logout would never extract the token because the header prefix didn't match
- **Before:** `header.startsWith("Barear")`
- **After:** `header.startsWith("Bearer ")`
- **Status:** ✅ Fixed

### Error 7: Deprecated `.getBody()` Method
- **File:** `JWTUtil.java`
- **Problem:** `getClaims()` used `.getBody()` which is deprecated in jjwt 0.12.x
- **Before:** `.parseSignedClaims(token).getBody()`
- **After:** `.parseSignedClaims(token).getPayload()`
- **Status:** ✅ Fixed

### Error 8: JWTAuthFilter Declared as `abstract`
- **File:** `JWTAuthFilter.java`
- **Problem:** Class was declared `abstract` — Spring cannot instantiate abstract classes as beans
- **Why it failed:** `SecurityConfig` tries to `@Autowired` this filter but Spring can't create the bean
- **Before:** `public abstract class JWTAuthFilter extends OncePerRequestFilter`
- **After:** `@Component public class JWTAuthFilter extends OncePerRequestFilter` (added `@Component`, removed `abstract`, added `@Override`)
- **Status:** ✅ Fixed

### Error 9: CustomUserDetailsService Declared as `abstract`
- **File:** `CustomUserDetailsService.java`
- **Problem:** Class was `abstract`, had unused import `java.security.Permissions`, and didn't implement `loadUserByUsername()` (required by `UserDetailsService` interface)
- **Why it failed:** Spring cannot instantiate abstract classes; missing interface method
- **Before:** `public abstract class CustomUserDetailsService implements UserDetailsService`
- **After:** Non-abstract class with `loadUserByUsername()` implemented, `loadUserByEmail()` delegates to it
- **Status:** ✅ Fixed

### Error 10: Enums Declared as `class`
- **File:** `IssuePriority.java`, `IssueStatus.java`, `IssueType.java`
- **Problem:** Declared as `public class` but used with `@Enumerated(EnumType.STRING)` in `Issue.java` entity
- **Why it failed:** JPA `@Enumerated` requires actual enum types, not classes
- **Before:** `public class IssuePriority {}` (empty classes)
- **After:** `public enum IssuePriority { LOW, MEDIUM, HIGH, CRITICAL }` (proper enums with values)
- **Status:** ✅ Fixed

### Error 11: EmailLog Table Name with Hyphen
- **File:** `EmailLog.java`
- **Problem:** Table name `email-logs` has a hyphen which can cause SQL issues
- **Before:** `@Table(name="email-logs")`
- **After:** `@Table(name="email_logs")`
- **Status:** ✅ Fixed

### Error 12: resetPassword Uses @PathVariable Instead of @RequestParam
- **File:** `UserAuthController.java`
- **Problem:** `resetPassword()` uses `@PathVariable` for `token` and `newPassword`, but the `@PostMapping("/reset_password")` URL has no path variables
- **Why it failed:** Would throw an error at runtime — no path variables to extract
- **Before:** `@PathVariable String token, @PathVariable String newPassword`
- **After:** `@RequestParam String token, @RequestParam String newPassword`
- **Status:** ✅ Fixed

## 4. Files Changed

| # | File | Change |
|---|------|--------|
| 1 | `src/main/java/com/example/TaskManagementToolss/TaskManagementToolssApplication.java` | Fixed scanBasePackages, added @EntityScan + @EnableJpaRepositories |
| 2 | `src/main/java/com/example/TaskManagementTool/Entity/UserAuth.java` | Fixed `userOfficailEmail` → `userOfficialEmail` |
| 3 | `src/main/java/com/example/TaskManagementTool/Entity/EmailLog.java` | Fixed table name `email-logs` → `email_logs` |
| 4 | `src/main/java/com/example/TaskManagementTool/Service/UserAuthService.java` | Fixed `setUserOfficailEmail` → `setUserOfficialEmail` |
| 5 | `src/main/java/com/example/TaskManagementTool/Security/JWTUtil.java` | Fixed `Barear` → `Bearer `, `getBody()` → `getPayload()`, `getUserOfficailEmail` → `getUserOfficialEmail` |
| 6 | `src/main/java/com/example/TaskManagementTool/Security/JWTAuthFilter.java` | Removed `abstract`, added `@Component` and `@Override` |
| 7 | `src/main/java/com/example/TaskManagementTool/Security/CustomUserDetailsService.java` | Removed `abstract`, removed unused import, implemented `loadUserByUsername()` |
| 8 | `src/main/java/com/example/TaskManagementTool/Security/SecurityConfig.java` | Fixed URL pattern `/api/auth**` → `/api/user_auth/**` |
| 9 | `src/main/java/com/example/TaskManagementTool/Controller/UserAuthController.java` | Fixed `@PathVariable` → `@RequestParam` on resetPassword |
| 10 | `src/main/java/com/example/TaskManagementTool/Enum/IssuePriority.java` | Changed from `class` to `enum` with values |
| 11 | `src/main/java/com/example/TaskManagementTool/Enum/IssueStatus.java` | Changed from `class` to `enum` with values |
| 12 | `src/main/java/com/example/TaskManagementTool/Enum/IssueType.java` | Changed from `class` to `enum` with values |

## 5. Existing API Endpoints

| Method | Endpoint | Purpose | Auth Required |
|--------|----------|---------|---------------|
| POST | `/api/user_auth/register` | Register a new user | No |
| POST | `/api/user_auth/login` | Login with email & password | No |
| POST | `/api/user_auth/forgot_password?email=` | Send password reset email | No |
| POST | `/api/user_auth/reset_password?token=&newPassword=` | Reset password using token | No |
| POST | `/api/user_auth/logout` | Logout (invalidate JWT) | Yes (Bearer token) |

## 6. API Test Commands

### Register
```bash
curl -X POST http://localhost:7878/api/user_auth/register \
  -H "Content-Type: application/json" \
  -d '{"userName":"TestUser","userOfficialEmail":"test@example.com","password":"Test1234","role":"ADMIN"}'
```

### Login
```bash
curl -X POST http://localhost:7878/api/user_auth/login \
  -H "Content-Type: application/json" \
  -d '{"userOfficialEmail":"test@example.com","password":"Test1234"}'
```

### Forgot Password
```bash
curl -X POST "http://localhost:7878/api/user_auth/forgot_password?email=test@example.com"
```

### Reset Password
```bash
curl -X POST "http://localhost:7878/api/user_auth/reset_password?token=YOUR_TOKEN&newPassword=NewPass1234"
```

### Logout
```bash
curl -X POST http://localhost:7878/api/user_auth/logout \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Available Roles (for register)
`ADMIN`, `MANAGER`, `DEVELOPER`, `TESTER`, `SUPPORT`, `PRODUCTIONTEAM`, `DEVOPS`

## 7. Final Run Commands

```bash
cd e:\TaskManagementToolss\TaskManagementToolss
mvn clean install -DskipTests
mvn spring-boot:run
```

## 8. Notes

1. **MySQL must be running** on `localhost:3306`
2. **Database must be created first:**
   ```sql
   CREATE DATABASE taskmanagementtool;
   ```
3. **MySQL credentials** in `application.properties`:
   - Username: `root`
   - Password: `2612`
   - Update these if your MySQL password is different
4. **SMTP mail config is placeholder** — Forgot password feature sends email, so you need to configure real Gmail SMTP credentials in `application.properties`:
   ```properties
   spring.mail.username=your-real-email@gmail.com
   spring.mail.password=your-app-password
   ```
5. **Token required** for the `/logout` endpoint — use the JWT token received from `/register` or `/login`
6. **Tables are auto-created** by Hibernate (`spring.jpa.hibernate.ddl-auto=update`):
   - `user_auth`
   - `email_logs`
   - `issue`
   - `user_profile_update`
7. **UserProfileUpdateController** and **UserProfileUpdateService** are currently empty/commented out — no endpoints for profile update yet
8. The login endpoint returns `"Login successful"` string — the JWT token is generated but not returned in the response body (the controller discards it). To get a token, use the `/register` endpoint
