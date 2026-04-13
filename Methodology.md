# Methodology

## Introduction
The methodology of EcoLearn defines the systematic approach used to design, develop, and implement the gamified environmental learning platform. It outlines the workflow of the system, the interaction between components, and the step-by-step process followed by users and administrators.

The methodology focuses on transforming traditional learning into an interactive, action-based, and reward-driven system using gamification and real-world engagement.

---

## System Development Approach
EcoLearn follows a **modular and iterative development approach**, where the system is divided into independent components such as authentication, learning modules, quizzes, challenges, leaderboard, and admin control.

Each module is developed, tested, and integrated progressively to ensure reliability and scalability.

---

## Overall Workflow
The system follows a structured workflow from user onboarding to reward generation:

1. User Registration and Login  
2. Access to Learning Modules  
3. Quiz Attempt and Evaluation  
4. Eco-Challenge Participation  
5. Submission of Proof  
6. Teacher Verification  
7. Eco-Points Allocation  
8. Leaderboard Update  
9. Badge and Reward System  

---

## Step-by-Step Methodology

### 1. User Authentication
Users begin by registering on the platform and logging in.

#### Process:
- User enters credentials (email and password)
- Backend validates user using Flask APIs
- Password is verified using hashing
- JWT token is generated for secure session management

#### Outcome:
- Secure access to platform features
- Role-based access (Student / Teacher)

---

### 2. Learning Module Access
After login, users can access structured environmental learning modules.

#### Process:
- Frontend fetches modules via API
- Modules are displayed with title, difficulty, and description
- Users select a module to begin learning

#### Outcome:
- Conceptual understanding of environmental topics

---

### 3. Quiz-Based Reinforcement
Each module includes a quiz to test user understanding.

#### Process:
- Questions are fetched from the database
- User selects answers and submits quiz
- Backend evaluates responses
- Score is calculated based on correct answers

#### Outcome:
- Reinforcement of learning
- Initial eco-points may be awarded

---

### 4. Eco-Challenge Participation
Users are encouraged to perform real-world sustainability activities.

#### Examples:
- Planting a tree  
- Reducing plastic usage  
- Saving water  
- Participating in clean-up drives  

#### Process:
- User selects a challenge
- Performs the activity in real life

#### Outcome:
- Practical implementation of learned concepts

---

### 5. Submission of Proof
Users must submit proof of completed challenges.

#### Process:
- User uploads image or description
- Frontend sends data via API
- Backend stores submission in database

#### Outcome:
- Recorded evidence of environmental action

---

### 6. Teacher Verification System
Teachers (admins) review submitted challenges.

#### Process:
- Admin accesses submissions dashboard
- Reviews proof uploaded by students
- Approves or rejects submission

#### Outcome:
- Ensures authenticity of activities
- Maintains system credibility

---

### 7. Eco-Points Allocation
Points are awarded based on approved activities.

#### Process:
- Backend updates user eco_points
- Points are added only after approval

#### Outcome:
- Motivation through rewards
- Progress tracking

---

### 8. Leaderboard Generation
The system ranks users based on eco-points.

#### Process:
- Backend sorts users by eco_points
- Leaderboard is dynamically updated
- Frontend displays rankings

#### Outcome:
- Competitive learning environment
- Increased engagement

---

### 9. Badge and Reward System
Users receive badges based on achievements.

#### Process:
- System checks eco_points thresholds
- Assigns badges automatically
- Displays achievements on profile

#### Outcome:
- Recognition of user efforts
- Long-term engagement

---

### 10. AR-Based Learning (Scan & Learn)
EcoLearn includes an AR feature for interactive learning.

#### Process:
- User opens AR scan page
- Camera detects markers or objects
- Environmental information is displayed

#### Outcome:
- Enhanced experiential learning
- Real-world context integration

---

## Data Flow Methodology

The system follows a structured data flow:

1. User interacts with frontend  
2. Frontend sends API request  
3. Backend processes request  
4. Database stores/retrieves data  
5. Backend sends response  
6. Frontend updates UI  

This ensures smooth communication and real-time updates.

---

## Algorithmic Flow

### Leaderboard Algorithm:
1. Retrieve all users with role = student  
2. Sort users by eco_points in descending order  
3. Assign rank based on sorted order  
4. Return ranked list  

---

### Challenge Approval Algorithm:
1. Fetch submission data  
2. Admin reviews submission  
3. If approved:
   - Update status = Approved  
   - Add eco_points  
4. Else:
   - Update status = Rejected  

---

## System Design Principles

- **Modularity** → Each feature is independent  
- **Scalability** → Can support more users and modules  
- **Security** → JWT authentication and role-based access  
- **Usability** → Simple and intuitive UI  
- **Reliability** → Verified actions ensure trust  

---

## Conclusion of Methodology
The methodology of EcoLearn effectively combines learning, real-world action, and gamification into a structured workflow. By integrating user interaction, backend processing, and reward mechanisms, the system ensures an engaging and impactful environmental learning experience.