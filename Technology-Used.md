# Technologies Used

## Introduction
The EcoLearn platform is developed using a modern full-stack technology stack that ensures scalability, performance, and a rich user experience. The system integrates frontend technologies for user interaction, backend frameworks for business logic, database systems for data storage, and additional tools for deployment, authentication, and development.

---

## 1. Frontend Technologies

### React.js
React.js is used to build the user interface of EcoLearn. It is a component-based JavaScript library that enables efficient rendering and modular UI development.

#### Key Features:
- Component-based architecture for reusable UI elements  
- Virtual DOM for fast rendering and performance  
- State management using React Hooks (`useState`, `useEffect`)  
- Seamless API integration using Axios  

#### Usage in Project:
- Building pages such as Dashboard, Modules, Challenges, Leaderboard, Profile, and Admin  
- Handling routing and navigation  
- Managing dynamic UI updates (eco-points, submissions, leaderboard)

---

### Tailwind CSS
Tailwind CSS is used for styling the frontend. It is a utility-first CSS framework that allows rapid UI development with consistent design.

#### Key Features:
- Utility-based styling approach  
- Responsive design support  
- Customizable themes and components  
- Clean and modern UI design  

#### Usage in Project:
- Designing gamified UI (cards, badges, buttons)  
- Creating responsive layouts  
- Maintaining consistent color schemes (green sustainability theme)

---

### Axios
Axios is used for handling HTTP requests between frontend and backend.

#### Key Features:
- Promise-based HTTP client  
- Easy API integration  
- Supports interceptors for authentication  

#### Usage in Project:
- Sending API requests (`GET`, `POST`, `PUT`)  
- Attaching JWT tokens for secure communication  
- Handling global error responses  

---

## 2. Backend Technologies

### Flask
Flask is a lightweight Python web framework used to build the backend APIs.

#### Key Features:
- Minimal and flexible framework  
- Easy REST API development  
- Integration with extensions (JWT, SQLAlchemy)  

#### Usage in Project:
- Creating RESTful APIs (`/api/auth`, `/api/modules`, etc.)  
- Handling business logic (quiz scoring, submissions, leaderboard)  
- Managing authentication and authorization  

---

### Flask-SQLAlchemy
Flask-SQLAlchemy is an ORM (Object Relational Mapper) used to interact with the database.

#### Key Features:
- Simplifies database operations  
- Supports object-oriented database queries  
- Reduces SQL complexity  

#### Usage in Project:
- Defining models (`User`, `Modules`, `Submissions`)  
- Performing CRUD operations  
- Managing relationships between tables  

---

### Flask-JWT-Extended
Used for implementing authentication using JSON Web Tokens (JWT).

#### Key Features:
- Secure token-based authentication  
- Role-based access control  
- Token expiration and refresh  

#### Usage in Project:
- Login and registration authentication  
- Protecting routes (admin, submissions, leaderboard)  
- Managing user sessions  

---

### Flask-CORS
Flask-CORS is used to enable Cross-Origin Resource Sharing.

#### Key Features:
- Allows frontend and backend to communicate  
- Handles browser security restrictions  

#### Usage in Project:
- Connecting React frontend (localhost:5173) with Flask backend (localhost:5000)

---

## 3. Database Technologies

### Supabase (PostgreSQL)
Supabase provides a cloud-hosted PostgreSQL database used for storing application data.

#### Key Features:
- Fully managed PostgreSQL database  
- Real-time capabilities  
- Secure and scalable cloud storage  

#### Usage in Project:
- Storing user data (students and teachers)  
- Managing modules and quizzes  
- Tracking submissions and eco-points  
- Maintaining leaderboard rankings  

---

### PostgreSQL
PostgreSQL is a relational database system known for reliability and performance.

#### Key Features:
- ACID compliance  
- Advanced querying capabilities  
- High scalability  

#### Usage in Project:
- Structured data storage  
- Handling relationships between entities (users, modules, submissions)

---

## 4. Augmented Reality (AR) Technologies

### A-Frame
A-Frame is a web framework used for building AR and VR experiences.

#### Key Features:
- HTML-based AR development  
- Easy integration with web applications  

---

### AR.js
AR.js is used to implement marker-based augmented reality in the browser.

#### Key Features:
- Lightweight AR library  
- Works directly in web browsers  
- No additional app installation required  

#### Usage in Project:
- “Scan & Learn” feature  
- Displaying environmental information using camera  

---

## 5. Development Tools

### Visual Studio Code
Used as the primary code editor.

#### Features:
- IntelliSense and debugging  
- Extension support (Python, React, Tailwind)  

---

### Git & GitHub
Used for version control and project management.

#### Features:
- Source code tracking  
- Collaboration  
- GitHub Wiki for documentation  

---

### Postman
Used for API testing.

#### Features:
- Testing API endpoints  
- Debugging backend responses  

---

## 6. Deployment Platforms

### Vercel
Used for deploying the frontend.

#### Features:
- Fast deployment  
- Automatic builds from GitHub  
- Free SSL and global CDN  

---

### Render
Used for deploying the backend.

#### Features:
- Supports Flask applications  
- Easy environment variable management  
- Free hosting tier  

---

### Supabase Hosting
Used for database hosting.

#### Features:
- Cloud database access  
- Secure connection via environment variables  

---

## 7. Additional Libraries and Tools

- **dotenv** → Manage environment variables  
- **bcrypt / werkzeug.security** → Password hashing  
- **React Router DOM** → Navigation and routing  
- **Framer Motion (optional)** → Animations  
- **Multer / File handling (Flask equivalent)** → Image uploads  

---

## Conclusion
The combination of React, Flask, and Supabase provides a powerful full-stack architecture for EcoLearn. The integration of gamification, AR technologies, and cloud deployment ensures that the platform is interactive, scalable, and aligned with modern web development practices.