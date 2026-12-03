# Project memory

## Product intent & audience

- User is building "Naqsh Store" (per migration filename `20261203000000_naqsh_store.sql`), intended to run on Supabase with a Vite-style frontend (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` env vars).
- User expects precise, literal execution of provided files ("run exactly as written"); do not improvise or modify unrelated files.

## Brand personality & voice

- (Inferred only from migration naming; no other signals yet.)

## Visual design & UX direction

- No design context established yet.

## Decisions, constraints & rationale

- Current codebase is a Node/Express server (with `server.js`, `.env.example` containing `ADMIN_EMAIL`, `DATA_DIR`) that does not read Supabase env vars — a mismatch with the user's Vite+Supabase request.
- Critical missing artifacts as of this turn: `supabase/migrations/20261203000000_naqsh_store.sql`, `.env`, `src/db`, `src/util` directories. `server.js` cannot start without the missing src files.
- Assistant declined to invent SQL or fabricate `.env` values; user must supply the migration contents or restore via Version History.
- Constraint: user explicitly said "do not change any other files" — keep changes minimal and scoped to what was asked.

## Open questions & assumptions

- Is the goal to migrate this project from Express/local-file storage to a Vite + Supabase stack? (Assumed likely, pending user confirmation.)
- Will the user paste or upload the SQL migration, or restore it from Version History?
- Source of Supabase credentials (project URL/anon key) not yet provided.