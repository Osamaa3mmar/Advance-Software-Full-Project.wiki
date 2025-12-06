# Frontend Architecture

Comprehensive documentation of the HealthPal frontend architecture, built with React, Vite, and modern web technologies.

---

##  Architecture Overview

The frontend follows a **Component-Based Architecture** with React, emphasizing:

- **Reusability**: Modular, reusable components
- **Separation of Concerns**: Clear distinction between UI, logic, and state
- **Performance**: Optimized rendering and lazy loading
- **Maintainability**: Clean code structure and organization

```
┌─────────────────────────────────────────────────────────┐
│                    Presentation Layer                    │
│              (Pages + Components)                        │
│  • UI Rendering                                          │
│  • User Interactions                                     │
│  • Form Handling                                         │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│                   State Management Layer                 │
│              (Context + Custom Hooks)                    │
│  • Global State                                          │
│  • Authentication State                                  │
│  • Language Preferences                                  │
└─────────────────────────────────────────────────────────┘
                         ↓
┌─────────────────────────────────────────────────────────┐
│                   Data Access Layer                      │
│              (Axios + Socket.IO)                         │
│  • API Calls                                             │
│  • Real-time Communication                               │
│  • Error Handling                                        │
└─────────────────────────────────────────────────────────┘
```

---

##  Folder Structure

```
Frontend/
├── public/
│   └── vite.svg                   # Static assets
│
├── src/
│   ├── Components/                # Reusable UI components
│   │   ├── Auth/                  # Authentication components
│   │   │   ├── Login/
│   │   │   │   └── LoginForm.jsx
│   │   │   ├── Signup/
│   │   │   │   └── SignupForm.jsx
│   │   │   ├── ResetPassword/
│   │   │   │   └── PasswordResetForm.jsx
│   │   │   ├── Org/
│   │   │   │   └── OrgLoginForm1.jsx
│   │   │   └── Logo.jsx
│   │   │
│   │   ├── Organization/          # Organization components
│   │   │   ├── AddOrganizationForm.jsx
│   │   │   ├── OrganizationDetailsDialog.jsx
│   │   │   ├── OrganizationEmptyState.jsx
│   │   │   ├── OrganizationFilters.jsx
│   │   │   ├── OrganizationGridItem.jsx
│   │   │   ├── OrganizationListItem.jsx
│   │   │   └── OrganizationLoadingSkeleton.jsx
│   │   │
│   │   ├── Rooms/                 # Video call components
│   │   │   └── Room/
│   │   │       ├── ChatRoom.jsx
│   │   │       ├── Controls.jsx
│   │   │       ├── InvaliedRoomId.jsx
│   │   │       ├── LocalView.jsx
│   │   │       └── RemoteView.jsx
│   │   │
│   │   ├── Sidebar/               # Navigation sidebar
│   │   │   └── Sidebar.jsx
│   │   │
│   │   └── LanguageToggle/        # Language switcher
│   │       └── LanguageToggle.jsx
│   │
│   ├── Page/                      # Route-level pages
│   │   ├── Auth/                  # Authentication pages
│   │   │   ├── LoginPage.jsx
│   │   │   ├── SignupPage.jsx
│   │   │   ├── ResetPassword.jsx
│   │   │   ├── VerifyPage.jsx
│   │   │   └── OrganizationLogin.jsx
│   │   │
│   │   ├── Admin/                 # Admin dashboard pages
│   │   │   ├── DashboardPage.jsx
│   │   │   ├── OrganizationsPage.jsx
│   │   │   └── FilesPage.jsx
│   │   │
│   │   └── Rooms/                 # Video call pages
│   │       └── Room/
│   │           ├── Room.jsx
│   │           └── RoomCheck.jsx
│   │
│   ├── Layout/                    # Page layout templates
│   │   ├── AuthLayout.jsx         # Authentication pages layout
│   │   ├── AdminLayout.jsx        # Admin dashboard layout
│   │   └── RoomsLayout.jsx        # Video rooms layout
│   │
│   ├── Context/                   # React Context providers
│   │   ├── LanguageContext.jsx    # i18n state management
│   │   └── Toast.jsx              # Toast notifications
│   │
│   ├── Hooks/                     # Custom React hooks
│   │   └── useNetworkStatus.jsx   # Network connectivity hook
│   │
│   ├── Locales/                   # Internationalization files
│   │   ├── en/
│   │   │   └── translation.json
│   │   └── ar/
│   │       └── translation.json
│   │
│   ├── assets/                    # Static assets (images, icons)
│   │
│   ├── App.jsx                    # Root component with routing
│   ├── main.jsx                   # Application entry point
│   ├── i18n.js                    # i18n configuration
│   ├── Socket.js                  # Socket.IO client setup
│   └── index.css                  # Global styles
│
├── index.html                     # HTML template
├── vite.config.js                 # Vite configuration
├── eslint.config.js               # ESLint configuration
├── package.json                   # Dependencies
└── README.md                      # Project readme
```

