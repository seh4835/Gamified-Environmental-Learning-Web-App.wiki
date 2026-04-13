# Challenges Faced

## Introduction
During the development of EcoLearn, several technical and design challenges were encountered across frontend, backend, database integration, and feature implementation. These challenges were critical learning experiences and contributed to improving both the system design and development skills.

---

## 1. Debugging and Error Handling

### Issue:
One of the major challenges faced during development was debugging complex errors across the full-stack system. Errors frequently occurred during API integration, database connections, and authentication flows.

### Examples:
- Flask application errors such as `NoneType has no attribute app_context`
- Database connection issues with Supabase
- API request failures (CORS errors, 401 Unauthorized)
- Incorrect routing and endpoint mismatches

### Solution:
- Used systematic debugging techniques (print statements, logs)
- Tested APIs using Postman before frontend integration
- Fixed environment variable configurations
- Ensured proper application structure and function returns

### Outcome:
✔ Improved understanding of debugging workflows  
✔ Better handling of backend and API errors  

---

## 2. AR Feature Implementation

### Issue:
Implementing the AR-based “Scan & Learn” feature was one of the most challenging parts of the project. Since AR is not natively supported by standard web technologies, integrating it into a React-based application required additional tools and experimentation.

### Challenges:
- Difficulty in accessing camera permissions in browsers  
- AR not working on localhost due to HTTPS requirement  
- Compatibility issues across devices  
- Limited documentation for AR.js integration  

### Solution:
- Used A-Frame and AR.js for browser-based AR  
- Created a separate AR page (`scan.html`) in the public folder  
- Ensured deployment over HTTPS for camera access  
- Tested AR functionality on mobile devices  

### Outcome:
✔ Successfully integrated AR feature  
✔ Gained experience in emerging web technologies  

---

## 3. UI/UX Design Challenges

### Issue:
Designing a clean, gamified, and responsive user interface was challenging, especially when balancing aesthetics with usability.

### Challenges:
- Maintaining consistent design across multiple pages  
- Aligning components (cards, buttons, layouts)  
- Creating a gamified look without clutter  
- Ensuring responsiveness across devices  

### Solution:
- Used Tailwind CSS for consistent styling  
- Followed a predefined color scheme (green, white, grey)  
- Applied reusable component design  
- Iteratively improved UI based on testing  

### Outcome:
✔ Clean and modern UI achieved  
✔ Improved frontend design skills  

---

## 4. Backend Integration Challenges

### Issue:
Integrating frontend with backend APIs required careful handling of routes, data formats, and authentication.

### Challenges:
- API endpoint mismatches  
- Data not rendering correctly in frontend  
- Handling asynchronous requests  
- Managing state updates after API calls  

### Solution:
- Standardized API routes  
- Used Axios interceptors for consistent requests  
- Implemented proper error handling  
- Tested endpoints independently  

### Outcome:
✔ Smooth frontend-backend communication  
✔ Better understanding of REST APIs  

---

## 5. Authentication and JWT Handling

### Issue:
Implementing secure authentication using JWT tokens was complex.

### Challenges:
- Token not being sent correctly in requests  
- Protected routes failing  
- Role-based access not working properly  

### Solution:
- Implemented Axios interceptors for token attachment  
- Verified JWT configuration in Flask  
- Structured user roles properly (student/teacher)  

### Outcome:
✔ Secure authentication system  
✔ Role-based access successfully implemented  

---

## 6. Database and Supabase Integration

### Issue:
Switching from SQLite to Supabase PostgreSQL caused multiple issues.

### Challenges:
- Incorrect database connection string  
- SSL configuration errors  
- Table migration issues  
- Data inconsistency  

### Solution:
- Corrected database URI format  
- Added `sslmode=require`  
- Verified tables and data manually  
- Used SQLAlchemy ORM properly  

### Outcome:
✔ Stable cloud database integration  
✔ Improved database handling knowledge  

---

## 7. Leaderboard and Data Synchronization

### Issue:
Ensuring real-time updates in leaderboard and user data was challenging.

### Challenges:
- Leaderboard not updating after submission  
- Incorrect ranking logic  
- Role-based filtering issues  

### Solution:
- Fixed sorting logic using `order_by(desc())`  
- Ensured eco_points updated correctly  
- Removed unnecessary authentication restrictions  

### Outcome:
✔ Accurate and dynamic leaderboard system  

---

## 8. File Upload Handling

### Issue:
Managing file uploads for challenge submissions was complex.

### Challenges:
- Handling multipart form data  
- Saving file paths correctly  
- Validating file types and sizes  

### Solution:
- Used Flask file handling  
- Configured upload folder and size limits  
- Stored file paths in database  

### Outcome:
✔ Functional proof submission system  

---

## 9. Deployment Challenges

### Issue:
Deploying the project from localhost to a live environment introduced new issues.

### Challenges:
- Environment variables not loading  
- Backend not connecting to database  
- CORS issues between frontend and backend  
- Updating API URLs for production  

### Solution:
- Used Render for backend and Vercel for frontend  
- Configured environment variables properly  
- Enabled CORS in Flask  
- Updated API base URL  

### Outcome:
✔ Successfully deployed full-stack application  

---

## 10. Time and Complexity Management

### Issue:
Managing multiple technologies (React, Flask, Supabase, AR) simultaneously was challenging.

### Challenges:
- Handling both frontend and backend development  
- Debugging across multiple layers  
- Maintaining project consistency  

### Solution:
- Followed modular development approach  
- Worked step-by-step on each feature  
- Prioritized core functionalities  

### Outcome:
✔ Completed project successfully  
✔ Improved full-stack development skills  

---

## Conclusion of Challenges
The challenges faced during the development of EcoLearn provided valuable insights into full-stack development, debugging, system design, and emerging technologies like AR. Overcoming these challenges helped in building a robust, scalable, and user-friendly platform while significantly enhancing technical problem-solving skills.