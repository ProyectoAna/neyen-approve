# NEYĒN Brain · approval page

Static page where Ana approves or rejects items proposed to the NEYĒN Brain.

- Served only from https://aprobar.thespiralwithin.ai (its own origin, separate from the NEYĒN PWA).
- Only `site/` is published (see `.github/workflows/pages.yml`).
- Login: 6-digit email code from Supabase Auth; the session lives in memory only.
- Who may decide is enforced by the server (`brain-api` `/ana/*`), not by this page.
- The page contains only public values (project URL and publishable key). No secrets belong in this repository.
- Server code and review history: ProyectoAna/neyen-app, branch `approve-page`.
