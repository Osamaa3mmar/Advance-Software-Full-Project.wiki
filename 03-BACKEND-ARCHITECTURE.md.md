# Backend Architecture

This document provides a comprehensive overview of the HealthPal backend architecture, design patterns, and implementation details.

---

##  Architecture Overview

The backend follows a **3-Layer Architecture** pattern with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│                    Presentation Layer                    │
│              (Routes + Controllers)                      │
│  • HTTP Request/Response Handling                        │
│  • Input Validation                                      │
│  • Response Formatting                                   │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│                   Business Logic Layer                   │
│                    (Services)                            │
│  • Business Rules                                        │
│  • Data Processing                                       │
│  • External Service Integration                          │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│                    Data Access Layer                     │
│                  (Repositories)                          │
│  • Database Queries                                      │
│  • Data Mapping                                          │
│  • Transaction Management                                │
└─────────────────────────────────────────────────────────┘
```

---

##  Folder Structure

```
Backend/
├── Database/
│   └── Connection.js              # MySQL connection configuration
│
├── src/
│   ├── Controllers/               # HTTP request handlers
│   │   ├── AdminControllers.js
│   │   ├── AlertControllers.js
│   │   ├── AnonymousMessagesController.js
│   │   ├── AuthController.js
│   │   ├── DocumentsController.js
│   │   ├── FilesController.js
│   │   ├── GroupController.js
│   │   ├── GroupMessagesController.js
│   │   ├── HealthGuidesController.js
│   │   ├── MedicalNeedsControllers.js
│   │   ├── OrganizationController.js
│   │   ├── UsersController.js
│   │   └── WorkshopsController.js
│   │
│   ├── Services/                  # Business logic
│   │   ├── AdminInfoServices.js
│   │   ├── AlertServices.js
│   │   ├── AnonymousMessagesService.js
│   │   ├── AuthService.js
│   │   ├── DocumentsServices.js
│   │   ├── FilesService.js
│   │   ├── GroupServices.js
│   │   ├── HealthGuidesService.js
│   │   ├── MedicalNeedsServices.js
│   │   ├── OrganizationService.js
│   │   ├── UsersServices.js
│   │   ├── WorkshopsService.js
│   │   └── groupMessagesServices.js
│   │
│   ├── Repositories/              # Data access
│   │   ├── AlertRepository.js
│   │   ├── AnonymousMessagesRepository.js
│   │   ├── AuthRepository.js
│   │   ├── DoctorRepository.js
│   │   ├── DocumentsRepository.js
│   │   ├── FilesRepository.js
│   │   ├── HealthGuidesRepository.js
│   │   ├── MedicalNeedsRepository.js
│   │   ├── OrganizationRepository.js
│   │   ├── PatientsRepository.js
│   │   ├── UsersRepository.js
│   │   ├── WorkshopsRepository.js
│   │   └── verificationCodesRepository.js
│   │
│   ├── Routes/                    # API route definitions
│   │   ├── AdminInfoRouter.js
│   │   ├── AnonymousMessagesRouter.js
│   │   ├── AuthRouter.js
│   │   ├── DocumentsRouter.js
│   │   ├── FilesRouter.js
│   │   ├── OrganizationRouter.js
│   │   ├── RoomsRouter.js
│   │   ├── UsersRouter.js
│   │   ├── alertRouter.js
│   │   ├── groupMessagesRouter.js
│   │   ├── groupRouter.js
│   │   ├── healthGuidesRoutes.js
│   │   ├── medicalNeedsRouter.js
│   │   └── workshopsRouter.js
│   │
│   ├── Middleware/                # Request interceptors
│   │   ├── IsAdmin.js
│   │   ├── IsDoctor.js
│   │   ├── IsDonner.js
│   │   ├── IsLogin.js
│   │   ├── IsPatient.js
│   │   ├── adminMiddleware.js
│   │   └── isOrganization.js
│   │
│   ├── Utils/                     # Helper functions
│   │   ├── CloudinaryUpload.js
│   │   ├── EmailSender.js
│   │   ├── TokenGenerator.js
│   │   └── UploadFile.js
│   │
│   ├── HtmlTemplates/             # Email templates
│   │   ├── ResetPassword.js
│   │   └── Wellcome.js
│   │
│   └── initControllers.js         # Route initialization
│
├── server.js                      # Application entry point
└── package.json                   # Dependencies
```

---

##  Request Flow

### Typical Request Lifecycle

```
1. Client Request
   ↓
2. Express Middleware (CORS, Body Parser)
   ↓
3. Route Matching
   ↓
4. Authentication Middleware (if required)
   ↓
5. Authorization Middleware (role check)
   ↓
6. Controller (request handler)
   ↓
7. Service (business logic)
   ↓
8. Repository (database query)
   ↓
9. Database
   ↓
10. Response back through layers
   ↓
11. Client receives response
```

### Example: User Login Flow

```javascript
// 1. Route Definition (AuthRouter.js)
authRouter.post("/login", authController.login);

