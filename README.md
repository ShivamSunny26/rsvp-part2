# Events & RSVP Application

A web application for discovering events, viewing event details and recording an RSVP response. The project uses Next.js and Supabase to explore a full-stack event workflow.

## Features

- Browse available events.
- View an individual event and its details.
- Submit an RSVP response: Yes, No or Maybe.
- Persist event and RSVP data in a PostgreSQL database managed through Supabase.
- Responsive interface styled with Tailwind CSS.

## Technology

- **Application:** Next.js 14 (App Router)
- **Backend services:** Supabase
- **Database:** PostgreSQL
- **Styling:** Tailwind CSS
- **Deployment target:** Vercel

## Data model

The documented data model contains three main entities:

| Entity | Purpose |
|---|---|
| Users | User identity and profile information |
| Events | Event title, description, date, city and creator |
| RSVPs | User-to-event response and RSVP status |

Relationship overview:

```mermaid
erDiagram
    USERS ||--o{ EVENTS : creates
    USERS ||--o{ RSVPS : submits
    EVENTS ||--o{ RSVPS : receives
    USERS {
        uuid id PK
        text name
        text email
    }
    EVENTS {
        uuid id PK
        text title
        date date
        uuid created_by FK
    }
    RSVPS {
        uuid id PK
        uuid user_id FK
        uuid event_id FK
        text status
    }
```

## Getting started

### Prerequisites

- Node.js compatible with the installed Next.js version
- npm
- A Supabase project with the required tables and access policies configured

### Install dependencies

```bash
git clone https://github.com/ShivamSunny26/rsvp-part2.git
cd rsvp-part2
npm install
```

### Configure environment variables

Create `.env.local` in the project root and configure the Supabase project credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Use a publishable/anon key only with appropriate Row Level Security policies. Never expose a Supabase service-role key in browser code or commit real credentials.

### Run locally

```bash
npm run dev
```

Open http://localhost:3000.

## Project structure

The application uses the Next.js App Router. Event listing and detail routes live under `app/`; shared Supabase client configuration lives under `lib/`. Refer to the current source tree for exact route and component names.

## Development status

This is a learning/portfolio project. Verify the current database policies, authentication flow, validation and deployment configuration before using it with real users. No production demo URL is listed here because a working public application endpoint has not been verified.

## Author

**Shivam Kumar** · [GitHub](https://github.com/ShivamSunny26)
