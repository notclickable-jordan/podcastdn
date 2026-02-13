# Copilot Instructions — PodCastDN

## What This App Does

PodCastDN is a self-hosted web application that turns YouTube videos, YouTube playlists, direct media URLs, and uploaded audio/video files into podcast RSS feeds. Users create podcasts, add content from various sources, and the app extracts audio (converting to MP3 if needed), uploads it to S3, and generates a standards-compliant RSS 2.0 + iTunes feed that can be subscribed to in any podcast player. Each user manages their own set of podcasts and episodes behind credential-based authentication.

## Tech Stack

- **Framework**: Next.js 16 (App Router) with React 19 and TypeScript 5.9
- **Database**: PostgreSQL via Prisma ORM (v6)
- **Auth**: NextAuth v5 (beta 30) with JWT strategy and credentials provider
- **Storage**: AWS S3 for audio/artwork/RSS files, optional CloudFront CDN, optional custom domain
- **Styling**: Tailwind CSS v4, shadcn/ui components (Radix primitives), `next-themes` for dark mode
- **Media processing**: `yt-dlp` (YouTube downloading), `ffmpeg`/`ffprobe` (audio extraction, conversion, duration detection)
- **Background jobs**: `node-cron` polling every 30 seconds, jobs stored as database rows
- **Validation**: Zod v4
- **Deployment**: Docker (standalone Next.js output), `docker-entrypoint.sh` runs Prisma migrations then starts the server on port 80

## Commands

| Command | Description |
|---|---|
| `npm run dev` | Start dev server with Turbopack |
| `npm run build` | `prisma generate && next build` |
| `npm run lint` | ESLint via `next lint` |
| `npm run db:migrate` | `prisma migrate dev` |
| `npm run db:push` | Push schema changes without creating a migration |
| `npm run db:seed` | Seed a demo user (`npx tsx prisma/seed.ts`) |
| `npm run db:studio` | Open Prisma Studio |

## Project Structure

```
src/
  app/
    layout.tsx            Root layout (ThemeProvider, ToastProvider)
    page.tsx              Redirects to /podcasts or /login
    (auth)/               Unauthenticated route group
      login/page.tsx      Email/password login
      register/page.tsx   Account creation, auto-signs in after registration
    (dashboard)/          Authenticated route group (has AppHeader)
      podcasts/page.tsx         Podcast list (server component)
      podcasts/[id]/page.tsx    Podcast detail with episodes (server component)
      jobs/page.tsx             Background job monitor
      settings/page.tsx         Profile editing, S3 config display
    api/
      auth/[...nextauth]/route.ts   NextAuth route handler
      auth/register/route.ts        POST to create a new user
      podcasts/route.ts             GET list, POST create
      podcasts/[id]/route.ts        GET detail, PUT update, DELETE with optional S3 cleanup
      podcasts/[id]/artwork/route.ts      POST upload podcast cover art
      podcasts/[id]/episodes/route.ts     POST add content (YouTube URL, direct URL, or playlist)
      podcasts/[id]/episodes/upload/route.ts   POST upload a media file
      podcasts/[id]/episodes/[episodeId]/route.ts   PATCH edit, DELETE episode
      podcasts/[id]/rss/route.ts          GET live RSS XML (unauthenticated, cached 5 min)
      podcasts/[id]/rss/publish/route.ts  POST publish RSS to S3
      podcasts/[id]/refresh/route.ts      POST re-scan all playlist sources
      podcasts/[id]/export/route.ts       GET download podcast as .podcast.json
      podcasts/import/route.ts            POST import a .podcast.json file
      jobs/route.ts                       GET list jobs, DELETE clear completed/failed
      settings/profile/route.ts           GET/PUT user profile and password
      settings/storage/route.ts           GET S3 config (read-only)
  components/
    episodes/           Episode-related UI (add content dialog, edit dialog, episode list)
    podcasts/           Podcast-related UI (create, edit, delete, import/export, job list, RSS buttons)
    layout/             App header with nav
    ui/                 shadcn/ui primitives (button, card, dialog, input, etc.)
    theme-provider.tsx  next-themes wrapper
    theme-toggle.tsx    Light/dark/system dropdown
  lib/
    auth.ts             NextAuth config (credentials provider, JWT callbacks)
    prisma.ts           Prisma singleton (global cache for dev HMR)
    cron.ts             Background job scheduler (30-second poll)
    utils.ts            cn(), formatDuration(), formatFileSize()
    validations.ts      Zod schemas for all API inputs
    services/
      youtube.ts        yt-dlp wrapper: parseUrl, getVideoMetadata, getPlaylistMetadata, downloadAudio, downloadThumbnail
      s3.ts             S3/CloudFront operations: upload, delete, invalidate, public URL resolution
      rss.ts            RSS feed generation (RSS 2.0 + iTunes namespace), publish to S3, delete
      media.ts          Media processing: URL downloads, file validation, ffmpeg conversion to MP3
      jobs.ts           Job processors for all 5 job types, pending job queue loop, stale job recovery
  types/
    next-auth.d.ts      Session type augmentation (adds user.id)
  instrumentation.ts    Starts the cron scheduler when the Node.js runtime initializes
  middleware.ts         Re-exports NextAuth auth() as middleware, protects /podcasts/*, /settings/*, /jobs/* and their API counterparts
prisma/
  schema.prisma         Database schema
  seed.ts               Seeds a demo user (demo@example.com / password123)
  migrations/           Prisma migration history
```