---

##  Technology Stack

### Core Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 18.3.1 | UI framework |
| **Vite** | 6.0.1 | Build tool & dev server |
| **React Router** | 7.9.4 | Client-side routing |

### UI & Styling

| Technology | Version | Purpose |
|------------|---------|---------|
| **TailwindCSS** | 4.1.14 | Utility-first CSS framework |
| **PrimeReact** | 10.9.7 | UI component library |
| **Framer Motion** | 12.23.24 | Animation library |
| **Locomotive Scroll** | 4.1.4 | Smooth scrolling |

### State & Data Management

| Technology | Version | Purpose |
|------------|---------|---------|
| **Axios** | 1.12.2 | HTTP client |
| **React Hook Form** | 7.65.0 | Form management |
| **JWT Decode** | 4.0.0 | Token decoding |

### Real-Time & Media

| Technology | Version | Purpose |
|------------|---------|---------|
| **Socket.IO Client** | 4.8.1 | Real-time communication |
| **Agora RTC** | 4.24.0 | Video/audio calls |
| **Agora Chat** | Latest | Text messaging |

### Internationalization

| Technology | Version | Purpose |
|------------|---------|---------|
| **i18next** | 25.6.0 | i18n framework |
| **react-i18next** | 16.1.0 | React bindings for i18n |

### Data Visualization

| Technology | Version | Purpose |
|------------|---------|---------|
| **Chart.js** | 4.5.1 | Charts and graphs |

---

##  Application Entry Point

### main.jsx

```javascript
import { createRoot } from 'react-dom/client'
import App from './App.jsx'
import { ToastProvider } from './Context/Toast.jsx'
import "primereact/resources/themes/lara-light-cyan/theme.css"

createRoot(document.getElementById('root')).render(
  <ToastProvider>
    <App />
  </ToastProvider>
)
```

**Key Features**:
- Wraps app with `ToastProvider` for global notifications
- Imports PrimeReact theme
- Uses React 18's `createRoot` API

---

## 🛣 Routing Architecture

### App.jsx - Router Configuration

```javascript
const router = createBrowserRouter([
  // Authentication Routes
  {
    path: "/",
    element: <AuthLayout />,
    children: [
      { path: "", element: <LoginPage /> },
      { path: "/login", element: <LoginPage /> },
      { path: "/signup", element: <SignupPage /> },
      { path: "/reset-password", element: <ResetPassword /> },
      { path: "/verify/:code", element: <VerifyPage /> },
      { path: "/login/organaization", element: <OrganizationLogin /> }
    ]
  },
  
  // Main Application Routes
  {
    path: "/main",
    element: <div>Main App Here</div>,
    children: [
      { path: "home", element: <div>Home Page</div> }
    ]
  },
  
  // Organization Routes
  {
    path: "/org",
    element: <div>Organization App Here</div>,
    children: [
      { path: "dashboard", element: <div>Organization Dashboard</div> }
    ]
  },
  
  // Admin Routes
  {
    path: "/admin",
    element: <AdminLayout />,
    children: [
      { path: "", element: <DashboardPage /> },
      { path: "dashboard", element: <DashboardPage /> },
      { path: "health-guides", element: <div>Health Guides Page</div> },
      { path: "alerts", element: <div>Alerts Page</div> },
      { path: "organizations", element: <OrganizationsPage /> },
      { path: "files", element: <FilesPage /> },
      { path: "groups", element: <div>Groups Page</div> }
    ]
  },
  
  // Video Call Routes
  {
    path: "/rooms",
    element: <RoomsLayout />,
    children: [
      { index: true, element: <Navigate to={"/rooms/-9999"} /> },
      {
        path: ":id",
        element: (
          <AgoraRTCProvider client={agoraClient}>
            <RoomCheck />
          </AgoraRTCProvider>
        )
      }
    ]
  }
])
```

