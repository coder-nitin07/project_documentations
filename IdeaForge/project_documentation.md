## 📌 Project Documentation: IdeaForge

# 1. Project Title
IdeaForge – Collaborative Startup Pitch Playground


# 2. Objective
To provide a platform where users can share, evaluate, and improve startup ideas collaboratively.
Includes AI-powered scoring, community feedback, and voting to encourage creativity and innovation.




# 3. Core Features
    a. Idea Management
        - Users can create, update, and delete ideas.
        - Ideas can include title, description, tags, and optional media (images/videos).

    b. Voting & Feedback
        - Upvote/Downvote system for ideas.
        - Users can leave comments or suggestions on ideas.
        - Trending ideas based on votes.

    c. AI Scoring & Suggestions
        - AI evaluates ideas based on clarity, feasibility, and innovation.
        - Provides feedback or improvement suggestions.

    d. Workspace & Collaboration
        - Optional: create idea rooms / teams for collaborative brainstorming.
        - Share ideas with specific users or publicly.

    e. Authentication & Authorization
        - Signup/Login (JWT or OAuth).
        - Role-based access: Creator, Viewer, Admin (optional).


    

# 4. Validation
        - User: name (min 3 chars), email (valid), password (min 8 chars).
        - Idea: title (max 100 chars), description (max 500 chars), tags (max 5).
        - Voting: user can only vote once per idea.



# 5. Pagination & Filtering
        - Paginate ideas (default: 10 per page).
        - Filter by tags, votes, trending, date.



# 6. Sorting & Searching
        - Sort by votes, date created, AI score.
        - Search ideas by keyword or tag.

    

# 7. Error Handling
        - Standard JSON error response: 
                {
                    "success": false,
                    "message": "Error description",
                    "statusCode": 400
                }

            
        - Handle invalid input, unauthorized actions, duplicate votes, AI API errors.



# Tech Stack
    --> Backend
        - Node.js + Express → REST APIs
        - MongoDB (or PostgreSQL) → users, ideas, votes, comments
        - Prisma ORM (if PostgreSQL)
        - JWT → Authentication
        - OpenAI API → AI scoring & suggestions

    --> Frontend
        - React + Tailwind CSS → UI for dashboards, idea cards, comments
        - Framer Motion → animations for votes, AI feedback
        - Optional: Charts/graphs to show trending ideas

    --> Deployment
        - Frontend: Vercel
        - Backend: Render / Railway
        - Database: MongoDB Atlas or Supabase



    
# 9. High-Level Design (HLD)
    --> Architecture Overview
        - Frontend (React + Tailwind) → idea feed, voting, comments, AI feedback.
        - Backend (Express + Prisma/MongoDB) → CRUD APIs, voting logic, AI integration.
        - Database (MongoDB/Postgres) → store users, ideas, votes, comments.
        - AI Service → evaluates ideas, returns scores & suggestions.


    --> HLD Diagram (conceptual flow)
        [Frontend React App]
            ↕ (REST APIs)
        [Backend Express Server]
            ↔ [Database: Ideas, Users, Votes, Comments]
            ↔ [AI Service (OpenAI API)]



# 10. Low-Level Design (LLD)
    --> Database Schema (Core Models)
        a. User
            - id, name, email, passwordHash
            - createdAt, updatedAt

        b. Idea
            - id, title, description, tags, createdBy
            - votesCount, AI_score, createdAt, updatedAt

        c. Vote
            - id, userId, ideaId, voteType (up/down), createdAt

        d. Comment
            - id, userId, ideaId, content, createdAt

    
    --> API Endpoints (Sample)
        a. Auth
            - POST /auth/signup → register user
            - POST /auth/login → login, returns JWT

        b. Ideas
            - POST /ideas → create idea
            - GET /ideas/:id → fetch idea details
            - GET /ideas → list ideas (pagination, filter, sort)
            - PUT /ideas/:id → update idea
            - DELETE /ideas/:id → remove idea


        c. Voting & Comments
            - POST /ideas/:id/vote → cast vote
            - POST /ideas/:id/comment → add comment
            - GET /ideas/:id/comments → fetch all comments


        d. AI Integration
            - POST /ai/score → evaluate idea, return score & feedback






# 11. Final Checklist
✔ Clean, modular code with comments.
✔ Complete Swagger/Postman API docs.
✔ UI/UX polished with responsive idea feed, voting, AI feedback.
✔ Voting system, comments, AI scoring fully functional.
✔ Deployment live (backend + frontend).
✔ README with setup guide, screenshots, API docs.
✔ Simple HLD + LLD diagrams included.