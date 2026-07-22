# AI Mock Interviewer

AI Mock Interviewer is a full-stack practice platform that simulates a technical interview. A user signs in, selects a role and difficulty, uploads a PDF resume, and receives an interview tailored to that background. During the session they can answer by voice, typed text, or code. When the interview ends, the app produces a scored feedback report and saves the result in the user's history.

The goal is not simply to ask random questions. The application uses the selected role and extracted resume text as context so the interview can feel closer to a real screening conversation.

## What a user can do

- Create an account and sign in securely with email and password.
- Upload a PDF resume; the server extracts and saves its text.
- Choose from supported technical roles and a difficulty level.
- Start an AI-generated interview based on the role and resume.
- Hear the AI interviewer through generated speech when Murf is configured.
- Answer verbally, type an answer instead, or submit code for coding questions.
- Have recorded answers transcribed through AssemblyAI.
- Receive an overall score, five score categories, strengths, improvement areas, and a final assessment.
- Review, open, delete, or clear past interviews.

## How it works

```text
React client
  │
  ├─ Login / resume upload / interview screens
  │
  ▼
Express API + JWT authentication
  │
  ├─ MongoDB: users, resumes, interviews, answers, scores
  ├─ Gemini: question generation, follow-up questions, code review, feedback
  ├─ AssemblyAI: recorded-answer transcription
  └─ Murf: interviewer speech audio
```

### Interview flow

1. The user signs in. The server returns a JWT, which the client keeps in local storage and attaches to protected API calls.
2. The user uploads a PDF resume. The server reads the PDF text with `pdfjs-dist` and saves it against that user.
3. The user chooses a role, difficulty, and saved resume, then clicks **Start Interview**.
4. The server asks Gemini to generate role- and resume-specific questions. It adds an opening behavioural question, saves the new interview in MongoDB, and asks Gemini for the interviewer greeting.
5. The client shows one question at a time. Voice answers are transcribed before being treated like text answers. Coding answers are evaluated by Gemini.
6. Gemini generates the next follow-up/question from the conversation so far. At the end, it produces the structured feedback report.
7. MongoDB retains the interview, messages, code submissions, generated feedback, and score for the History and Feedback pages.

## Tech stack

| Area | Technology |
| --- | --- |
| Client | React 19, Vite, React Router, Axios, React Hot Toast |
| Server | Node.js, Express 5 |
| Database | MongoDB Atlas with Mongoose |
| Authentication | bcryptjs password hashing and JSON Web Tokens |
| AI | Google Gemini (`gemini-2.5-flash`) |
| Speech to text | AssemblyAI |
| Text to speech | Murf |
| File processing | Multer and PDF.js |
| Code editor | Monaco Editor |

## Project structure

```text
AI Mock Interviewer/
├── client/                 # React user interface
│   └── src/
│       ├── pages/          # Login, setup, interview, feedback, history
│       ├── components/     # Recorder, audio player, editor, navbar, score cards
│       ├── services/       # HTTP calls to the server
│       └── context/        # Authentication state
├── server/                 # Express API
│   └── src/
│       ├── controllers/    # Request validation and HTTP responses
│       ├── services/       # Interview, AI, speech, resume, and history logic
│       ├── models/         # User, Resume, and Interview MongoDB schemas
│       ├── routes/         # /api/auth, /api/resume, /api/interview, /api/history
│       ├── middleware/     # JWT auth, uploads, and error handling
│       └── config/         # MongoDB and Gemini configuration
└── README.md
```

## Requirements

- Node.js 20 or newer
- A MongoDB Atlas database
- A Google Gemini API key
- Optional but recommended: Murf and AssemblyAI API keys for the full voice experience

## Setup

### 1. Configure the server

Create or update `server/.env`. Keep this file private; it is already ignored by Git.

```env
PORT=5000
NODE_ENV=development
CLIENT_URL=http://localhost:5173

MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/ai-mock-interviewer?retryWrites=true&w=majority

JWT_SECRET=use-a-long-random-private-string
JWT_EXPIRES_IN=7d

GEMINI_API_KEY=your_gemini_key
MURF_API_KEY=your_murf_key
ASSEMBLYAI_API_KEY=your_assemblyai_key
```