**Route Structure**:
- **Nested Routes**: Using `children` for layout composition
- **Dynamic Routes**: `:id` parameters for dynamic content
- **Protected Routes**: Can be wrapped with auth guards
- **Layout Routes**: Shared layouts for route groups

---

##  Component Patterns

### 1. Layout Components

**Purpose**: Provide consistent page structure

**Example - AuthLayout.jsx**:
```javascript
function AuthLayout() {
  return (
    <div className="auth-container">
      <Logo />
      <div className="auth-content">
        <Outlet />  {/* Child routes render here */}
      </div>
      <LanguageToggle />
    </div>
  )
}
```

### 2. Page Components

**Purpose**: Route-level components that compose smaller components

**Example - LoginPage.jsx**:
```javascript
function LoginPage() {
  return (
    <div className="login-page">
      <h1>{t('login.title')}</h1>
      <LoginForm />
    </div>
  )
}
```

### 3. Feature Components

**Purpose**: Self-contained feature implementations

**Example - LoginForm.jsx**:
```javascript
function LoginForm() {
  const { register, handleSubmit } = useForm()
  const navigate = useNavigate()
  
  const onSubmit = async (data) => {
    const response = await axios.post('/api/auth/login', data)
    localStorage.setItem('token', response.data.token)
    navigate('/main/home')
  }
  
  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} />
      <input {...register('password')} type="password" />
      <button type="submit">Login</button>
    </form>
  )
}
```

### 4. Presentational Components

**Purpose**: Pure UI components without business logic

**Example - OrganizationGridItem.jsx**:
```javascript
function OrganizationGridItem({ organization }) {
  return (
    <div className="org-card">
      <img src={organization.profile_image_url} />
      <h3>{organization.name}</h3>
      <p>{organization.type}</p>
      <p>{organization.city}</p>
    </div>
  )
}
```

---

##  Internationalization (i18n)

### Configuration (i18n.js)

```javascript
import i18n from "i18next"
import { initReactI18next } from "react-i18next"
import en from "./locales/en/translation.json"
import ar from "./locales/ar/translation.json"

i18n
  .use(initReactI18next)
  .init({
    resources: {
      en: { translation: en },
      ar: { translation: ar }
    },
    lng: "en",
    fallbackLng: "en",
    interpolation: {
      escapeValue: false
    }
  })
```

### Language Context

```javascript
export const LanguageContext = createContext()

export const LanguageProvider = ({ children }) => {
  const [current, setCurrent] = useState("en")
  
  const changeLanguage = (lang) => {
    i18n.changeLanguage(lang)
    document.documentElement.dir = lang === "en" ? "ltr" : "rtl"
    localStorage.setItem("lang", lang)
    setCurrent(lang)
  }
  
  const toggleLanguage = () => {
    const next = current === "en" ? "ar" : "en"
    changeLanguage(next)
  }
  
  return (
    <LanguageContext.Provider value={{ 
      currentLang: current, 
      changeLanguage, 
      toggleLanguage 
    }}>
      {children}
    </LanguageContext.Provider>
  )
}
```

### Usage in Components

```javascript
import { useTranslation } from 'react-i18next'

function MyComponent() {
  const { t } = useTranslation()
  
  return (
    <div>
      <h1>{t('welcome.title')}</h1>
      <p>{t('welcome.description')}</p>
    </div>
  )
}
```

