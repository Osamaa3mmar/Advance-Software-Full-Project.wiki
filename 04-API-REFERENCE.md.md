# API Reference

Complete API endpoint documentation for the HealthPal platform.

**Base URL**: `http://localhost:5555`

---

##  Authentication

All authenticated requests require a JWT token in the Authorization header:

```
Authorization: Bearer <your-jwt-token>
```

---

## API Sections

This API reference is divided into multiple documents for easier navigation:

1. **[Authentication API](./API/01-Authentication.md)** - User signup, login, password reset
2. **[Users API](./API/02-Users.md)** - User profile management
3. **[Organizations API](./API/03-Organizations.md)** - Healthcare organization management
4. **[Support Groups API](./API/04-SupportGroups.md)** - Community support groups
5. **[Workshops API](./API/05-Workshops.md)** - Health education workshops
6. **[Health Guides API](./API/06-HealthGuides.md)** - Educational health content
7. **[Medical Needs API](./API/07-MedicalNeeds.md)** - Medical assistance requests
8. **[Alerts API](./API/08-Alerts.md)** - Health alerts and notifications
9. **[Anonymous Messages API](./API/09-AnonymousMessages.md)** - Anonymous consultations
10. **[Documents API](./API/10-Documents.md)** - Medical document management
11. **[Admin API](./API/11-Admin.md)** - Administrative functions

---

##  Quick Start

### 1. Register a User

```bash
curl -X POST http://localhost:5555/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePass123!",
    "role": "PATIENT"
  }'
```

### 2. Verify Email

Check your email for verification link and visit it.

### 3. Login

```bash
curl -X POST http://localhost:5555/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePass123!"
  }'
```

### 4. Use Token

```bash
curl -X GET http://localhost:5555/api/users/profile \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

---

##  Response Format

### Success Response

```json
{
  "success": true,
  "message": "Operation successful",
  "data": { }
}
```

### Error Response

```json
{
  "success": false,
  "message": "Error description",
  "error": "Detailed error message"
}
```

---

## HTTP Status Codes

| Code | Meaning | Description |
|------|---------|-------------|
| 200 | OK | Request successful |
| 201 | Created | Resource created successfully |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Resource not found |
| 500 | Server Error | Internal server error |

---

##  User Roles

| Role | Description | Access Level |
|------|-------------|--------------|
| **ADMIN** | System administrator | Full access |
| **DOCTOR** | Medical professional | Medical features |
| **PATIENT** | Healthcare recipient | Patient features |
| **DONOR** | Charitable donor | Donation features |
| **ORGANIZATION** | Healthcare organization | Organization features |

---

##  Common Request Headers

```
Content-Type: application/json
Authorization: Bearer <token>
Accept: application/json
```

---

##  Pagination

Many list endpoints support pagination:

**Query Parameters**:
- `page` (integer, default: 1): Page number
- `limit` (integer, default: 20): Items per page

**Response**:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "pages": 5
  }
}
```

---

## Filtering & Searching

Many endpoints support filtering:

**Query Parameters**:
- `q` (string): Search query
- `type` (string): Filter by type
- `status` (string): Filter by status
- `category` (string): Filter by category

**Example**:
```
GET /api/medicalNeeds?type=MEDICATION&status=PENDING
```

---

## File Uploads

File upload endpoints use `multipart/form-data`:

**Headers**:
```
Content-Type: multipart/form-data
```

**Supported File Types**:
- Images: JPEG, PNG, GIF, WebP
- Documents: PDF
- Max Size: 5MB

---

##  Internationalization

The API supports multiple languages for content:

- English (en)
- Arabic (ar)

Content fields often have language-specific versions:
- `title_en` / `title_ar`
- `content_en` / `content_ar`
- `category_en` / `category_ar`

---

##  Real-Time Features

### Socket.IO Connection

```javascript
import { io } from 'socket.io-client';

const socket = io('http://localhost:5555');

// Listen for messages
socket.on('newMessage', (message) => {
  console.log('New message:', message);
});

// Send message
socket.emit('message', { content: 'Hello!' });
```

---

##  Testing with Postman

1. Import the Postman collection (if available)
2. Set environment variables:
   - `base_url`: http://localhost:5555
   - `token`: Your JWT token
3. Run authentication requests first
4. Use `{{token}}` in subsequent requests

---

##  Security Best Practices

1. **Always use HTTPS in production**
2. **Never expose JWT secret**
3. **Validate all inputs**
4. **Use strong passwords**
5. **Enable rate limiting**
6. **Sanitize user inputs**
7. **Keep dependencies updated**

---

##  Additional Resources

- [Backend Architecture](./03-BACKEND-ARCHITECTURE.md)
- [Authentication Guide](./07-AUTHENTICATION.md)
- [API Testing Guide](./11-API-TESTING.md)

---

**Previous**: [← Backend Architecture](./03-BACKEND-ARCHITECTURE.md)  
**Next**: [Frontend Architecture →](./05-FRONTEND-ARCHITECTURE.md)
