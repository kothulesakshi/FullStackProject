# FullStackProject

## Project Description
The Incident Tracker Mini App is a full-stack web application to log, browse, and manage production incidents. It supports creating incidents, viewing details, updating status, and searching/filtering with pagination.

## Setup Instructions
### Backend
1. Navigate to the backend folder:
2. Install dependencies:
3. Run the server:
4. The backend runs at `http://localhost:3000`.

### Frontend
1. Navigate to the frontend folder:
2. Install dependencies:
3. Start the app:
4. The frontend runs at `http://localhost:3000`.

## API Overview
- `POST /api/incidents` → Create incident  
- `GET /api/incidents` → List incidents (pagination, filtering, sorting)  
- `GET /api/incidents/:id` → Get incident details  
- `PATCH /api/incidents/:id` → Update incident  

## Design Decisions & Tradeoffs
- Used **Express** for backend simplicity.  
- Used **React** for frontend responsiveness.  
- Chose server‑side pagination for scalability.  

## Improvements
- Add authentication for secure access.  
- Deploy to cloud (Heroku/Vercel).  
- Add unit tests for APIs and components.
