# Database Design

Comprehensive documentation of the HealthPal database schema, relationships, and design decisions.

---

##  Database Overview

**Database Management System**: MySQL 8.0+  
**Database Name**: `HealthPal`  
**Total Tables**: 17  
**Character Set**: UTF-8  
**Collation**: utf8mb4_unicode_ci

---

##  Entity Relationship Diagram

```
┌──────────┐         ┌──────────┐         ┌──────────┐
│  users   │────────▶│ patients │         │ doctors  │
│          │         │          │         │          │
└──────────┘         └──────────┘         └──────────┘
     │                    │                     │
     │                    │                     │
     ▼                    ▼                     ▼
┌──────────┐         ┌──────────┐         ┌──────────┐
│  donors  │         │  files   │         │appointments│
└──────────┘         └──────────┘         └──────────┘
```

---

##  Table Schemas

### 1. users

**Purpose**: Core user accounts for all user types

```sql
CREATE TABLE users (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(20),
    last_name VARCHAR(20),
    email VARCHAR(120) UNIQUE,
    email_verified TINYINT(1) DEFAULT 0,
    profile_image_url VARCHAR(500),
    password VARCHAR(255),
    birth_date DATE,
    phone_number VARCHAR(30),
    street VARCHAR(30),
    city VARCHAR(30),
    role ENUM('PATIENT','DONOR','DOCTOR','ADMIN') NOT NULL DEFAULT 'PATIENT',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Key Fields**:
- `id`: Primary key, auto-increment
- `email`: Unique identifier for login
- `email_verified`: Email verification status
- `role`: User type (PATIENT, DONOR, DOCTOR, ADMIN)
- `password`: Bcrypt hashed password

**Indexes**:
- PRIMARY KEY on `id`
- UNIQUE INDEX on `email`

---

### 2. patients

**Purpose**: Extended profile for patient users

```sql
CREATE TABLE patients (
    user_id BIGINT UNSIGNED PRIMARY KEY,
    insurance_number VARCHAR(100),
    medical_info VARCHAR(1000),
    is_verify TINYINT(1) DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_patients_user FOREIGN KEY (user_id)
        REFERENCES users (id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

**Key Fields**:
- `user_id`: Foreign key to users table
- `insurance_number`: Health insurance ID
- `medical_info`: Medical history and conditions
- `is_verify`: Admin verification status

**Relationships**:
- One-to-one with `users`
- One-to-many with `files`
- One-to-many with `medical_needs`
- One-to-many with `reservations`

---

### 3. doctors

**Purpose**: Extended profile for doctor users

```sql
CREATE TABLE doctors (
    user_id BIGINT UNSIGNED PRIMARY KEY,
    specialization VARCHAR(255),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_doctors_user FOREIGN KEY (user_id)
        REFERENCES users (id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

**Key Fields**:
- `user_id`: Foreign key to users table
- `specialization`: Medical specialization (e.g., Cardiology)

**Relationships**:
- One-to-one with `users`
- One-to-many with `doctor_appointments`
- One-to-many with `files`

---

### 4. donors

**Purpose**: Extended profile for donor users

```sql
CREATE TABLE donors (
    user_id BIGINT UNSIGNED PRIMARY KEY,
    name VARCHAR(255),
    contact_info VARCHAR(500),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_donors_user FOREIGN KEY (user_id)
        REFERENCES users (id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

**Key Fields**:
- `user_id`: Foreign key to users table
- `name`: Donor organization/individual name
- `contact_info`: Additional contact details

**Relationships**:
- One-to-one with `users`
- One-to-many with `donations`

---

### 5. organizations

**Purpose**: Healthcare organizations (hospitals, clinics, etc.)

```sql
CREATE TABLE organizations (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    type ENUM('HOSPITAL','PHARMACY','CLINIC','LABORATORY','CHARITY','BLOOD_BANK','OTHER'),
    email VARCHAR(255),
    password VARCHAR(255),
    is_active TINYINT(1) DEFAULT 1,
    phone_number VARCHAR(50),
    profile_image_url VARCHAR(500),
    street VARCHAR(255),
    city VARCHAR(100),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Organization Types**:
- `HOSPITAL`: Medical hospitals
- `PHARMACY`: Pharmacies and drug stores
- `CLINIC`: Medical clinics
- `LABORATORY`: Diagnostic laboratories
- `CHARITY`: Charitable organizations
- `BLOOD_BANK`: Blood donation centers
- `OTHER`: Other healthcare facilities

**Relationships**:
- One-to-many with `medical_needs`

---

### 6. support_groups

**Purpose**: Community support groups for patients

```sql
CREATE TABLE support_groups (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    description VARCHAR(1000),
    category VARCHAR(100),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Key Fields**:
- `name`: Group name
- `description`: Group purpose and description
- `category`: Group category (e.g., "Diabetes Support")

**Relationships**:
- One-to-many with `group_member`
- One-to-many with `group_messages`

---

### 7. group_member

**Purpose**: Junction table for group membership

```sql
CREATE TABLE group_member (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    group_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    role VARCHAR(100),
    status ENUM('ACTIVE','INACTIVE','BANNED'),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_groupmember_group FOREIGN KEY (group_id)
        REFERENCES support_groups (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT fk_groupmember_user FOREIGN KEY (user_id)
        REFERENCES users (id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

**Status Values**:
- `ACTIVE`: Active member
- `INACTIVE`: Temporarily inactive
- `BANNED`: Banned from group

---

### 8. group_messages

**Purpose**: Messages within support groups

```sql
CREATE TABLE group_messages (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    group_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NULL,
    message VARCHAR(2000),
    asset_link VARCHAR(1000),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_groupmessage_group FOREIGN KEY (group_id)
        REFERENCES support_groups (id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT fk_groupmessage_user FOREIGN KEY (user_id)
        REFERENCES users (id) ON DELETE SET NULL ON UPDATE CASCADE
);
```

**Key Fields**:
- `message`: Text content
- `asset_link`: Optional file/image URL
- `user_id`: NULL for deleted users

---

### 9. health_guides

**Purpose**: Educational health content

```sql
CREATE TABLE health_guides (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Note**: Content stored in `health_guide_translations` for i18n support

---

### 10. health_guide_translations

**Purpose**: Multilingual content for health guides

```sql
CREATE TABLE health_guide_translations (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    health_guide_id BIGINT UNSIGNED NOT NULL,
    category_en VARCHAR(255),
    category_ar VARCHAR(255),
    title_en VARCHAR(255),
    title_ar VARCHAR(255),
    content_en VARCHAR(3000),
    content_ar VARCHAR(3000),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_hgt_guide FOREIGN KEY (health_guide_id)
        REFERENCES health_guides (id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

**Supported Languages**:
- English (`_en` suffix)
- Arabic (`_ar` suffix)

---

### 11. workshops

**Purpose**: Health education workshops and events

```sql
CREATE TABLE workshops (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255),
    description VARCHAR(2000),
    type ENUM('HEALTH_EDUCATION','TRAINING','WEBINAR','ONLINE_COURSE','WORKSHOP','OTHER'),
    link VARCHAR(500),
    location VARCHAR(255),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Workshop Types**:
- `HEALTH_EDUCATION`: Educational sessions
- `TRAINING`: Professional training
- `WEBINAR`: Online webinars
- `ONLINE_COURSE`: Online courses
- `WORKSHOP`: Hands-on workshops
- `OTHER`: Other event types

---

### 12. alerts

**Purpose**: System-wide health alerts and notifications

```sql
CREATE TABLE alerts (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(25),
    description VARCHAR(1000),
    type ENUM('GENERAL','EMERGENCY','HEALTH_TIP','EVENT','OTHER'),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Alert Types**:
- `GENERAL`: General announcements
- `EMERGENCY`: Emergency alerts
- `HEALTH_TIP`: Health tips
- `EVENT`: Event notifications
- `OTHER`: Other alerts

---

### 13. medical_needs

**Purpose**: Medical assistance requests

```sql
CREATE TABLE medical_needs (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    description VARCHAR(2000),
    org_id BIGINT UNSIGNED,
    patient_id BIGINT UNSIGNED,
    is_request TINYINT(1) DEFAULT 0,
    price DECIMAL(12,2) DEFAULT 0.00,
    quantity INT DEFAULT 0,
    type ENUM('MEDICATION','EQUIPMENT','SUPPLIES','SURGERY','THERAPY','DIAGNOSTIC','CONSULTATION','OTHER') NOT NULL,
    status ENUM('PENDING','IN_PROGRESS','FULFILLED','CANCELED'),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_medicalneed_org FOREIGN KEY (org_id)
        REFERENCES organizations (id) ON DELETE SET NULL ON UPDATE CASCADE,
    CONSTRAINT fk_medicalneed_patient FOREIGN KEY (patient_id)
        REFERENCES patients (user_id) ON DELETE SET NULL ON UPDATE CASCADE
);
```

**Need Types**:
- `MEDICATION`: Medicines and drugs
- `EQUIPMENT`: Medical equipment
- `SUPPLIES`: Medical supplies
- `SURGERY`: Surgical procedures
- `THERAPY`: Therapy sessions
- `DIAGNOSTIC`: Diagnostic tests
- `CONSULTATION`: Medical consultations
- `OTHER`: Other needs

**Status Values**:
- `PENDING`: Awaiting fulfillment
- `IN_PROGRESS`: Being processed
- `FULFILLED`: Completed
- `CANCELED`: Canceled

---

### 14. donations

**Purpose**: Track donations to medical needs

```sql
CREATE TABLE donations (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    donor_id BIGINT UNSIGNED,
    medical_need_id BIGINT UNSIGNED,
    amount DECIMAL(12,2) DEFAULT 0.00,
    status ENUM('SUCCESS','CANCELED','FAILED'),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_donations_donor FOREIGN KEY (donor_id)
        REFERENCES donors (user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT fk_donations_medicalneed FOREIGN KEY (medical_need_id)
        REFERENCES medical_needs (id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

**Status Values**:
- `SUCCESS`: Donation completed
- `CANCELED`: Donation canceled
- `FAILED`: Donation failed

---

### 15. anonymous_messages

**Purpose**: Anonymous health consultations

```sql
CREATE TABLE anonymous_messages (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    is_replay TINYINT(1) DEFAULT 0,
    replay_id BIGINT UNSIGNED,
    content VARCHAR(2000),
    asset_link VARCHAR(1000),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_anonymous_replay FOREIGN KEY (replay_id)
        REFERENCES anonymous_messages (id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

**Key Features**:
- Self-referencing for threaded conversations
- `is_replay`: Distinguishes questions from answers
- `replay_id`: Links replies to original messages

---

### 16. files

**Purpose**: File storage references (Cloudinary URLs)

```sql
CREATE TABLE files (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    patient_id BIGINT UNSIGNED NULL,
    guide_id BIGINT UNSIGNED NULL,
    doctor_id BIGINT UNSIGNED NULL,
    link VARCHAR(1000),
    type ENUM('PATIENT_RECORD','HEALTH_GUIDE','DOCTOR_CERTIFICATE','OTHER'),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_files_patient FOREIGN KEY (patient_id)
        REFERENCES patients (user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT fk_files_guide FOREIGN KEY (guide_id)
        REFERENCES health_guides (id) ON DELETE SET NULL ON UPDATE CASCADE,
    CONSTRAINT fk_files_doctor FOREIGN KEY (doctor_id)
        REFERENCES doctors (user_id) ON DELETE SET NULL ON UPDATE CASCADE
);
```

**File Types**:
- `PATIENT_RECORD`: Patient medical records
- `HEALTH_GUIDE`: Health guide attachments
- `DOCTOR_CERTIFICATE`: Doctor certificates
- `OTHER`: Other files

---

### 17. verification_codes

**Purpose**: Email verification and password reset codes

```sql
CREATE TABLE verification_codes (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    target_type ENUM('ORGANIZATION_REGISTER','VERIFY_PATIENT','RESET_PASSWORD','VERIFY_EMAIL','OTHER'),
    target_id BIGINT UNSIGNED,
    code VARCHAR(100),
    expires_at DATETIME,
    is_used TINYINT(1) DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**Code Types**:
- `VERIFY_EMAIL`: Email verification
- `RESET_PASSWORD`: Password reset
- `ORGANIZATION_REGISTER`: Organization setup
- `VERIFY_PATIENT`: Patient verification
- `OTHER`: Other verification types

---

### 18. doctor_appointments

**Purpose**: Doctor availability slots

```sql
CREATE TABLE doctor_appointments (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    doctor_id BIGINT UNSIGNED NOT NULL,
    start_time DATETIME,
    end_time DATETIME,
    category VARCHAR(100),
    additional_info VARCHAR(1000),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_appointment_doctor FOREIGN KEY (doctor_id)
        REFERENCES doctors (user_id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

---

### 19. reservations

**Purpose**: Patient appointment bookings

```sql
CREATE TABLE reservations (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    patient_id BIGINT UNSIGNED NOT NULL,
    doctor_appointment_id BIGINT UNSIGNED,
    pref VARCHAR(255),
    status ENUM('PENDING','CONFIRMED','COMPLETED','CANCELED'),
    start_time DATETIME,
    end_time DATETIME,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_reservation_patient FOREIGN KEY (patient_id)
        REFERENCES patients (user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT fk_reservation_appointment FOREIGN KEY (doctor_appointment_id)
        REFERENCES doctor_appointments (id) ON DELETE CASCADE ON UPDATE CASCADE
);
```

---

##  Relationship Summary

### One-to-One Relationships

| Parent | Child | Description |
|--------|-------|-------------|
| users | patients | User account to patient profile |
| users | doctors | User account to doctor profile |
| users | donors | User account to donor profile |

### One-to-Many Relationships

| Parent | Child | Description |
|--------|-------|-------------|
| users | group_member | User can join multiple groups |
| support_groups | group_member | Group has multiple members |
| support_groups | group_messages | Group has multiple messages |
| users | group_messages | User sends multiple messages |
| health_guides | health_guide_translations | Guide has translations |
| health_guides | files | Guide has attached files |
| patients | files | Patient has medical records |
| doctors | files | Doctor has certificates |
| doctors | doctor_appointments | Doctor has appointment slots |
| patients | reservations | Patient makes reservations |
| organizations | medical_needs | Organization posts needs |
| patients | medical_needs | Patient requests needs |
| donors | donations | Donor makes donations |
| medical_needs | donations | Need receives donations |
| anonymous_messages | anonymous_messages | Message has replies (self-ref) |

---

##  Security Considerations

### Password Storage
- Passwords hashed using bcrypt with salt rounds
- Never stored in plain text

### Cascade Deletes
- User deletion cascades to related profiles
- Message deletion preserves conversation integrity

### Soft Deletes
- Some foreign keys use `SET NULL` instead of CASCADE
- Preserves data integrity for historical records

---

##  Indexing Strategy

### Primary Indexes
- All tables have PRIMARY KEY on `id` or `user_id`

### Unique Indexes
- `users.email` - Ensures unique login credentials

### Foreign Key Indexes
- Automatic indexes on all foreign key columns
- Improves JOIN performance

### Recommended Additional Indexes

```sql
-- Improve search performance
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_organizations_type ON organizations(type);
CREATE INDEX idx_organizations_city ON organizations(city);
CREATE INDEX idx_medical_needs_status ON medical_needs(status);
CREATE INDEX idx_medical_needs_type ON medical_needs(type);
CREATE INDEX idx_group_messages_group_id ON group_messages(group_id);
CREATE INDEX idx_verification_codes_code ON verification_codes(code);
```

---

##  Database Migrations

### Initial Setup

```bash
mysql -u root -p HealthPal < Database.sql
```

### Backup

```bash
mysqldump -u root -p HealthPal > backup_$(date +%Y%m%d).sql
```

### Restore

```bash
mysql -u root -p HealthPal < backup_20241201.sql
```

---

##  Sample Queries

### Get User with Profile

```sql
SELECT u.*, p.insurance_number, p.medical_info
FROM users u
LEFT JOIN patients p ON u.id = p.user_id
WHERE u.email = 'user@example.com';
```

### Get Group with Member Count

```sql
SELECT sg.*, COUNT(gm.id) as member_count
FROM support_groups sg
LEFT JOIN group_member gm ON sg.id = gm.group_id AND gm.status = 'ACTIVE'
GROUP BY sg.id;
```

### Get Medical Needs with Donations

```sql
SELECT mn.*, 
       COALESCE(SUM(d.amount), 0) as total_donated,
       mn.price - COALESCE(SUM(d.amount), 0) as remaining
FROM medical_needs mn
LEFT JOIN donations d ON mn.id = d.medical_need_id AND d.status = 'SUCCESS'
WHERE mn.status = 'PENDING'
GROUP BY mn.id;
```

---

**Previous**: [← Frontend Architecture](./05-FRONTEND-ARCHITECTURE.md)  
**Next**: [Authentication Guide →](./07-AUTHENTICATION.md)
