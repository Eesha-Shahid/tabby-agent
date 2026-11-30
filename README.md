<p align="center">
  <img src="docs/images/banner.svg" alt="Tabby Agent: build AI browser-automation workflows visually" width="100%">
</p>

# Tabby Agent

A visual, collaborative builder for AI browser-automation workflows. Drag nodes onto a canvas, connect them, and hit **Run**. Each step drives a real cloud browser with natural-language instructions, passes its results to the next step, and streams live progress back to the canvas.

## Features

- **Visual workflow editor**: a node-based canvas built on React Flow, with a toolbar of node types and an inspector for editing each node's fields.
- **Real-time collaboration**: workflows sync live between everyone in the same organization through Liveblocks.
- **AI browser automation**: steps run in a [Browserbase](https://www.browserbase.com) cloud browser via [Stagehand](https://github.com/browserbase/stagehand). One browser session is shared across the whole run.
- **Data passing between steps**: reference any upstream node's output in a field with `{{ nodeId.path }}`, e.g. `{{ <extractNodeId>.extraction }}` or `{{ <observeNodeId>.matches[0].selector }}`.
- **Background execution**: runs execute as [Trigger.dev](https://trigger.dev) tasks with live per-step status (pending → running → done/failed), durations, outputs and errors, plus run cancellation.
- **Session replay**: watch a recording of the browser session after a run (Pro plan).
- **Organizations and billing**: Clerk handles sign-in, organizations, and org-level plans. The Agent node and session replays require the Pro plan.
- **Error monitoring**: Sentry is wired into both the Next.js app and the Trigger.dev runtime.

## Screenshots

<!--
  Take these from your running app and save them in docs/screenshots/,
  then remove the comment markers around the image lines below.

  editor.png    The workflow editor with a few connected nodes, the toolbar open on the right.
  inspector.png A node selected, with the Editor tab showing its fields.
  run.png       A run in progress: steps spinning or checked on the canvas, logs panel open.
  replay.png    The session replay playing after a run (Pro).

<p align="center">
  <img src="docs/screenshots/editor.png" alt="Workflow editor" width="100%">
</p>

| Editing a node | A live run |
| --- | --- |
| <img src="docs/screenshots/inspector.png" alt="Node inspector"> | <img src="docs/screenshots/run.png" alt="Live run with step status"> |

<p align="center">
  <img src="docs/screenshots/replay.png" alt="Browser session replay" width="80%">
</p>
-->

### Example workflow

<p align="center">
  <img src="docs/images/example-workflow.svg" alt="Example workflow: Start, Open URL, Extract, Send Email" width="100%">
</p>

## Node types

| Node           | Kind           | What it does                                                                | Outputs                                                    |
| -------------- | -------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **Start**      | Trigger        | Entry point of the workflow. Each workflow has exactly one.                 | —                                                          |
| **Open URL**   | Action         | Navigates the browser to a URL.                                             | `url`, `title`                                             |
| **Act**        | Action         | Performs an action described in plain English ("Click the sign in button"). | `success`, `message`, `url`                                |
| **Extract**    | Action         | Pulls data from the page ("Extract the product price").                     | `extraction`                                               |
| **Observe**    | Action         | Finds elements on the page ("Find the sign in button").                     | `matches`, `matches[0].selector`, `matches[0].description` |
| **Agent**      | Action _(Pro)_ | Runs a multi-step autonomous task ("Search for the stock price of NVDA").   | `success`, `message`, `completed`                          |
| **Send Email** | Action         | Sends an email through Resend.                                              | `id`                                                       |

Only nodes connected by edges are run, in dependency (topological) order. Before a run starts, the graph is validated:

<p align="center">
  <img src="docs/images/run-validation.svg" alt="Checks before a run: one Start trigger, at least one edge, no cycles" width="100%">
</p>

## Architecture

<p align="center">
  <img src="docs/images/architecture.svg" alt="Architecture: Next.js app, Trigger.dev, Neon, Liveblocks, Clerk, Browserbase, Resend" width="100%">
</p>

## Tech stack

| Area               | Tools                                                                                    |
| ------------------ | ---------------------------------------------------------------------------------------- |
| Framework          | Next.js 16 (App Router, Turbopack), React 19, TypeScript                                 |
| UI                 | Tailwind CSS 4, shadcn/ui, Radix / Base UI, lucide-react, React Flow (`@xyflow/react`)   |
| Auth and billing   | Clerk (organizations, Clerk Billing)                                                     |
| Database           | Neon Postgres + Drizzle ORM (`neon-http` driver)                                         |
| Realtime           | Liveblocks (`@liveblocks/react-flow`)                                                    |
| Background jobs    | Trigger.dev v4                                                                           |
| Browser automation | Browserbase + Stagehand (LLM via Browserbase's Model Gateway, `google/gemini-2.5-flash`) |
| Email              | Resend                                                                                   |
| Monitoring         | Sentry                                                                                   |

## Project structure

```
app/
  (auth)/                 Sign-in, sign-up, choose-organization pages
  (dashboard)/            Home, billing, and the workflow editor (workflows/[id])
  api/liveblocks/         Liveblocks auth, user lookup, and session-replay proxy routes
components/               App sidebar, theme provider, shadcn/ui components
features/
  init.ts                 Sentry setup for the Trigger.dev runtime
  workflows/
    actions.ts            Server actions: create, delete, run, cancel
    data.ts               Database queries for workflows
    components/           Canvas, sidebar, inspector, logs/console panels, session replay
    hooks/                Pro-plan gate, upstream-connection lookup
    lib/                  Graph validation, {{ }} interpolation, slug generation
    nodes/                Node registry + one executor per action node
    tasks/run-workflow.ts The Trigger.dev task that executes a workflow
lib/
  db/                     Drizzle schema, client, and migrations
  browserbase.ts          Server-only Browserbase client
  liveblocks.ts, resend.ts
templates/                Reference copies of key editor components
proxy.ts                  Clerk middleware (protects every route except sign-in/up)
trigger.config.ts         Trigger.dev project config
```

## Data model

Workflows are stored as one row each, with the whole canvas saved as JSON. Organizations live in Clerk.

<p align="center">
  <img src="docs/images/data-model.svg" alt="Data model: Clerk organization owns many workflows; graph stored as JSON" width="100%">
</p>

## Getting started

### Prerequisites

- Node.js 22+ (the Trigger.dev runtime is configured for Node 24)
- Accounts for: [Clerk](https://clerk.com), [Neon](https://neon.tech), [Liveblocks](https://liveblocks.io), [Trigger.dev](https://trigger.dev), [Browserbase](https://www.browserbase.com), [Resend](https://resend.com), and optionally [Sentry](https://sentry.io)

### 1. Install

```bash
git clone https://github.com/Eesha-Shahid/tabby-agent.git
cd tabby-agent
npm install
```

### 2. Configure environment variables

Copy the example file and fill in your keys:

```bash
cp .env.example .env.local
```

| Variable                                                     | Where to get it                                                |
| ------------------------------------------------------------ | -------------------------------------------------------------- |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`      | Clerk dashboard → API Keys                                     |
| `DATABASE_URL`                                               | Neon → Connect (pooled connection string)                      |
| `DATABASE_URL_UNPOOLED`                                      | Neon → Connect (direct connection string, used for migrations) |
| `NEON_BRANCH`                                                | Name of the Neon branch you're using                           |
| `TRIGGER_SECRET_KEY`                                         | Trigger.dev → API keys (dev key)                               |
| `NEXT_PUBLIC_LIVEBLOCKS_PUBLIC_KEY`, `LIVEBLOCKS_SECRET_KEY` | Liveblocks dashboard → API keys                                |
| `BROWSERBASE_API_KEY`                                        | Browserbase dashboard                                          |
| `RESEND_API_KEY`                                             | Resend dashboard                                               |
| `NEXT_PUBLIC_SENTRY_DSN`, `SENTRY_DSN`, `SENTRY_AUTH_TOKEN`  | Sentry project settings (optional)                             |

`drizzle.config.ts` reads from `.env.local`, so keep your database URLs there.

### 3. Set up the database

```bash
npm run db:push        # create tables from the schema
# or, to use the migration files:
npm run db:migrate
```

### 4. Configure Clerk

- Enable **Organizations**. Every workflow belongs to an organization.
- To use the Pro features, enable **Clerk Billing** and create an organization plan with the slug `pro`.

### 5. Run it

Start the Next.js app and the Trigger.dev dev worker in two terminals:

```bash
npm run dev
```

```bash
npx trigger.dev@latest dev
```

Open [http://localhost:3000](http://localhost:3000), sign in, create or choose an organization, and create a workflow.

## Scripts

| Command                       | Description                              |
| ----------------------------- | ---------------------------------------- |
| `npm run dev`                 | Start the dev server                     |
| `npm run build` / `npm start` | Production build / serve                 |
| `npm run lint`                | Run ESLint                               |
| `npm run format`              | Format with Prettier                     |
| `npm run typecheck`           | Type-check with `tsc`                    |
| `npm run db:generate`         | Generate a migration from schema changes |
| `npm run db:migrate`          | Apply migrations                         |
| `npm run db:push`             | Push the schema directly to the database |
| `npm run db:studio`           | Open Drizzle Studio                      |

## How a run works

1. Clicking **Run** validates the graph in the browser, then calls `runWorkflowAction`, which saves the graph to Postgres and triggers the `run-workflow` Trigger.dev task.
2. The task loads the saved graph, topologically sorts the connected nodes, and publishes a list of steps to the run's metadata.
3. Each node's executor runs in order. `{{ }}` placeholders are filled from earlier outputs, and the first browser step opens a Browserbase session that later steps reuse.
4. The canvas and logs panel subscribe to the run and show each step's status, duration, output, or error live.
5. When the run finishes, the Browserbase session ID is returned so the session replay can be loaded (Pro).

<p align="center">
  <img src="docs/images/run-sequence.svg" alt="Sequence of a workflow run from clicking Run to session replay" width="100%">
</p>

### Step lifecycle

Each step moves through these states, which the canvas and logs panel show live:

<p align="center">
  <img src="docs/images/step-lifecycle.svg" alt="Step lifecycle: pending, running, done, failed" width="100%">
</p>

## Adding a node type

1. Add an entry to `nodeRegistry` in `features/workflows/nodes/node-registry.ts` (type, label, icon, fields, outputs).
2. Write its executor in `features/workflows/nodes/` and register it in `node-executors.ts`.

The toolbar, inspector, and run engine pick it up automatically.

## Troubleshooting

- **`NeonDbError: Error connecting to database: TypeError: fetch failed`** / **`UND_ERR_CONNECT_TIMEOUT`**: the app can't reach Neon over HTTPS. This is a network problem (common on mobile hotspots), not a code bug. Try another network or a VPN such as Cloudflare WARP, or create the Neon project in a region closer to you.
- **Run starts but nothing happens**: make sure `npx trigger.dev@latest dev` is running.
- **Emails only reach your own address**: emails are sent from `onboarding@resend.dev`, Resend's test sender, which can only send to your Resend account's email. Verify a domain in Resend and update `features/workflows/nodes/send-email.ts` to send elsewhere.