// 2. Controller (AuthController.js)
login = async (req, res) => {
  let response = await AuthService.login(req.body);
  return res.status(200).json({ token: response.token });
}

// 3. Service (AuthService.js)
static login = async (credentials) => {
  let user = await AuthRepository.getUserByEmail(credentials.email);
  let isCorrect = bcrypt.compareSync(credentials.password, user.password);
  let token = jwt.sign(tokeInfo, "healthpal");
  return { success: true, token };
}

// 4. Repository (AuthRepository.js)
static getUserByEmail = async (email) => {
  let [rows] = await connection.query(
    "SELECT * FROM users WHERE email=?",
    [email]
  );
  return rows[0];
}
```

---

##  Design Patterns

### 1. Repository Pattern

**Purpose**: Abstracts data access logic

**Implementation**:
```javascript
// Repository handles all database operations
export class AuthRepository {
  static getUserByEmail = async (email) => {
    let [rows] = await connection.query(
      "SELECT * FROM users WHERE email=?",
      [email]
    );
    return rows[0];
  };
  
  static createUser = async (user) => {
    let [rows] = await connection.query(
      "INSERT INTO users (email, password, role) VALUES (?,?,?)",
      [user.email, user.password, user.role]
    );
    return rows;
  };
}
```

**Benefits**:
- Centralized data access
- Easy to test
- Database changes isolated
- Reusable queries

### 2. Service Layer Pattern

**Purpose**: Encapsulates business logic

**Implementation**:
```javascript
export class AuthService {
  static signup = async (user) => {
    // Validation
    if (!user.email) {
      return { success: false, message: "Email is required" };
    }
    
    // Business logic
    let isUsedEmail = await AuthRepository.isUsedEmail(user.email);
    if (isUsedEmail > 0) {
      return { success: false, message: "Email already in use" };
    }
    
    // Password hashing
    let hashedPassword = bcrypt.hashSync(user.password, 8);
    
    // Create user
    let result = await AuthRepository.createUser(user);
    
    // Send verification email
    EmailSender.sendEmail(user.email, "Welcome", template);
    
    return { success: true, message: "User created" };
  };
}
```

**Benefits**:
- Business logic separation
- Reusable across controllers
- Easier testing
- Transaction management

### 3. Middleware Pattern

**Purpose**: Request preprocessing and validation

**Implementation**:
```javascript
export const isLogin = (req, res, next) => {
  try {
    const token = req.headers.authorization;
    const decoded = jwt.verify(token, "healthpal");
    req.user = decoded;
    next();
  } catch (error) {
    res.status(401).json({ message: "Unauthorized" });
  }
};

export const isAdmin = (req, res, next) => {
  if (req.user.role !== "ADMIN") {
    return res.status(403).json({ message: "Forbidden" });
  }
  next();
};
```

**Benefits**:
- Reusable authentication
- Clean controller code
- Centralized authorization
- Easy to maintain

### 4. Singleton Pattern

**Purpose**: Single database connection

**Implementation**:
```javascript
// Connection.js - Single instance
export const connection = await mysql.createConnection({
  host: "localhost",
  user: "root",
  database: "HealthPal",
  password: ""
});
```

---

##  Authentication & Authorization

### JWT Implementation

**Token Structure**:
```javascript
{
  id: user.id,
  role: user.role,
  email: user.email
}
```

**Token Generation**:
```javascript
let token = jwt.sign(tokeInfo, "healthpal");
```

**Token Verification**:
```javascript
const decoded = jwt.verify(token, "healthpal");
```

### Role-Based Access Control (RBAC)

**Roles**:
- `ADMIN`: Full system access
- `DOCTOR`: Medical professional features
- `PATIENT`: Patient features
- `DONOR`: Donation features
- `ORGANIZATION`: Organization features

**Middleware Chain**:
```javascript
// Requires authentication
router.get("/profile", isLogin, controller.getProfile);

// Requires authentication + admin role
router.post("/create", isLogin, isAdmin, controller.create);

// Requires authentication + doctor role
router.post("/reply", isLogin, isDoctor, controller.reply);
```

---

## 📧 Email Service

### Nodemailer Configuration

```javascript
const transport = nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: "osama1111222@gmail.com",
    pass: "digc gomo ffan ensj",  // App password
  },
});
```

### Email Templates

**Welcome Email**:
```javascript
export const getWelcomeEmailTemplate = (verificationLink) => {
  return `
    <h1>Welcome to HealthPal!</h1>
    <p>Please verify your email by clicking the link below:</p>
    <a href="${verificationLink}">Verify Email</a>
  `;
};
```

**Password Reset**:
```javascript
export const getResetPasswordTemplate = (code) => {
  return `
    <h1>Password Reset Request</h1>
    <p>Your reset code is: <strong>${code}</strong></p>
  `;
};
```

---

##  File Upload System

### Multer Configuration

```javascript
export const fileUpload = () => {
  const storage = multer.diskStorage({});
  const upload = multer({ storage });
  return upload;
};
```

### Cloudinary Integration

Files are uploaded to Cloudinary for cloud storage:

```javascript
// Upload to Cloudinary
const result = await cloudinary.uploader.upload(file.path);
const fileUrl = result.secure_url;
```

### File Types Supported

- **Images**: JPEG, PNG, GIF, WebP
- **Documents**: PDF (for medical records)
- **Size Limit**: 5MB per file

---

##  Real-Time Communication

### Socket.IO Setup

```javascript
const httpServer = http.createServer(app);
const io = new Server(httpServer, {
  cors: {
    origin: "*",
    methods: ["GET", "POST"]
  }
});

