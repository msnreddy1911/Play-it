# PLAY it — Music Streaming Website (React + Vite + Supabase)

A sleek, dark-mode **PLAY it**-style music streaming and cloud audio player built with **React + TypeScript + Vite** on the frontend and **Supabase** (PostgreSQL, Row Level Security, Auth, Storage Buckets, RPCs, and Edge Functions) on the backend.

## Features

- **Audio Player Engine**: Play/pause, next/previous, shuffle, repeat (`off` / `all` / `one`), scrubbable timeline, volume/mute, playback speed (`0.75x`–`1.5x`), and interactive queue.
- **Web Audio Equalizer & Visualizer**: Real-time 28-band frequency spectrum visualizer and 3-band EQ presets (`Flat`, `Bass Boost`, `Vocal`, `Electronic`, `Late Night`).
- **Supabase Backend**:
  - `profiles` table with automatic signup trigger (`handle_new_user`)
  - `tracks` table with public/private visibility and `increment_play_count` RPC
  - `playlists` & `playlist_tracks` tables with owner RLS policies
  - `favorites` (Liked Songs) and `play_history` tables
  - `audio-tracks` & `cover-art` Storage buckets with per-user folder policies
  - `supabase/functions/track-stats` Edge Function for trending & genre analytics
- **Instant Local Demo Mode**: Comes with 6 bundled playable `.wav` studio tracks so you can play music, test the EQ/visualizer, create playlists, and upload local files right away even before connecting Supabase.

## Setup with Supabase

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a Supabase project at [supabase.com](https://supabase.com) and run the SQL migrations in order inside **SQL Editor** (or via Supabase CLI `supabase db push`):
   - `supabase/migrations/001_schema.sql`
   - `supabase/migrations/002_storage.sql`
   - `supabase/migrations/003_seed.sql` *(optional starter tracks)*

3. Copy `.env.example` to `.env` and add your project credentials:
   ```env
   VITE_SUPABASE_URL=https://your-project-id.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-public-key
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```
