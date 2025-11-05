# React Blogs

A simple blog project built with React and Vite. This repository is a learning playground for React hooks and libraries and uses Supabase to store and retrieve blog data.

If you're just starting with React hooks and want a small, practical project, this repo is for you: you can add posts, list posts, and learn how to connect a React frontend to a hosted Postgres-like backend (Supabase).

## What you'll find here

- A Vite + React app (JSX) with a small component structure.
- Example usage of React hooks (useState, useEffect, useRef) and common libraries (react-router, supabase-js, optional: react-query, react-hook-form).
- Guidance to connect the app to Supabase for CRUD operations on posts.

## Tech stack

- React (Vite)
- Supabase (database + storage + optional auth)
- libraries:
  - `@supabase/supabase-js` — client for Supabase
  - `react-router-dom` — routing
  - `react-hook-form` — forms
  - `@tanstack/react-query` — data fetching / caching
  - `react-markdown` — render markdown posts

## Project contract (small)

- Inputs: user actions in the UI (create/edit/delete posts), environment variables for Supabase (`SUPABASE_URL`, `SUPABASE_ANON_KEY`).
- Outputs: blog posts listed and viewable; new posts persisted in Supabase.
- Errors: network errors, missing env variables, permission/auth errors from Supabase.

## Quick setup (local)

1. Install dependencies:

```powershell
npm install
```

2. Create a `.env` file in the project root with your Supabase values (see Supabase setup below):

```env
VITE_SUPABASE_URL=https://your-project-ref.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
# Optional if you use service role or server-side features (do NOT ship service role in client builds)
# VITE_SUPABASE_SERVICE_KEY=your-service-key
```

Note: Vite requires env variables exposed to the client to be prefixed with `VITE_`.

3. Run the dev server:

```powershell
npm run dev
```

4. Open the app (usually at http://localhost:5173).

## Supabase setup (basic)

1. Create a free account at https://supabase.com and create a new project.
2. In the Supabase dashboard, go to Table Editor and create a table called `posts` with columns:

   - `id` (uuid, primary key, default: `gen_random_uuid()`)
   - `title` (text)
   - `content` (text)
   - `author` (text) — optional
   - `created_at` (timestamp with time zone, default: `now()`)
   - `image_url` (text) — optional

3. In Project Settings → API, copy the `URL` and the `anon` public key. Use those in your `.env` as `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.

4. (Optional) Configure Row Level Security (RLS) and policies if you add authentication. For initial learning, you can disable RLS or add permissive policies so the client can read/write posts.

## How the app typically connects (example)

Install the client:

```powershell
npm install @supabase/supabase-js
```

Create a small Supabase client helper (example `src/lib/supabase.js`):

```js
import { createClient } from "@supabase/supabase-js";

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL;
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY;

export const supabase = createClient(supabaseUrl, supabaseAnonKey);
```

Then in a component you might fetch posts with hooks:

```js
import { useEffect, useState } from "react";
import { supabase } from "./lib/supabase";

function usePosts() {
  const [posts, setPosts] = useState([]);

  useEffect(() => {
    let mounted = true;

    async function load() {
      const { data, error } = await supabase
        .from("posts")
        .select("*")
        .order("created_at", { ascending: false });
      if (error) return console.error(error);
      if (mounted) setPosts(data || []);
    }

    load();
    return () => {
      mounted = false;
    };
  }, []);

  return posts;
}
```

Consider using React Query (`@tanstack/react-query`) later to manage caching and background refetching.

## Usage notes & learning goals

- Practice React hooks: `useState`, `useEffect`, `useRef`, and custom hooks (like `usePosts`).
- Learn data fetching patterns from the client and how to handle loading/error states.
- Add authentication with Supabase Auth to allow users to create/edit posts.
- Try progressively enhancing the UX: optimistic updates, pagination, search, and markdown rendering.

## Edge cases to think about

- No network / Supabase down — show friendly error messages and retry options.
- Empty post list — show call-to-action to create the first post.
- Long posts — pagination or “read more” collapsing.
- Authenticated vs anonymous users — handle permissions and UI.

## Scripts (from template)

- `npm run dev` — start Vite dev server
- `npm run build` — build for production
- `npm run preview` — locally preview the production build

## Deploying

- Vercel or Netlify work well with Vite. Set your environment variables in the deployment dashboard (VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY).
- If you use Supabase Storage for images, make sure your bucket policies allow the operations you need.

## Tests (suggestion)

- Add unit/interaction tests with Jest and React Testing Library later. Start with:
  - rendering the main page and asserting posts list
  - form interactions for creating a post (mock Supabase calls)

## Next steps (recommended)

1. Add authentication with Supabase Auth and per-user post ownership.
2. Add form validation with `react-hook-form` and `yup` or `zod`.
3. Add basic tests and a GitHub Action that runs tests on push.

## Resources to learn

- React docs: https://react.dev
- Supabase docs: https://supabase.com/docs
- React Query: https://tanstack.com/query
- React Hook Form: https://react-hook-form.com

## Contributing

Feel free to open issues or PRs. Keep changes small and focused; add tests for any new behavior.

## License

This project is for learning. Add a license if you plan to publish it (MIT is common for personal projects).