io.on("connection", (socket) => {
  socket.on("message", (msg) => {
    io.emit("newMessage", msg);
  });
});
```

### Use Cases

- **Group Chat**: Real-time messaging in support groups
- **Notifications**: Instant alerts
- **Status Updates**: Live status changes

---

##  Database Connection

### MySQL2 Promise-Based Connection

```javascript
import mysql from "mysql2/promise";

export const connection = await mysql.createConnection({
  host: "localhost",
  user: "root",
  database: "HealthPal",
  password: ""
});
```

### Query Execution

**Parameterized Queries** (prevents SQL injection):
```javascript
const [rows] = await connection.query(
  "SELECT * FROM users WHERE email = ?",
  [email]
);
```

**Insert Operations**:
```javascript
const [result] = await connection.query(
  "INSERT INTO users (email, password) VALUES (?, ?)",
  [email, hashedPassword]
);
const insertId = result.insertId;
```

---

##  Security Measures

### 1. Password Security

```javascript
// Hashing
const hashedPassword = bcrypt.hashSync(password, 8);

// Verification
const isValid = bcrypt.compareSync(plainPassword, hashedPassword);
```

### 2. SQL Injection Prevention

```javascript
//  GOOD - Parameterized query
connection.query("SELECT * FROM users WHERE id = ?", [userId]);

//  BAD - String concatenation
connection.query("SELECT * FROM users WHERE id = " + userId);
```

### 3. CORS Configuration

```javascript
app.use(cors());  // Allows all origins (development)

// Production should specify origins:
app.use(cors({
  origin: 'https://your-frontend-domain.com'
}));
```

### 4. Input Validation

```javascript
if (!user.email) {
  return { success: false, message: "Email is required" };
}

if (!user.password) {
  return { success: false, message: "Password is required" };
}
```

---

##  Error Handling

### Standard Error Response Format

```javascript
try {
  // Operation
  return res.status(200).json({ success: true, data });
} catch (error) {
  console.error(error);
  return res.status(500).json({ 
    success: false,
    message: "Server Error",
    error: error.message 
  });
}
```

### HTTP Status Codes Used

- `200`: Success
- `201`: Created
- `400`: Bad Request
- `401`: Unauthorized
- `403`: Forbidden
- `404`: Not Found
- `500`: Server Error

---

##  API Versioning

Currently using implicit versioning through route prefixes:

```javascript
app.use("/api/auth", authRouter);
app.use("/api/users", userRouter);
app.use("/api/organization", orgRouter);
```

---

##  Performance Considerations

### Database Optimization

- **Indexes**: Primary keys and foreign keys indexed
- **Connection Pooling**: Single connection reused
- **Parameterized Queries**: Query plan caching

### Caching Strategy

Currently no caching implemented. Future considerations:
- Redis for session storage
- Query result caching
- Static asset caching

---

##  Testing Strategy

### Recommended Testing Approach

1. **Unit Tests**: Test services and repositories
2. **Integration Tests**: Test API endpoints
3. **E2E Tests**: Test complete workflows

### Example Test Structure

```javascript
describe('AuthService', () => {
  it('should create a new user', async () => {
    const user = {
      email: 'test@example.com',
      password: 'password123',
      role: 'PATIENT'
    };
    const result = await AuthService.signup(user);
    expect(result.success).toBe(true);
  });
});
```

---

##  Code Standards

### Naming Conventions

- **Files**: PascalCase for classes (`AuthController.js`)
- **Variables**: camelCase (`userName`, `isActive`)
- **Constants**: UPPER_SNAKE_CASE (`JWT_SECRET`)
- **Functions**: camelCase (`getUserById`)
- **Classes**: PascalCase (`AuthService`)

### Code Organization

- One class per file
- Static methods for services
- Async/await for promises
- ES6 modules (import/export)

---

##  Deployment Considerations

### Environment Variables

Move sensitive data to environment variables:
- Database credentials
- JWT secret
- Email credentials
- Cloudinary keys

### Production Optimizations

- Enable compression
- Set up logging
- Configure rate limiting
- Use HTTPS
- Set proper CORS origins
- Enable helmet for security headers

---

**Previous**: [← Getting Started](./02-GETTING-STARTED.md)  
**Next**: [API Reference →](./04-API-REFERENCE.md)