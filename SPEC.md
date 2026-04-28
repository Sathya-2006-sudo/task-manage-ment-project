# Task Management Web Application - Specification

## 1. Project Overview

**Project Name:** TaskFlow - Task Management Application  
**Type:** Full-stack Web Application  
**Core Functionality:** A task management app that allows users to create, organize, track their daily tasks with secure authentication  
**Target Users:** Professionals, students, and anyone needing task organization

---

## 2. Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React.js (Vite) |
| Backend | Node.js + Express |
| Database | MongoDB (Mongoose ODM) |
| Authentication | JWT (JSON Web Tokens) |
| Styling | Custom CSS (no frameworks) |

---

## 3. UI/UX Specification

### Color Palette
| Role | Color | Hex |
|------|-------|-----|
| Background Primary | Deep Charcoal | `#0f0f0f` |
| Background Secondary | Dark Slate | `#1a1a2e` |
| Background Card | Midnight Blue | `#16213e` |
| Accent Primary | Electric Cyan | `#00d9ff` |
| Accent Secondary | Vivid Purple | `#7c3aed` |
| Success | Emerald | `#10b981` |
| Warning | Amber | `#f59e0b` |
| Danger | Coral Red | `#ef4444` |
| Text Primary | Off White | `#f1f5f9` |
| Text Secondary | Cool Gray | `#94a3b8` |
| Border | Slate Border | `#334155` |

### Typography
- **Headings:** "Outfit", sans-serif (Google Fonts)
- **Body:** "DM Sans", sans-serif (Google Fonts)
- **Monospace:** "JetBrains Mono" for code/dates

### Font Sizes
| Element | Size |
|---------|------|
| H1 | 2.5rem |
| H2 | 1.75rem |
| H3 | 1.25rem |
| Body | 1rem |
| Small | 0.875rem |

### Spacing System
- Base unit: 4px
- xs: 4px, sm: 8px, md: 16px, lg: 24px, xl: 32px, 2xl: 48px

### Layout Structure
```
┌─────────────────────────────────────────────────────┐
│  Header (Logo + Navigation + User Menu)             │
├─────────────────────────────────────────────────────┤
│  Auth Pages:  Centered card with form               │
│  Dashboard:   Sidebar (filters) + Main Content      │
│               - Task stats                         │
│               - Task list/grid                      │
└─────────────────────────────────────────────────────┘
```

### Responsive Breakpoints
| Device | Width |
|--------|-------|
| Mobile | < 640px |
| Tablet | 640px - 1024px |
| Desktop | > 1024px |

### Visual Effects
- Cards: `box-shadow: 0 4px 24px rgba(0, 217, 255, 0.08)`
- Hover: `transform: translateY(-2px)` with 0.3s ease
- Buttons: Gradient backgrounds with glow effect
- Inputs: Border glow on focus (`0 0 0 3px rgba(0, 217, 255, 0.2)`)
- Page transitions: Fade in with 0.4s

### Components

#### Header
- Logo (left): "TaskFlow" with cyan accent
- Navigation (center): Dashboard, Tasks (when logged in)
- User Menu (right): Avatar, dropdown with logout

#### Auth Forms
- Floating labels
- Input validation with error states
- Submit button with loading spinner
- Link to alternate form (Login ↔ Signup)

#### Task Card
- Title (bold), Description (truncated)
- Status badge (colored by status)
- Priority indicator (colored dot)
- Due date with icon
- Actions: Edit, Delete (on hover)

#### Task Form Modal
- Title input (required)
- Description textarea
- Status dropdown: To Do, In Progress, Done
- Priority dropdown: Low, Medium, High
- Due date picker
- Save/Cancel buttons

#### Sidebar (Dashboard)
- Filter by status
- Filter by priority
- Sort options
- Clear filters button

---

## 4. Functionality Specification

### Authentication
- **Signup:** Email, Password, Confirm Password
- **Login:** Email, Password
- **Logout:** Clear JWT from localStorage
- **Protected Routes:** Redirect to login if unauthenticated
- **JWT:** Store in localStorage, send in Authorization header

### Task CRUD Operations

#### Create Task
- Title (required, max 100 chars)
- Description (optional, max 500 chars)
- Status: "todo" | "in-progress" | "done"
- Priority: "low" | "medium" | "high"
- Due Date: Date string (optional)

#### Read Tasks
- Get all tasks for authenticated user
- Populate user field with user info

#### Update Task
- Edit all fields
- Only owner can update

#### Delete Task
- Soft delete or hard delete
- Only owner can delete

### API Endpoints

```
POST   /api/auth/signup        - Register new user
POST   /api/auth/login         - Login user
GET    /api/auth/me           - Get current user

GET    /api/tasks             - Get all tasks
POST   /api/tasks             - Create task
GET    /api/tasks/:id          - Get single task
PUT    /api/tasks/:id          - Update task
DELETE /api/tasks/:id          - Delete task
```

### Data Models

#### User
```javascript
{
  _id: ObjectId,
  email: String (unique, required),
  password: String (hashed, required),
  name: String (optional),
  createdAt: Date,
  updatedAt: Date
}
```

#### Task
```javascript
{
  _id: ObjectId,
  user: ObjectId (ref: User),
  title: String (required, max 100),
  description: String (max 500),
  status: String (enum: ['todo', 'in-progress', 'done']),
  priority: String (enum: ['low', 'medium', 'high']),
  dueDate: Date (optional),
  createdAt: Date,
  updatedAt: Date
}
```

---

## 5. Advanced Features

### Filtering & Sorting
- Filter by status (multi-select)
- Filter by priority
- Sort by: Created date, Due date, Priority, Title

### Real-time Updates (Optional)
- WebSocket connection for instant updates
- Note: Will implement REST first, WebSocket as enhancement

### Drag-and-Drop (Optional)
- Kanban-style board
- Note: Will implement list view first

---

## 6. Acceptance Criteria

### Authentication
- [ ] User can signup with email/password
- [ ] User can login and receive JWT
- [ ] Unauthorized users cannot access dashboard
- [ ] User can logout

### Tasks
- [ ] User can create a task with all fields
- [ ] User can view all their tasks
- [ ] User can edit a task
- [ ] User can delete a task
- [ ] Tasks display correct status/priority colors

### UI/UX
- [ ] Responsive on mobile, tablet, desktop
- [ ] Dark theme with cyan accents applied
- [ ] Loading states show spinners
- [ ] Error states show messages
- [ ] Smooth hover animations on cards

### API
- [ ] All endpoints return proper status codes
- [ ] JWT validation works
- [ ] User can only see their own tasks