## Data Model

**User** — Email/password auth (bcrypt, 12 rounds). Optional OAuth fields exist in the schema but only the credentials provider is configured. Has a theme preference (light/dark/system). Cascading delete to all owned podcasts.

**Podcast** — Belongs to a user. Has metadata fields (title, description, author, artwork URL, language, category, explicit flag). `s3FolderName` controls the S3 key prefix; falls back to the podcast's cuid if not set. Cascading delete to episodes and sources.

**Episode** — Belongs to a podcast. Core fields: `title`, `description`, `audioUrl` (null until processing completes), `imageUrl`, `duration` (seconds), `fileSize` (bytes), `youtubeId`, `sourceUrl`. Episodes with a null `audioUrl` are considered "processing" in the UI. Ordered by `createdAt` descending.

**Source** — Tracks where content came from. Types: `video`, `playlist`, `url`, `file`. Playlist sources can be re-scanned to find new videos. Has a `lastChecked` timestamp.

**Job** — Background work queue. Statuses: `pending` → `processing` → `completed` | `failed` | `cancelled`. Types:
- `download_video` — Download a YouTube video, extract audio, upload to S3, fetch thumbnail
- `scan_playlist` — Scan a YouTube playlist, create episodes and download jobs for new videos
- `poll_sources` — Re-scan all playlist sources (creates scan_playlist jobs)
- `download_url` — Download a direct media URL, convert to MP3, upload to S3
- `process_upload` — Process a user-uploaded media file, convert to MP3, upload to S3

Jobs are not tied to a user in the schema — they're globally visible. Metadata is stored as a JSON column containing job-type-specific fields (videoId, podcastId, episodeId, url, filePath, etc.).

## Key Architecture Details

### Authentication
NextAuth v5 with JWT strategy. Only credentials provider is configured. The middleware (`src/middleware.ts`) simply re-exports `auth` from NextAuth, which redirects unauthenticated users to `/login`. Every authenticated API route calls `auth()` and checks `session.user.id`. The root page (`/`) redirects to `/podcasts` if logged in, or `/login` if not.

### Background Job System
The cron scheduler starts via Next.js instrumentation (`register()` in `instrumentation.ts`) when the Node.js runtime initializes. It polls every 30 seconds by calling `processPendingJobs()`, which loops through all pending jobs in FIFO order. Only one job runs at a time (sequential processing with a mutex flag in `cron.ts`). Jobs stuck in "processing" for >30 minutes are auto-recovered to "failed" status. Progress updates are throttled to every 800ms to avoid database write storms. Every job processor auto-publishes the RSS feed to S3 on successful completion.

### Media Pipeline
Three content ingestion paths, all flowing through the job system:
1. **YouTube video** — `yt-dlp` downloads + extracts audio to MP3 (192kbps), `ffprobe` gets duration, thumbnail is downloaded separately, all uploaded to S3
2. **Direct URL** — File downloaded via `fetch()`, validated by extension, converted to MP3 via `ffmpeg` if not already MP3, uploaded to S3
3. **File upload** — File written to temp dir, validated with `ffprobe`, converted to MP3 if needed via `ffmpeg`, uploaded to S3

