# Pear Media — AI Prototype (MERN)

Web prototype that supports **two required workflows**:

- **Workflow A (Text)**: Text prompt → NLP tone/intent enhancement → **human approval** → image generation
- **Workflow B (Image)**: Image upload → vision analysis → variation generation

## Tech stack

- **Frontend**: React (JavaScript), Vite, Framer Motion, Axios
- **Backend**: Node.js, Express
- **Database**: MongoDB (Mongoose)
- **AI APIs**: OpenAI (text enhancement, vision analysis, image generation)

## Project structure

```
pearmedia-ai-prototype/
  frontend/
  backend/
```

## Run locally

### 1) Backend

1. Create a MongoDB database (local MongoDB or Atlas).
2. Create `backend/.env` (copy from `backend/.env.example`) and fill values:

- `MONGODB_URI=...`
- `OPENAI_API_KEY=...`
- `CLIENT_ORIGIN=http://localhost:5173`

3. Start backend:

```bash
cd backend
npm run dev
```

Backend health check: `GET http://localhost:8080/api/health`

### 2) Frontend

1. Create `frontend/.env` (copy from `frontend/.env.example`) if needed:

- `VITE_API_URL=http://localhost:8080`

2. Start frontend:

```bash
cd frontend
npm run dev
```

Open the app at the URL Vite prints (usually `http://localhost:5173`).

## API endpoints

- `POST /api/ai/text/enhance` `{ prompt }` → `{ enhancedPrompt }`
- `POST /api/ai/image/generate` `{ prompt, size? }` → `{ images: [dataUrl] }`
- `POST /api/ai/image/analyze` `{ imageBase64 }` → `{ analysis }`
- `POST /api/ai/image/variations` `{ imageBase64, count? }` → `{ analysis, images }`
- `GET /api/history?limit=20` → last runs stored in MongoDB

## Assignment requirement checklist

- **Text Input Workflow**
  - User text prompt input
  - NLP enhancement shown back to user
  - **Approval step** required before image generation
  - Enhanced/approved prompt used for image generation
- **Image Input Workflow**
  - User image upload
  - Vision analysis (objects, style, palette, caption)
  - Variation generation based on analysis
- **UI**
  - Tabbed two-workflow layout
  - Loading/progress feedback
  - Results panel for enhanced text + generated images
  - Modern animations (Framer Motion)
- **Backend**
  - Express API with secure API-key usage (keys stay in backend env)
  - MongoDB persistence for run history

## Deployment notes (Vercel + Render)

- **Frontend**: Deploy `frontend/` to Vercel.
  - Set `VITE_API_URL` to your backend URL (Render).
- **Backend**: Deploy `backend/` to Render.
  - Add env vars from `backend/.env.example`
  - Ensure MongoDB is reachable from Render (Atlas recommended)

