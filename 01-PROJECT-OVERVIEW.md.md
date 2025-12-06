# Project Overview

##  HealthPal - Healthcare Management Platform

HealthPal is a comprehensive healthcare management system designed to bridge the gap between patients, healthcare providers, donors, and medical organizations. The platform provides a unified ecosystem for health information sharing, medical consultations, support groups, and charitable donations.

---

##  Vision & Mission

**Vision**: To create an accessible, inclusive healthcare platform that empowers patients, connects healthcare providers, and facilitates medical assistance for those in need.

**Mission**: Provide a secure, user-friendly platform that:
- Enables seamless communication between patients and healthcare providers
- Facilitates anonymous health consultations
- Connects donors with patients in need
- Provides educational health resources
- Manages medical records securely
- Creates supportive communities through support groups

---

##  Key Features

### For Patients
- **Profile Management**: Comprehensive health profiles with medical history
- **Anonymous Messaging**: Ask health questions anonymously to doctors
- **Support Groups**: Join condition-specific support communities
- **Health Guides**: Access educational health content in multiple languages
- **Medical Needs**: Request medical assistance and donations
- **Document Management**: Upload and manage medical records
- **Video Consultations**: Real-time video calls with healthcare providers
- **Workshop Registration**: Attend health education workshops

### For Doctors
- **Professional Profiles**: Showcase specializations and credentials
- **Anonymous Consultations**: Respond to patient queries anonymously
- **Appointment Management**: Schedule and manage patient appointments
- **Document Verification**: Review and verify patient medical documents
- **Support Group Moderation**: Participate in support group discussions
- **Workshop Hosting**: Create and host educational workshops

### For Donors
- **Medical Needs Discovery**: Browse patients and organizations needing assistance
- **Donation Tracking**: Monitor donation history and impact
- **Secure Payments**: Safe and transparent donation processing

### For Organizations
- **Organization Profiles**: Hospitals, clinics, pharmacies, blood banks, charities
- **Medical Needs Posting**: Request supplies, equipment, or funding
- **Patient Verification**: Verify patient identities and medical needs
- **Resource Management**: Track inventory and donations

### For Administrators
- **User Management**: Oversee all user accounts and roles
- **Content Moderation**: Manage health guides, alerts, and workshops
- **Organization Verification**: Approve and manage healthcare organizations
- **Analytics Dashboard**: Monitor platform usage and statistics
- **Document Approval**: Review and approve patient verification documents

---

##  System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend Layer                        │
│  React + Vite + TailwindCSS + PrimeReact + Agora RTC       │
└─────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                       │
│              Express.js + Socket.IO + CORS                   │
└─────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────┐
│                     Business Logic Layer                     │
│         Controllers → Services → Repositories                │
└─────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────┐
│                       Data Layer                             │
│         MySQL Database + Cloudinary (File Storage)           │
└─────────────────────────────────────────────────────────────┘
```

### Architecture Patterns

**Backend**: 3-Layer Architecture
- **Controllers**: Handle HTTP requests/responses
- **Services**: Implement business logic
- **Repositories**: Manage data access

**Frontend**: Component-Based Architecture
- **Pages**: Route-level components
- **Components**: Reusable UI components
- **Layouts**: Page structure templates
- **Context**: Global state management
- **Hooks**: Custom React hooks

---

##  Technology Stack

### Backend Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| **Node.js** | Latest | Runtime environment |
| **Express.js** | 5.1.0 | Web framework |
| **MySQL** | 2 (mysql2) | Database |
| **Socket.IO** | 4.8.1 | Real-time communication |
| **JWT** | 9.0.2 | Authentication |
| **Bcrypt.js** | 3.0.2 | Password hashing |
| **Multer** | 2.0.2 | File upload handling |
| **Cloudinary** | 2.7.0 | Cloud file storage |
| **Nodemailer** | 7.0.9 | Email service |
| **UUID** | 13.0.0 | Unique ID generation |
| **CORS** | 2.8.5 | Cross-origin resource sharing |

### Frontend Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 18.3.1 | UI framework |
| **Vite** | 6.0.1 | Build tool |
| **React Router** | 7.9.4 | Client-side routing |
| **TailwindCSS** | 4.1.14 | Utility-first CSS |
| **PrimeReact** | 10.9.7 | UI component library |
| **Axios** | 1.12.2 | HTTP client |
| **i18next** | 25.6.0 | Internationalization |
| **Framer Motion** | 12.23.24 | Animation library |
| **Agora RTC** | 4.24.0 | Video/audio calls |
| **Socket.IO Client** | 4.8.1 | Real-time client |
| **React Hook Form** | 7.65.0 | Form management |
| **Chart.js** | 4.5.1 | Data visualization |
| **JWT Decode** | 4.0.0 | Token decoding |

### Development Tools

- **Nodemon**: Auto-restart development server
- **ESLint**: Code linting
- **Git**: Version control

---

##  Project Structure

```
Advance-Software-Full-Project/
├── Backend/
│   ├── Database/
│   │   └── Connection.js
│   ├── Documentation/
│   ├── src/
│   │   ├── Controllers/      # Request handlers
│   │   ├── Services/         # Business logic
│   │   ├── Repositories/     # Data access
│   │   ├── Routes/           # API routes
│   │   ├── Middleware/       # Auth & validation
│   │   ├── Utils/            # Helper functions
│   │   ├── HtmlTemplates/    # Email templates
│   │   └── initControllers.js
│   ├── server.js
│   └── package.json
│
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── Components/       # Reusable components
│   │   ├── Page/             # Route pages
│   │   ├── Layout/           # Page layouts
│   │   ├── Context/          # React context
│   │   ├── Hooks/            # Custom hooks
│   │   ├── Locales/          # i18n translations
│   │   ├── assets/           # Static assets
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── i18n.js
│   │   └── Socket.js
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── Database Design/
│   ├── Database.sql
│   └── Advance.drawio
│
└── Documentation/            # This documentation
```

---

##  User Roles & Permissions

### Role Hierarchy

```
ADMIN
  ├── Full system access
  ├── User management
  ├── Content moderation
  └── Organization verification

