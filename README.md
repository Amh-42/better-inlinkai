<div align="center">

<img src=".github/banner.svg" alt="better-inlinkai: A small Better Auth experiment for InlinkAI sign in" width="100%">

<h3>A short experiment with Better Auth in Next.js: email, LinkedIn and passkey sign in.</h3>

<p>
<a href="#what-is-in-it">What is in it</a> ·
<a href="#run-it">Run it</a>
</p>

<p>
<img src="https://img.shields.io/badge/Licence-All%20rights%20reserved-b91c1c?style=flat-square" alt="Licence: All rights reserved">
<img src="https://img.shields.io/badge/Next.js-15-000000?style=flat-square" alt="Next.js: 15">
<img src="https://img.shields.io/badge/Auth-Better%20Auth-111111?style=flat-square" alt="Auth: Better Auth">
<img src="https://img.shields.io/badge/Status-Experiment-64748b?style=flat-square" alt="Status: Experiment">
</p>

</div>

---

This is an **authentication spike**, not a product. The home page is still the `create-next-app` default. For the InlinkAI application itself see inlinkai.

## What is in it

- `/login` with email and password, LinkedIn and passkey options
- `/dashboard` that shows the current session and signs out
- Better Auth on PostgreSQL with organization, two factor and passkey plugins

The client does not register the two factor plugin and no two factor screens exist.

## Run it

```bash
npm install
npm run db:migrate
npm run dev
```

Set `DATABASE_URL`, `LINKEDIN_CLIENT_ID` and `LINKEDIN_CLIENT_SECRET`.

## Repository

```text
app/    login, dashboard and the auth API route
lib/    Better Auth server and client setup
```

## License

All rights reserved © Anwar Misbah. See [LICENSE.md](LICENSE.md).

<div align="center"><br><sub>Spike · Auth · Only</sub></div>
