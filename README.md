# Phishing Mail Detector

Upload an `.eml` file to review why an email might be suspicious. The app shows a risk estimate, the model's reasoning and specific red flags. Sign in to revisit a report without sending the message to the model again.

[Open the app](https://phishingmailai.onrender.com) · [API documentation](https://phishingmailai.onrender.com/api/docs) · [Analysis controller](apps/backend/src/controllers/analyze-mail.controller.ts)

> Use synthetic messages for demos. The server writes uploads to disk and sends message content to OpenAI. A low score does not establish that a message is safe.

## Architecture

```mermaid
flowchart TD
    UI["React client"] -->|"Upload .eml"| Gate["Express: session and usage checks"]
    Gate -->|"Multer writes file"| Disk[("Local uploads")]
    Gate -->|"File path"| API["Analysis controller"]
    Disk -->|"Read and parse"| API
    API -->|"Validated fields"| Model["OpenAI GPT-4o mini"]
    Model -->|"JSON assessment"| API
    API -->|"Save report"| DB[("MongoDB")]
    API -->|"After save"| Result["React report view"]
```

1. **Access and upload.** Stytch handles sign-in. The [analysis route](apps/backend/src/routes/analyze-mail.ts) checks the user's session and usage allowance before Multer saves the uploaded file.
2. **Parsing and inference.** MailParser extracts the subject, sender, recipient, plain text and HTML. The [schema](apps/backend/src/schemas/mail.schema.ts) requires all five fields as strings. The controller rejects messages without an HTML body before calling GPT-4o mini.
3. **Report history.** Express saves the subject, sender, recipient, estimated phishing probability, reasons and red flags in the user's MongoDB record. The uploaded file is separate from this history. Deleting a report removes the history entry.

## Run locally

Use Node.js 22, pnpm 10.5.0, MongoDB, a Stytch project and an OpenAI API key.

```sh
git clone https://github.com/joseAcevesG/phishingMailAI.git
cd phishingMailAI
pnpm install
cp apps/backend/example.env apps/backend/.env
```

Fill in `apps/backend/.env` using the [environment schema](apps/backend/src/schemas/env.schema.ts). Keep the file out of version control.

| Variables | Local configuration |
| --- | --- |
| `PORT`, `FREE_TRIAL_LIMIT` | Set to `3000` and `3` respectively. Do not leave the template values blank. |
| `DB_URL` | MongoDB connection string for your development database |
| `STYTCH_PROJECT_ID`, `STYTCH_SECRET` | Credentials for your Stytch project |
| `OPENAI_API_KEY` | Server-side key for trial requests |
| `SECRET_KEY`, `SALT`, `TOKEN_KEY` | Separate locally generated values for the application |

Run `pnpm run dev` and open the URL printed by Vite. Its [development proxy](apps/frontend/vite.config.ts) forwards `/api` to `http://localhost:3000`. Express serves the [local API docs](http://localhost:3000/api/docs) and, in production, the built React app.

## API and tests

All paths below require a signed-in user.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/analyze-mail/validate` | Submit a multipart form with an `emlFile` field |
| `GET` | `/api/analyze-mail` | List past reports |
| `GET` | `/api/analyze-mail/:id` | View a saved report |
| `DELETE` | `/api/analyze-mail/:id` | Remove a report from history |

```sh
pnpm run test            # Vitest suites
pnpm run test:coverage   # Frontend and backend coverage
pnpm run test:e2e        # Playwright browser tests
pnpm run check:detailed  # Biome checks without edits
pnpm run build           # Build the frontend and backend
pnpm run start           # Serve the production build
```

[Backend integration tests](apps/backend/tests/integration/api) · [Report UI](apps/frontend/src/pages/Analyze) · [All workspace scripts](package.json)
