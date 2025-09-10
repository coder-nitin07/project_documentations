## 📌 Project Documentation: MindCanvas

# 1. Project Title
MindCanvas – AI-Powered Collaborative Whiteboard & Idea Management Platform


# 2. Objective
To create a platform where users (students, teams, creators) can brainstorm, visualize, and manage ideas collaboratively on an infinite digital whiteboard. Integrated with AI to auto-generate ideas, summarize discussions, and suggest connections between thoughts.


# 3. Core Features

    a. 🔹 Whiteboard & Collaboration
        - Infinite whiteboard with drag & drop sticky notes, shapes, text, and images.
        - Real-time collaboration (multiple users editing simultaneously using WebSockets/Socket.IO).
        - Version history & undo/redo functionality.

    b. 🔹 AI Assistance
        - AI Idea Generator (users type a topic → AI suggests related ideas).
        - AI Auto-Summarizer (summarizes notes into concise points).
        - Smart Idea Clustering (AI groups similar sticky notes into themes).

    
    c. 🔹 Project & Workspace Management
        - Create Workspaces (e.g., for teams or classes).
        - Add members with different roles (Admin, Editor, Viewer).
        - Save boards → organize them into Projects/Folders.

    d. 🔹 Authentication & Authorization
        - Signup/Login (JWT or OAuth with Google).
        - Role-based access (Owner, Collaborator, Viewer).

    e. 🔹 Sharing & Export
        - Share board via unique link (public/private access control).
        - Export board as PDF/PNG/Markdown.

    
# 4. Validation
    - User: username (min 3 chars), email (valid format), password (min 8 chars).
    - Board: title (required), description (optional).
    - Notes/Shapes: content (max 200 chars), valid positioning (x, y coordinates).
    - AI Features: input text length limits (e.g., max 500 words for summarizer).


# 5. Pagination & Filtering
    - Boards/Projects: Paginate boards in dashboard (default: 10 per page).
    - Search/Filter: Search boards by title, filter by tags/date.



# 6. Sorting & Searching
    - Sort boards by last updated, created date, name.
    - Search notes inside a board (keyword search).



# 7. Error Handling
    - Standardized JSON error response format:
        {
            "success": false,
            "message": "Error description",
            "statusCode": 400
        }


    - Handle cases: invalid input, unauthorized access, board not found, AI service errors.



# 8. Tech Stack
    
    --> Backend
            - Node.js + Express (REST APIs)
            - PostgreSQL (with Prisma ORM) → for structured data (users, boards, notes).
            - Redis / Socket.IO → real-time updates & caching.
            - OpenAI API (or similar) → AI features.
            - JWT → Authentication.

    --> Frontend
            - React + Tailwind CSS → main UI.
            - Canvas/Whiteboard Library: Konva.js or Fabric.js (for drag/drop shapes).
            - Framer Motion → smooth animations.

    --> Deployment
            - Backend: Render / Railway
            - Frontend: Vercel
            - Database: Supabase (Postgres)
            - Real-time Server: Socket.IO on Railway/Render

        
# 9. High-Level Design (HLD)
    ---> Architecture Overview
            a. Frontend (React + Tailwind + Konva.js)
                - Renders whiteboard UI, sticky notes, shapes.
                - Connects via REST APIs + WebSocket (real-time).

            
            b. Backend (Node.js + Express + Prisma)
                - REST APIs for authentication, board management, note CRUD.
                - Socket.IO for real-time board collaboration.
                - Integrates with AI APIs (OpenAI/GPT).

            c. Database (PostgreSQL + Prisma ORM)
                - Stores Users, Boards, Notes, Workspaces, Roles.


            d. Cache / Real-time
                - Redis (optional) for session management & real-time performance.

            e. AI Integration
                - External API for Idea Generation, Summarization, Clustering.


            - HLD Diagram (conceptual flow)
                [Frontend React App] 
                    ↕ (REST / WebSocket)
                [Backend Express Server] 
                    ↔ [PostgreSQL DB]
                    ↔ [Redis Cache]
                    ↔ [AI Service (OpenAI API)]




# 10. Low-Level Design (LLD)
    --> Database Schema (Core Models)
            a. User
                - id (UUID, PK)
                - name, email, passwordHash
                - role (Admin, Editor, Viewer)
                - createdAt, updatedAt

            b. Workspace
                - id, title, description
                - ownerId (FK → User)
                - members (many-to-many with User)

            c. Board
                - id, title, description
                - workspaceId (FK → Workspace)
                - createdBy (FK → User)
                - createdAt, updatedAt


            d. Note
                - id, content, type (sticky, shape, text, image)
                - positionX, positionY
                - boardId (FK → Board)
                - createdBy (FK → User)


    --> API Endpoints (Sample)
            a. Auth
                - POST /auth/signup → register user
                - POST /auth/login → login, returns JWT

            b. Boards
                - POST /boards → create board
                - GET /boards/:id → fetch single board
                - GET /boards → list user boards (with pagination, filters)
                - PUT /boards/:id → update board details
                - DELETE /boards/:id → delete board

            c. Notes
                - POST /boards/:id/notes → add note
                - PUT /notes/:id → update note (content, position)
                - DELETE /notes/:id → remove note

            d. AI Features
                - POST /ai/ideas → generate ideas from topic
                - POST /ai/summarize → summarize board
                - POST /ai/cluster → group related notes


    --> Socket.IO Events
                - joinBoard → user joins a board room
                - noteAdded → new note synced in real-time
                - noteUpdated → update position/content of note
                - noteDeleted → remove note for all clients
                - boardUpdated → reflect title/metadata changes



# 11. Final Checklist
✔ Clean, modular code with comments.
✔ Complete Swagger/Postman API docs.
✔ Good UI/UX with drag-drop & real-time sync.
✔ AI features working (idea generation, summarization, clustering).
✔ Deployment live (backend + frontend).
✔ README with setup guide, screenshots, API docs.
✔ HLD + LLD diagrams included.


🔥 Now MindCanvas is documented at a professional + system design level.
This is already strong enough to stand out for Super 30.