DOCTOR
  ├── Profile management
  ├── Answer anonymous messages
  ├── Appointment scheduling
  └── Document verification

PATIENT
  ├── Profile management
  ├── Send anonymous messages
  ├── Join support groups
  └── Request medical needs

DONOR
  ├── Profile management
  ├── Browse medical needs
  └── Make donations

ORGANIZATION
  ├── Organization profile
  ├── Post medical needs
  └── Patient verification
```

---

##  Security Features

- **JWT Authentication**: Secure token-based authentication
- **Password Hashing**: Bcrypt with salt rounds
- **Email Verification**: Mandatory email confirmation
- **Role-Based Access Control**: Middleware-enforced permissions
- **CORS Protection**: Configured cross-origin policies
- **Input Validation**: Server-side validation
- **SQL Injection Prevention**: Parameterized queries
- **File Upload Security**: Type and size validation
- **Anonymous Messaging**: Privacy-preserving consultations

---

##  Internationalization

- **Supported Languages**: English (en), Arabic (ar)
- **RTL Support**: Full right-to-left layout for Arabic
- **Dynamic Translation**: Client-side language switching
- **Persistent Preference**: Language saved in localStorage

---

##  Database Overview

**Database**: MySQL  
**Total Tables**: 17

### Core Entities
- Users (Patients, Doctors, Donors, Admins)
- Organizations
- Support Groups
- Health Guides
- Workshops
- Alerts
- Medical Needs
- Anonymous Messages
- Documents/Files
- Appointments
- Donations
- Verification Codes

---

##  Key Workflows

### 1. User Registration & Verification
```
User Signs Up → Email Sent → User Verifies Email → Account Activated → Role-Specific Profile Created
```

### 2. Anonymous Consultation
```
Patient Posts Question → Doctors See Question → Doctor Responds → Patient Receives Answer → Thread Continues
```

### 3. Medical Need Request
```
Patient/Org Posts Need → Donors Browse Needs → Donor Makes Donation → Need Status Updated → Confirmation Sent
```

### 4. Support Group Participation
```
User Requests to Join → Admin Approves → User Joins Group → Real-time Chat → Community Support
```

---

##  Future Enhancements

- [ ] Mobile applications (iOS/Android)
- [ ] AI-powered symptom checker
- [ ] Telemedicine prescription system
- [ ] Insurance integration
- [ ] Pharmacy network integration
- [ ] Lab test booking
- [ ] Health tracking wearables integration
- [ ] Multi-language support expansion
- [ ] Advanced analytics dashboard
- [ ] Payment gateway integration

---

##  License

[Specify your license here]

---

## 👨‍ Development Team

[Add team member information]

---

**Next**: [Getting Started Guide →](./02-GETTING-STARTED.md)