### Translation Files Structure

**en/translation.json**:
```json
{
  "welcome": {
    "title": "Welcome to HealthPal",
    "description": "Your health companion"
  },
  "login": {
    "title": "Login",
    "email": "Email",
    "password": "Password",
    "submit": "Sign In"
  }
}
```

**ar/translation.json**:
```json
{
  "welcome": {
    "title": "مرحباً بك في HealthPal",
    "description": "رفيقك الصحي"
  },
  "login": {
    "title": "تسجيل الدخول",
    "email": "البريد الإلكتروني",
    "password": "كلمة المرور",
    "submit": "دخول"
  }
}
```

---

##  Toast Notifications

### Toast Context

```javascript
const ToastContext = createContext()

export const ToastProvider = ({ children }) => {
  const toast = useRef(null)
  
  return (
    <ToastContext.Provider value={{ toast }}>
      {children}
    </ToastContext.Provider>
  )
}
```

### Usage

```javascript
import { useContext } from 'react'
import ToastContext from './Context/Toast'

function MyComponent() {
  const { toast } = useContext(ToastContext)
  
  const showSuccess = () => {
    toast.current.show({
      severity: 'success',
      summary: 'Success',
      detail: 'Operation completed',
      life: 3000
    })
  }
  
  const showError = () => {
    toast.current.show({
      severity: 'error',
      summary: 'Error',
      detail: 'Operation failed',
      life: 3000
    })
  }
  
  return <button onClick={showSuccess}>Show Toast</button>
}
```

---

##  Real-Time Communication

### Socket.IO Setup (Socket.js)

```javascript
import { io } from "socket.io-client"

const socket = io("http://localhost:5555")

export default socket
```

### Usage in Components

```javascript
import { useEffect, useState } from 'react'
import socket from './Socket'

function ChatRoom() {
  const [messages, setMessages] = useState([])
  
  useEffect(() => {
    // Listen for new messages
    socket.on('newMessage', (message) => {
      setMessages(prev => [...prev, message])
    })
    
    return () => {
      socket.off('newMessage')
    }
  }, [])
  
  const sendMessage = (content) => {
    socket.emit('message', { content })
  }
  
  return (
    <div>
      {messages.map(msg => <div key={msg.id}>{msg.content}</div>)}
      <button onClick={() => sendMessage('Hello')}>Send</button>
    </div>
  )
}
```

---

##  Video Conferencing (Agora)

### Agora Client Setup

```javascript
import AgoraRTC, { AgoraRTCProvider } from "agora-rtc-react"

const agoraClient = AgoraRTC.createClient({ 
  codec: "vp8", 
  mode: "rtc" 
})

// Wrap video components with provider
<AgoraRTCProvider client={agoraClient}>
  <VideoRoom />
</AgoraRTCProvider>
```

### Video Room Components

**LocalView.jsx** - Display local camera:
```javascript
function LocalView() {
  const { localVideoTrack } = useLocalVideo()
  
  return (
    <div className="local-video">
      <VideoPlayer videoTrack={localVideoTrack} />
    </div>
  )
}
```

**RemoteView.jsx** - Display remote participants:
```javascript
function RemoteView() {
  const { remoteUsers } = useRemoteUsers()
  
  return (
    <div className="remote-videos">
      {remoteUsers.map(user => (
        <VideoPlayer key={user.uid} videoTrack={user.videoTrack} />
      ))}
    </div>
  )
}
```

---

##  Custom Hooks

### useNetworkStatus Hook

```javascript
export function useNetworkStatus() {
  const [isOnline, setIsOnline] = useState(navigator.onLine)
  
  useEffect(() => {
    const handleOnline = () => setIsOnline(true)
    const handleOffline = () => setIsOnline(false)
    
    window.addEventListener('online', handleOnline)
    window.addEventListener('offline', handleOffline)
    
    return () => {
      window.removeEventListener('online', handleOnline)
      window.removeEventListener('offline', handleOffline)
    }
  }, [])
  
  return isOnline
}
```