All paths clean up temp files in a `finally` block regardless of success or failure. Temp files are written to `os.tmpdir()`.

### S3 Key Structure
```
{s3FolderName}/episodes/{episodeId}/audio.mp3
{s3FolderName}/episodes/{episodeId}/artwork.{ext}
{s3FolderName}/artwork.{ext}
{s3FolderName}/feed.xml
```
Public URLs are resolved with this priority: `CUSTOM_DOMAIN` > `CLOUDFRONT_DOMAIN` > direct S3 URL.

### RSS Feed
Generated by `src/lib/services/rss.ts` using the `rss` npm package. Produces RSS 2.0 with iTunes namespace extensions. Only episodes with a non-null `audioUrl` are included. CDATA sections are stripped and content is XML-escaped instead. The feed can be:
- Served live via GET `/api/podcasts/[id]/rss` (unauthenticated, 5-minute cache)
- Published as a static file to S3 via POST `/api/podcasts/[id]/rss/publish` (with CloudFront invalidation)

### Export/Import
Podcasts can be exported as `.podcast.json` files containing the podcast metadata, all episodes, and all sources. Import re-creates the podcast with its original ID so that existing S3 file paths remain valid. Import will reject if a podcast with that ID already exists.

## Coding Conventions

- **Path alias**: `@/*` maps to `./src/*`
- **Prisma singleton**: Always import `prisma` from `@/lib/prisma`
- **Service modules**: Export namespace objects (e.g., `youtube.parseUrl()`, `s3.uploadAudio()`, `media.processMediaFile()`), not bare functions. Exception: `rss.ts` exports named functions directly.
- **Validation**: Zod schemas in `src/lib/validations.ts`, used with `.parse()` or `.safeParse()` in API routes
- **UI components**: shadcn/ui in `src/components/ui/` (Radix + Tailwind). Use `cn()` from `@/lib/utils` for conditional class merging.
- **Error handling in API routes**: Check `error.name === "ZodError"` for validation errors (returns 400). Catch-all returns 500. Auth failures return 401. Not-found returns 404. Duplicate conflicts return 409.
- **Dynamic route params**: Always async — `params` is a `Promise` that must be awaited: `const { id } = await params`
- **Dashboard pages**: Server components that fetch data directly via Prisma, passing serialized data to client components. Client components handle mutations via `fetch()` to API routes and call `router.refresh()` after.
- **Toast notifications**: Use `useToast()` from `@/components/ui/toast` with `variant: "success"` or `variant: "destructive"`
- **Icons**: Lucide React throughout
- **Date formatting**: `date-fns` (`formatDistanceToNow`) for relative times, `Intl` APIs for absolute dates
- **Job list polling**: The jobs page polls every 3 seconds via `setInterval` + `fetch("/api/jobs")`
- **Theme**: Purple-based color scheme using OKLCH color space. Primary color is `oklch(0.5 0.24 295)`. Header background matches the primary color.

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `NEXTAUTH_URL` | Yes | Base URL of the app |
| `NEXTAUTH_SECRET` | Yes | Secret for JWT signing |
| `AUTH_TRUST_HOST` | No | Set `true` when behind a reverse proxy |
| `AWS_REGION` | Yes | S3/CloudFront region |
| `AWS_ACCESS_KEY_ID` | Yes | AWS credentials |
| `AWS_SECRET_ACCESS_KEY` | Yes | AWS credentials |
| `S3_BUCKET_NAME` | Yes | Target S3 bucket |
| `CLOUDFRONT_DOMAIN` | No | CloudFront distribution domain (e.g., `d1234.cloudfront.net`) |
| `CLOUDFRONT_DISTRIBUTION_ID` | No | For cache invalidation |
| `CUSTOM_DOMAIN` | No | Full custom domain URL (e.g., `https://media.example.com`) |
| `POLLING_INTERVAL_MINUTES` | No | Docker compose env, not used in app code |

## Docker

Multi-stage build: Node 20 Alpine with `yt-dlp`, `ffmpeg`, `python3` installed. Uses Next.js standalone output mode. The entrypoint runs `prisma migrate deploy` then starts `server.js` on port 80. Health check hits `/api/auth/session`. A `tmp-data` volume is mounted at `/tmp/podcast` for media processing temp files.