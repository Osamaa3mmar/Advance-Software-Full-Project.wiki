# Getting Started Guide

This guide will help you set up and run the HealthPal application on your local machine.

---

##  Prerequisites

Before you begin, ensure you have the following installed:

### Required Software

| Software | Minimum Version | Download Link |
|----------|----------------|---------------|
| **Node.js** | 18.x or higher | [nodejs.org](https://nodejs.org/) |
| **npm** | 9.x or higher | Comes with Node.js |
| **MySQL** | 8.0 or higher | [mysql.com](https://www.mysql.com/) |
| **Git** | Latest | [git-scm.com](https://git-scm.com/) |

### Optional Tools

- **MySQL Workbench**: GUI for database management
- **Postman**: API testing
- **VS Code**: Recommended code editor

### External Services

You'll need accounts for:
- **Cloudinary**: For file storage ([cloudinary.com](https://cloudinary.com/))
- **Gmail**: For email service (or any SMTP provider)
- **Agora**: For video conferencing ([agora.io](https://www.agora.io/))

---

## 🔧 Installation

### 1. Clone the Repository

```bash
git clone [your-repository-url]
cd Advance-Software-Full-Project
```

### 2. Database Setup

#### Create Database

```bash
# Login to MySQL
mysql -u root -p

# Create database
CREATE DATABASE HealthPal;
USE HealthPal;
```

#### Import Schema

```bash
# From the project root
mysql -u root -p HealthPal < "Database Design/Database.sql"
```

#### Verify Tables

```sql
SHOW TABLES;
```

You should see 17 tables:
- users
- patients
- doctors
- donors
- organizations
- support_groups
- group_member
- group_messages
- health_guides
- health_guide_translations
- workshops
- alerts
- medical_needs
- donations
- anonymous_messages
- files
- verification_codes
- doctor_appointments
- reservations

### 3. Backend Setup

#### Navigate to Backend Directory

```bash
cd Backend
```

#### Install Dependencies

```bash
npm install
```

#### Configure Database Connection

Edit `Database/Connection.js`:

```javascript
export const connection = await mysql.createConnection({
  host: "localhost",
  user: "root",           // Your MySQL username
  database: "HealthPal",
  password: ""            // Your MySQL password
});
```

#### Configure Email Service

Edit `src/Utils/EmailSender.js`:

```javascript
const transport = nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: "your-email@gmail.com",      // Your Gmail
    pass: "your-app-password",         // Gmail App Password
  },
});
```

**Note**: For Gmail, you need to:
1. Enable 2-Factor Authentication
2. Generate an App Password
3. Use the App Password (not your regular password)

#### Configure Cloudinary (Optional)

If using file uploads, configure Cloudinary in your controllers/services.

#### Start Backend Server

```bash
# Development mode with auto-reload
npm run dev

# Or standard mode
node server.js
```

**Expected Output**:
```
Server is running on port 5555
```

### 4. Frontend Setup

#### Navigate to Frontend Directory

```bash
cd ../Frontend
```

#### Install Dependencies

```bash
npm install
```

#### Configure API Endpoint

Edit `src/Socket.js` if needed:

```javascript
const socket = io("http://localhost:5555");
```

#### Configure Agora (For Video Calls)

You'll need to add Agora credentials when implementing video calls.

#### Start Frontend Development Server

```bash
npm run dev
```

**Expected Output**:
```
VITE v6.0.1  ready in XXX ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
```

---

##  Running the Application

### Start Both Servers

**Terminal 1 - Backend**:
```bash
cd Backend
npm run dev
```

**Terminal 2 - Frontend**:
```bash
cd Frontend
npm run dev
```

### Access the Application

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:5555
- **Socket.IO**: ws://localhost:5555

---

##  Verify Installation

### Test Backend

```bash
# Test server is running
curl http://localhost:5555/api/auth/login

# Expected: Method not allowed or similar (means server is up)
```

### Test Frontend

1. Open browser to http://localhost:5173
2. You should see the login page
3. Check browser console for errors

### Test Database Connection

Create a test file `Backend/test-db.js`:

```javascript
import { connection } from './Database/Connection.js';

async function testConnection() {
  try {
    const [rows] = await connection.query('SELECT 1 + 1 AS result');
    console.log('Database connected! Result:', rows[0].result);
  } catch (error) {
    console.error('Database connection failed:', error);
  }
}

testConnection();
```

Run:
```bash
node test-db.js
```

---

## 👤 Create Initial Admin User

### Option 1: Direct Database Insert

```sql
-- Insert admin user
INSERT INTO users (email, password, role, email_verified) 
VALUES (
  'admin@healthpal.com', 
  '$2a$08$YourHashedPasswordHere',  -- Use bcrypt to hash
  'ADMIN', 
  1
);
```

### Option 2: Use Signup Endpoint

```bash
# Sign up as admin (you'll need to manually change role in DB)
curl -X POST http://localhost:5555/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@healthpal.com",
    "password": "Admin@123",
    "role": "PATIENT"
  }'

# Then update role in database
UPDATE users SET role = 'ADMIN' WHERE email = 'admin@healthpal.com';
```

---

## 🔑 Environment Variables (Recommended)

Create `.env` files for better configuration:

### Backend `.env`

```env
# Server
PORT=5555
NODE_ENV=development

# Database
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=HealthPal

# JWT
JWT_SECRET=healthpal
JWT_EXPIRES_IN=7d

# Email
EMAIL_SERVICE=gmail
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password

# Cloudinary
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret

# Frontend URL
FRONTEND_URL=http://localhost:5173
```

### Frontend `.env`

```env
VITE_API_URL=http://localhost:5555
VITE_SOCKET_URL=http://localhost:5555
VITE_AGORA_APP_ID=your-agora-app-id
```

**Note**: You'll need to update the code to use these environment variables.

---

##  Build for Production

### Backend

```bash
cd Backend
# No build needed for Node.js
# Just ensure all dependencies are installed
npm install --production
```

### Frontend

```bash
cd Frontend
npm run build

# Output will be in 'dist' folder
# Serve with any static file server
npm run preview  # Preview production build
```

---

## 🐛 Troubleshooting

### Common Issues

#### Port Already in Use

**Error**: `Port 5555 is already in use`

**Solution**:
```bash
# Find process using port
lsof -i :5555

# Kill process
kill -9 [PID]

# Or change port in server.js
```

#### Database Connection Failed

**Error**: `ER_ACCESS_DENIED_ERROR`

**Solution**:
- Check MySQL username/password
- Ensure MySQL server is running
- Verify database exists

#### Module Not Found

**Error**: `Cannot find module 'xyz'`

**Solution**:
```bash
# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

#### CORS Errors

**Error**: `CORS policy blocked`

**Solution**:
- Ensure backend CORS is configured
- Check frontend is using correct API URL
- Verify both servers are running

#### Email Not Sending

**Error**: `Failed to send email`

**Solution**:
- Check Gmail App Password is correct
- Ensure 2FA is enabled on Gmail
- Check internet connection
- Try different SMTP service

---

##  Next Steps

After successful installation:

1. **Explore the API**: [API Reference →](./04-API-REFERENCE.md)
2. **Understand Architecture**: [Backend Architecture →](./03-BACKEND-ARCHITECTURE.md)
3. **Learn Frontend**: [Frontend Architecture →](./05-FRONTEND-ARCHITECTURE.md)
4. **Review Database**: [Database Design →](./06-DATABASE-DESIGN.md)

---

##  Development Tips

### Hot Reload

- Backend: Uses `nodemon` for auto-restart
- Frontend: Vite provides instant HMR

### Debugging

**Backend**:
```bash
# Add console.logs in your code
console.log('Debug info:', variable);

# Or use Node.js debugger
node --inspect server.js
```

**Frontend**:
- Use React DevTools browser extension
- Check browser console for errors
- Use `console.log()` for debugging

### Database Changes

After modifying database schema:
```bash
# Export current schema
mysqldump -u root -p HealthPal > backup.sql

# Make changes
# Test thoroughly
```

---

##  Getting Help

- Check [API Testing Guide](./11-API-TESTING.md)
- Review [Contributing Guidelines](./12-CONTRIBUTING.md)
- Contact development team

---

**Previous**: [← Project Overview](./01-PROJECT-OVERVIEW.md)  
**Next**: [Backend Architecture →](./03-BACKEND-ARCHITECTURE.md)