**Usage**:
```javascript
function MyComponent() {
  const isOnline = useNetworkStatus()
  
  return (
    <div>
      {!isOnline && <div className="offline-banner">You are offline</div>}
    </div>
  )
}
```

---

##  Styling Approach

### TailwindCSS Utility Classes

```jsx
<div className="flex items-center justify-between p-4 bg-white rounded-lg shadow-md">
  <h2 className="text-2xl font-bold text-gray-800">Title</h2>
  <button className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
    Click Me
  </button>
</div>
```

### PrimeReact Components

```jsx
import { Button } from 'primereact/button'
import { Dialog } from 'primereact/dialog'
import { DataTable } from 'primereact/datatable'

function MyComponent() {
  return (
    <>
      <Button label="Submit" icon="pi pi-check" />
      <DataTable value={data} paginator rows={10}>
        <Column field="name" header="Name" />
        <Column field="email" header="Email" />
      </DataTable>
    </>
  )
}
```

---

##  State Management Strategy

### Local State (useState)

For component-specific state:
```javascript
const [count, setCount] = useState(0)
const [isOpen, setIsOpen] = useState(false)
```

### Context API

For global state:
- **LanguageContext**: Current language and toggle function
- **ToastContext**: Toast notification reference
- **AuthContext**: User authentication state (to be implemented)

### URL State (React Router)

For shareable state:
```javascript
const [searchParams] = useSearchParams()
const page = searchParams.get('page') || 1
```

---

##  Authentication Flow

### Login Process

```javascript
// 1. User submits login form
const onSubmit = async (data) => {
  try {
    // 2. Call login API
    const response = await axios.post('/api/auth/login', data)
    
    // 3. Store token
    localStorage.setItem('token', response.data.token)
    
    // 4. Decode token to get user info
    const decoded = jwtDecode(response.data.token)
    
    // 5. Navigate based on role
    if (decoded.role === 'ADMIN') {
      navigate('/admin/dashboard')
    } else {
      navigate('/main/home')
    }
  } catch (error) {
    toast.current.show({
      severity: 'error',
      summary: 'Login Failed',
      detail: error.response.data.message
    })
  }
}
```

### Protected Routes (To Implement)

```javascript
function ProtectedRoute({ children, allowedRoles }) {
  const token = localStorage.getItem('token')
  
  if (!token) {
    return <Navigate to="/login" />
  }
  
  const decoded = jwtDecode(token)
  
  if (!allowedRoles.includes(decoded.role)) {
    return <Navigate to="/unauthorized" />
  }
  
  return children
}
```

---

##  Performance Optimization

### Code Splitting

```javascript
import { lazy, Suspense } from 'react'

const DashboardPage = lazy(() => import('./Page/Admin/DashboardPage'))

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <DashboardPage />
    </Suspense>
  )
}
```

### Memoization

```javascript
import { useMemo, useCallback } from 'react'

function ExpensiveComponent({ data }) {
  // Memoize expensive calculations
  const processedData = useMemo(() => {
    return data.map(item => /* expensive operation */)
  }, [data])
  
  // Memoize callbacks
  const handleClick = useCallback(() => {
    // handle click
  }, [])
  
  return <div onClick={handleClick}>{processedData}</div>
}
```

---

##  Testing Strategy

### Component Testing

```javascript
import { render, screen } from '@testing-library/react'
import LoginForm from './LoginForm'

test('renders login form', () => {
  render(<LoginForm />)
  expect(screen.getByLabelText(/email/i)).toBeInTheDocument()
  expect(screen.getByLabelText(/password/i)).toBeInTheDocument()
})
```

---

##  Build & Deployment

### Development Build

```bash
npm run dev
```

### Production Build

```bash
npm run build
# Output in 'dist' folder
```

### Preview Production Build

```bash
npm run preview
```

---

**Previous**: [← API Reference](./04-API-REFERENCE.md)  
**Next**: [Database Design →](./06-DATABASE-DESIGN.md)