For local MongoDB, `MONGODB_URI` can instead be:

```env
MONGODB_URI=mongodb://127.0.0.1:27017/ai-mock-interviewer
```

In MongoDB Atlas, allow your current IP address under **Network Access**. If your database password contains characters such as `@`, `:`, `/`, or `#`, URL-encode them in the URI.

### 2. Install dependencies

Open two terminals from the project root.

```powershell
cd server
npm.cmd install
```

```powershell
cd client
npm.cmd install
```

`npm.cmd` is useful on Windows if PowerShell blocks the `npm.ps1` script. On macOS/Linux, use `npm install`.

### 3. Run the application

Start the server:

```powershell
cd server
npm.cmd run dev
```

Start the client in the second terminal:

```powershell
cd client
npm.cmd run dev
```

Open the Vite URL printed in the terminal, usually `http://localhost:5173`.

### 4. Optional client API URL

The client uses `http://localhost:5000/api` by default. If the API runs somewhere else, create `client/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

## API overview

All routes below are prefixed with `/api`. Resume, interview, and history routes require `Authorization: Bearer <JWT>`.

| Area | Endpoints |
| --- | --- |
| Authentication | `POST /auth/register`, `POST /auth/login`, `GET /auth/me`, `POST /auth/logout` |
| Resume | `POST /resume/upload`, `GET /resume` |
| Interview | `POST /interview/start`, `GET /interview/:id`, `POST /interview/:id/answer`, `POST /interview/:id/answer-audio`, `POST /interview/:id/code`, `POST /interview/:id/end`, `POST /interview/transcribe` |
| History | `GET /history`, `GET /history/:id`, `DELETE /history/:id`, `DELETE /history/clear` |

## Important notes

- A resume must be a PDF and is limited to 10 MB.
- Answer audio is limited to 25 MB.
- Murf failure does not stop an interview: the UI can still show the interviewer text and accept typed answers.
- AssemblyAI is needed when using the voice-recording flow. Typed answers work without it.
- Gemini and MongoDB are required to start and complete an interview.
- API keys belong only in `server/.env`, never in React code or a public repository.

## Human product review

This is a genuinely useful interview-practice loop rather than a collection of disconnected AI demos. The sequence—resume, role selection, questions, answers, feedback, and history—makes sense to a user, and the typed fallback is a thoughtful choice because it keeps the product usable when a microphone or voice service is unavailable.

The strongest part is the practical combination of modes: behavioural discussion, voice interaction, and coding in one interview flow. Saving the complete interview and feedback gives users a reason to return and measure improvement instead of treating each session as disposable.

There are a few implementation details worth knowing as the product grows:

- The selected difficulty currently changes the number of questions. It is not yet included in the AI prompt as an explicit easy/medium/hard instruction.
- The interface labels the interviewer as "Natalie", but that is currently a fixed UI persona rather than a configurable interviewer profile.
- AI errors are intentionally shown as a friendly generic message. Keep the server console open during development to see the detailed Gemini, Murf, or AssemblyAI error.
- Browser-stored JWTs are convenient for this local project. For a production deployment, consider HTTP-only cookies, rate limiting, validation/sanitisation, monitoring, and a stronger security policy.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Login or sign-up shows “Something went wrong” | Ensure `MONGODB_URI` is present and valid, Atlas network access permits your IP, then restart the server. |
| Start Interview says the AI service is unavailable | Confirm `GEMINI_API_KEY` is valid and the server uses `gemini-2.5-flash`. Check the server terminal for the exact Gemini error. |
| Voice recording cannot be processed | Add a valid `ASSEMBLYAI_API_KEY`, grant browser microphone permission, and check the audio file is within the limit. |
| Interview has no spoken audio | Add/check `MURF_API_KEY`. The text-based interview can still continue. |
| Browser cannot reach the API | Start the server on port 5000 and make `CLIENT_URL` match the Vite URL (normally `http://localhost:5173`). |

## License

No license file is currently included. Add one before distributing or open-sourcing the project.
