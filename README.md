# NoteBloom

NoteBloom turns study notes into a concise summary. Choose a summary language and length, generate the result with Gemini, and copy it for revision. It uses Gemini 3.5 Flash-Lite through the Interactions API with request storage disabled.

## Run locally

1. Install the dependencies with `npm install`.
2. Copy `.env.example` to `.env.local` and configure the values:
   - `VITE_GEMINI_API_KEY` is required to generate summaries.
   - `VITE_CLERK_PUBLISHABLE_KEY`, `VITE_SUPABASE_URL`, and `VITE_SUPABASE_PUBLISHABLE_KEY` enable Clerk sign-in and saving notes to Supabase.
3. Start the app with `npm run dev`.

In PowerShell, use `npm.cmd` if the `npm` PowerShell shim is blocked by your execution policy.

Since this is a browser app, any `VITE_` value is included in the client bundle. Use publishable or restricted keys only, and do not commit `.env.local`.
