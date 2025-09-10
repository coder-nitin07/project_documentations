## 📘 Project Documentation – SkillTree (RPG Learning Platform)


# 1. Project Overview
SkillTree is a gamified learning platform where users progress through skills like leveling up in an RPG (Role-Playing Game).

Instead of plain lists or courses, learning is represented as a tree of interconnected skills. Completing challenges gives XP, badges, and unlocks new skill branches.

This approach makes learning fun, visual, and rewarding.



#  2. Key Features

    --> 🎯 Core Features
        - User Authentication – signup/login with JWT.
        - Skill Tree Visualization – interactive graph of skills using React Flow / D3.js.
        - XP & Leveling System – complete challenges → earn XP → unlock next skills.
        - Badges & Achievements – reward users for milestones.
        - Leaderboard – compare progress with others.
        - Progress Dashboard – charts showing growth over time.

    ⚡ Advanced Features (Optional, for “Super 30” edge)
        - AI Challenge Generator – generate quiz/challenges using OpenAI.
        - Real-Time Leaderboard – live updates via Socket.io.
        - Team Mode – groups can compete together.
        - Daily/Weekly Challenges – keeps engagement high.



# 3. Tech Stack
    --> Frontend
        - React.js – component-based UI.
        - TailwindCSS – styling.
        - React Flow / D3.js – for skill tree visualization.
        - Framer Motion – animations.


    --> Backend
        - Node.js + Express.js – REST API backend.
        - MongoDB (with Mongoose/Prisma) – database for users, skills, challenges.
        - JWT Authentication – secure login.
        - Socket.io (optional) – live leaderboard & multiplayer.


    --> Additional Libraries
        - Chart.js / Recharts – progress charts.
        - Cloudinary (optional) – profile avatars, skill icons.
        - OpenAI API (optional) – AI-powered challenge suggestions.




# 4. System Design
    --> 📂 Database Models (MongoDB)
        a. User
            - id, name, email, password
            - XP, level
            - badges[], completedSkills[]

        b. Skill
            - id, name, description
            - prerequisites[] (for tree structure)
            - XP required

        c. Challenge
            - id, skillId, type (quiz/coding task/etc.)
            - points, timeLimit

        d. Leaderboard
            - userId, totalXP


    -->  High-Level Flow
            - User signs up & selects skills to learn.
            - Backend fetches skill tree (with locked/unlocked nodes).
            - Completing a challenge → updates XP + unlocks next node.
            - Progress is reflected in dashboard + leaderboard.


    


# 5. Project Timeline (50 Days Plan)
    🔹 Week 1–2: Setup & Core Auth
         - Setup project structure (frontend + backend).
         - Implement authentication (JWT, bcrypt).
         - Build basic UI with React + Tailwind.

    🔹 Week 3–4: Skill Tree & Challenges
         - Create Skill model & APIs.
         - Render SkillTree graph on frontend.
         - Implement challenge system (MCQ/quiz).
         - Add XP & unlock logic.

    🔹 Week 5–6: Gamification & Dashboard
         - Build badges & achievements.
         - Add leaderboard.
         - Create progress dashboard with charts.
         - Polish UI (animations, responsive design).

    🔹 Week 7: Advanced Features (Optional)
         - AI-generated challenges (OpenAI).
         - Real-time leaderboard (Socket.io).
         - Team competitions.

    🔹 Week 8: Testing & Documentation
         - Write API documentation.
         - Prepare final presentation/demo.



        
# 6. Future Enhancements
        - Mobile app version (React Native).
        - SkillTree marketplace (users can upload their own skill maps).
        - Integration with GitHub/LeetCode APIs to auto-track coding progress.

    



# 7. Why This Project Stands Out
        - Unique Concept: Gamified learning with RPG mechanics (not common among student projects).
        - Visual Demo Impact: Interactive skill tree = instant “wow” factor.
        - Resume Edge: Covers full-stack, real-time systems, gamification, and optional AI integration.
        - Scalability: Can evolve into a real-world product.