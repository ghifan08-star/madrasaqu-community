# Madrasaqu Community

[Indonesian guide](README.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)

Explore school administration workflows for schools and madrasahs, including student records, attendance, schedules, exams, fees, inventory and libraries. The interface is primarily in Indonesian. This V1 preview uses React and Vite with an Express API written in TypeScript.

## Run locally

Use Node.js 22 or 24 and npm on macOS or Linux. Start in a clean environment without database, storage or messaging credentials.

```sh
git clone https://github.com/ghifan08-star/madrasaqu-community.git
cd madrasaqu-community
npm ci
npm run dev:backend
```

In another terminal, run `npm run dev:frontend` from the same directory. Open [the local app](http://127.0.0.1:5173). Use school code `MAK-ALH-001`, user `admin.alhikmah` and password `CommunityDemo!42`. Vite proxies API calls to port 4000.

Changes to in-memory API data reset on backend restart. Demo credentials are public. Keep both servers local and use fictional records only. Database migrations and production deployment configuration are excluded. Workflows that require persistent storage or external services are outside the validated preview.

Run `npm test` and `npm run build` at the repository root. Dependency licenses apply separately.
