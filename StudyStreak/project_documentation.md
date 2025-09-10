# 📌 Project Documentation: StudyStreak


# 1. Project Title
StudyStreak – Gamified Learning & Productivity Tracker


# 2. Objective
To help users build consistent study habits by tracking daily learning/study activity and rewarding them with gamification elements like streaks, XP points, badges, and leaderboards.



# 3. Core Features
    a. User Progress Tracking
        - Log daily study sessions (subject/topic, duration).
        - Automatically calculate streaks (consecutive study days).
        - Track XP points based on duration, consistency, or difficulty.

    b. Gamification & Motivation
        - Badges for milestones (e.g., 7-day streak, 30-day streak, XP milestones).
        - Leaderboards to compare with friends/community.
        - Visual progress charts (weekly/monthly statistics).


    c. Notifications & Reminders
        - Daily reminders to log study sessions.
        - Notifications when streak is broken or milestone achieved.



    d. Analytics & Insights
        - Weekly/monthly study summaries.
        - Suggestions to improve consistency or topics for focus.



    e. Authentication & Authorization
        - Signup/Login (JWT or OAuth with Google).
        - Private vs public profile options (optional).




# 4. Validation
        - User: username (min 3 chars), email (valid), password (min 8 chars).
        - Study Session: topic name (max 100 chars), duration (numeric >0), optional notes.
        - Gamification: valid XP values, badge thresholds.



# 5. Pagination & Filtering
        - Paginate study logs (default: 10 per page).
        - Filter by date, subject/topic.



# 6. Sorting & Searching
        - Sort study logs by date, duration, XP points.
        - Search study logs by topic keyword.





# 7. Error Handling
        - Standardized JSON error response:
                {
                    "success": false,
                    "message": "Error description",
                    "statusCode": 400
                }


        - Handle invalid input, unauthorized access, streak calculation errors, leaderboard fetch errors.



# 8. Tech Stack
    --> Backend
        - Node.js + Express → REST APIs
        - PostgreSQL + Prisma ORM → users, study logs, streaks, badges, leaderboards
        - JWT → Authentication
        - Cron Jobs → daily streak calculations, XP updates
        - Redis (optional) → caching leaderboards


    --> Frontend
        - React + Tailwind CSS → responsive dashboard
        - Charts: Recharts / Chart.js → visualizing streaks & progress
        - Framer Motion → animations for streaks, badges

    --> Deployment
        - Frontend: Vercel
        - Backend: Render / Railway
        - Database: Supabase (PostgreSQL)





# 9. High-Level Design (HLD)
    --> Architecture Overview
        - Frontend (React + Tailwind) → logs study sessions, displays charts, streaks, badges.
        - Backend (Express + Prisma) → CRUD APIs, gamification logic, leaderboard calculations, cron jobs.
        - Database (PostgreSQL + Prisma) → Users, StudyLogs, Badges, Leaderboards.
        - Cron Jobs → update streaks and XP daily.

    

    --> HLD Diagram (conceptual flow)
            [Frontend React App] 
                ↕ (REST APIs)
            [Backend Express Server] 
                ↔ [PostgreSQL DB]
                ↔ [Redis Cache (optional)]
                ↔ [Cron Jobs for streak & XP updates]



# 10. Low-Level Design (LLD)
    --> Database Schema (Core Models)
        a. User
            - id (UUID, PK)
            - name, email, passwordHash
            - createdAt, updatedAt


        b. StudyLog
            - id, userId (FK → User)
            - topic, duration, date, notes
            - XP points earned

        c. Badge
            - id, userId, badgeType, earnedAt
            - milestone criteria


        d. Leaderboard
            - userId, totalXP, currentStreak
            - updated daily via cron job


    

    --> API Endpoints (Sample)
        a. Auth
            - POST /auth/signup → register user
            - POST /auth/login → login, returns JWT

        b. Study Logs
            - POST /studylogs → add new session
            - GET /studylogs/:id → fetch single log
            - GET /studylogs → list user logs (pagination, filters)
            - PUT /studylogs/:id → update session
            - DELETE /studylogs/:id → delete session


        c. Gamification & Leaderboards
            - GET /leaderboard → top users
            - GET /badges → user badges
            - GET /progress → weekly/monthly charts

        d. Cron Jobs / Scheduled Tasks
            - Daily XP update → calculate XP for all users.
            - Streak reset → if a user missed a day.
            - Leaderboard update → recalculate top users.




# 11. Final Checklist
✔ Clean, modular code with comments.
✔ Complete Swagger/Postman API docs.
✔ UI/UX with responsive dashboards, progress charts, streak animations.
✔ Leaderboards, badges, XP system working.
✔ Cron jobs for streak & XP updates.
✔ Deployment live (backend + frontend).
✔ README with setup guide, screenshots, API docs.
✔ HLD + LLD diagrams included.