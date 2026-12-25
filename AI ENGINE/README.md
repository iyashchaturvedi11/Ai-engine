# AI Engine

AI Engine is an AI-assisted dynamic form platform built with React, Vite, Node.js, Express, and MongoDB. It supports schema-driven forms, natural-language extraction, user review of AI suggestions, form submissions, response management, PDF output, and an AI assistant named NOVA.

## Features

- Authentication and protected application routes
- Dynamic form creation and editing
- Template-based form building
- Magic Input for extracting values from natural language
- Human review and correction of extracted values
- Public form rendering and submissions
- Response, dashboard, and activity views
- Floating and full-page NOVA assistant interfaces
- Persistent assistant conversations
- Blank-form and completed-submission PDF generation
- Light, dark, and system theme support

Some SaaS modules described in the product documentation are planned rather than complete. The [implementation status](docs/ROADMAP_AND_STATUS.md) distinguishes verified features from foundations and roadmap items.

## Technology Stack

| Area | Technology |
|---|---|
| Frontend | React 19, Vite, React Router |
| Form management | React Hook Form |
| State | Zustand |
| Styling | CSS |
| Backend | Node.js, Express 5 |
| Database | MongoDB with Mongoose |
| Validation | Zod |
| Authentication | JWT and bcryptjs |
| AI | Google Gemini and configurable LLM providers |
| PDF | jsPDF |
| Markdown | React Markdown and remark-gfm |

## Repository Layout

```text
AI ENGINE/
├── Front-end/
│   └── forma-ai/       React and Vite application
├── backend/            Express API and MongoDB models
├── docs/               Architecture and product documentation
├── PROJECT.md          Master product blueprint
└── README.md           Project overview
```

## Prerequisites

- Node.js 20 or newer
- npm
- A MongoDB database
- A Google Gemini API key for AI features

## Backend Setup

Open a terminal in the project root:

```powershell
cd backend
npm install
Copy-Item .env.example .env
```

Configure `backend/.env`:

```dotenv
PORT=5000
MONGO_URI=mongodb+srv://USERNAME:PASSWORD@YOUR-CLUSTER.mongodb.net/formaai
JWT_SECRET=replace_with_a_long_random_string
GOOGLE_API_KEY=your_google_api_key
LLM_PROVIDER=gemini
LLM_MODEL=gemini-3.5-flash-lite
LLM_FALLBACK_MODEL=gemini-3.8-flash
TIMEOUT_MS=20000
```

Keep real secrets in `.env`. Never commit API keys or database credentials.

Start the API:

```powershell
npm run dev
```

The backend is available at `http://localhost:5000`. Its health endpoint is `http://localhost:5000/api/health`.

To seed form data:

```powershell
npm run seed
```

Review `backend/scripts/seedForms.js` and confirm the target database before seeding, especially against existing data.

## Frontend Setup

Open a second terminal:

```powershell
cd Front-end\forma-ai
npm install
npm run dev
```

Vite normally serves the application at `http://localhost:5173`.

The frontend uses `http://localhost:5000/api` by default. To use another API URL, create `Front-end/forma-ai/.env.local`:

```dotenv
VITE_API_URL=http://localhost:5000/api
```

## Available Scripts

### Frontend

Run from `Front-end/forma-ai`:

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build |

### Backend

Run from `backend`:

| Command | Purpose |
|---|---|
| `npm run dev` | Start with nodemon |
| `npm start` | Start the server |
| `npm run seed` | Seed form definitions |

The backend package does not currently define an automated test suite.

## API Overview

The Express server exposes routes under `/api`:

| Route group | Purpose |
|---|---|
| `/api/auth` | Registration, login, and authentication |
| `/api/forms` | Form management |
| `/api/user-forms` | User form operations |
| `/api/public` | Public form access |
| `/api/submissions` | Submission operations |
| `/api/activities` | Activity history |
| `/api/extract` | Natural-language value extraction |
| `/api/conversations` | NOVA conversation history |
| `/api/ai` | AI assistant endpoints |
| `/api/build-by-magic` | AI-assisted form generation |

## Development Guidelines

- Keep database and provider credentials on the backend.
- Validate AI-generated schemas and extracted values before persistence or publication.
- Require human review for AI-suggested forms and values.
- Apply authorization checks to every private form, submission, and conversation.
- Keep planned SaaS capabilities clearly separated from verified behavior.
- Run frontend lint and build checks after changes.
- Review sensitive data handling before sending context to an AI provider.

## Documentation

- [Master project blueprint](PROJECT.md)
- [Project overview](docs/PROJECT_OVERVIEW.md)
- [Product and application architecture](docs/PRODUCT_ARCHITECTURE.md)
- [Design system](docs/DESIGN_SYSTEM.md)
- [NOVA assistant architecture](docs/AI_ASSISTANT.md)
- [Data model](docs/DATA_MODEL.md)
- [Security and operations](docs/SECURITY_AND_OPERATIONS.md)
- [Roadmap and implementation status](docs/ROADMAP_AND_STATUS.md)
