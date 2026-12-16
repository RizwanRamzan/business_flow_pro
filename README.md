# BusinessFlow Pro

BusinessFlow Pro is a React + Vite frontend with a separate Express, MongoDB, and JWT API.

## Run the application

### Requirements

- Node.js 20.19+ (or 22.12+) and npm
- A MongoDB Atlas cluster and database user (or a local MongoDB replica set)

### Configure the API

From the project root, install the API dependencies and create a local environment file:

```powershell
npm run install:server
Copy-Item server\.env.example server\.env
```

Install the frontend dependencies from the root with `npm run install:client`, or
directly with `npm --prefix client install`.

The frontend connects to `http://localhost:3000/api` by default. To use another API
origin locally, copy `client\.env.example` to `client\.env.local` and set
`VITE_API_URL=https://your-api-origin/api`. Vite embeds this value during the
frontend build, so changing it in a hosting provider requires a new build.

In MongoDB Atlas, create a database user and allow your development machine's
current IP address in Network Access. Copy the Atlas connection string into
`MONGODB_URI` in `server\.env`, replace its username/password/cluster placeholders,
and URL-encode special characters in the password. Replace `JWT_SECRET` with a
private random value of at least 32 characters. Keep `server\.env` private; it is
ignored by Git.

Start the API in one terminal:

```powershell
npm run dev:server
```

Start the frontend in another terminal:

```powershell
npm run dev
```

The API listens on port `3000` by default. Change `CLIENT_URL` if the frontend uses
a different origin. Check `http://localhost:3000/api/health` to verify the process
is up and `/api/health/ready` to verify the API has an active MongoDB connection.

The public home page is `/`, sign-in is `/login`, registration is `/register`, and the dashboard is `/app`. Login and registration forms use the API endpoints below; after authentication, dashboard records are loaded from the signed-in company's API.

The client pages are kept under `client/src/pages/`: Home, Login, Register,
Dashboard, Customers, Employees, Products, Categories, Inventory, Sales, Invoices,
Expenses, Reports, and Settings. Company-scoped APIs now back products, categories,
expenses, inventory movements, and draft sales. Sales are completed through an
inventory-safe workflow; inventory history is immutable.

The client uses React Router for navigation, reusable dashboard navigation in
`client/src/components/`, and public/admin layouts in `client/src/layouts/`.
Shared design tokens and dashboard styles live in `client/src/styles/`. API
requests use Axios, and shared interface icons use Lucide React.

Registration creates a company and its first company-admin account. Public registration cannot create super-admin, manager, or employee accounts. Those roles require trusted provisioning.

MongoDB transactions are used when creating the initial company and admin together. For local MongoDB, use a replica set; MongoDB Atlas clusters support transactions. Authentication endpoints use a short-window rate limit. Authenticated requests send `Authorization: Bearer <token>`; `GET /api/auth/me` returns the current account. Sign-out in this phase is performed by discarding the token on the client.

## API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | API health check |
| `GET` | `/api/health/ready` | Readiness check; returns `503` until MongoDB is connected |
| `POST` | `/api/auth/register` | Register `{ "name", "email", "password", "companyName" }` |
| `POST` | `/api/auth/login` | Sign in with `{ "email", "password" }` |
| `GET` | `/api/auth/me` | Get the authenticated account |

### Company business records

Business records are available under `/api/business/:resource`. All requests require
`Authorization: Bearer <token>` and are restricted to the authenticated user's
company. `companyAdmin` and `manager` accounts can create, edit, and delete records;
employees can read them. Role checks are enforced by API middleware, not just by
the frontend. A `superAdmin` account has no company scope and cannot use these
company-record routes.

Supported resources: `customers`, `employees`, `services`, `bookings`, `invoices`,
`payments`, `notifications`, `categories`, `products`, `sales`, `inventory`, and
`expenses`.

Create products with `initialStock` (optional); later stock changes use
`POST /api/business/inventory` with a product, movement type, and signed
`quantityChange`. Initial stock, purchases, returns, adjustments, and sale
completion write inventory history in MongoDB transactions. Create sales as drafts
with `POST /api/business/sales`, edit or delete drafts, and complete them with
`POST /api/business/sales/:id/complete`. Completed sales and inventory movements
cannot be edited or deleted; this preserves the stock audit trail.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/business/:resource?page=1&limit=25` | List company records |
| `GET` | `/api/business/:resource/:id` | Get one company record |
| `POST` | `/api/business/:resource` | Create a validated record |
| `PATCH` | `/api/business/:resource/:id` | Update a record |
| `DELETE` | `/api/business/:resource/:id` | Delete a record |

Create and update requests use the entity's Mongoose schema fields. Related record
IDs (for example, a booking's customer and service) must belong to the same company.
The dashboard can be previewed at `/app` without signing in; that mode uses sample
data in browser storage. Sign in or register to connect to the company API. In
connected mode, module data and dashboard totals load from MongoDB, and creates,
edits, and deletes are sent to the authenticated API. Signing out restores the
sample workspace.

Passwords must be at least 12 characters and are hashed before storage. Access tokens expire according to `JWT_EXPIRES_IN` (default: `1d`).

Run the backend schema validation tests with `npm --prefix server test`. These
tests do not require a MongoDB connection. The database-backed API journey can be
run separately with `npm --prefix server run test:e2e`. Set `MONGODB_TEST_URI` in
`server\.env` to a dedicated MongoDB database whose name ends in `-test` or
`_test`; this suite deliberately does not fall back to `MONGODB_URI`. It creates
unique test tenants, removes only records belonging to those tenants, and needs a
MongoDB replica set or Atlas deployment because the tested workflows use
transactions. The E2E test is skipped when `MONGODB_TEST_URI` is unset.

## Production deployment

The client and API can be deployed to separate Node/static hosting services; no
provider credentials or secrets belong in this repository.

1. Run `npm --prefix server test`, `npm --prefix client run lint`, and
   `npm --prefix client run build` before deployment.
2. Deploy the API from the `server` directory with Node.js 20.19+ (or 22.12+),
   install using `npm ci`, and start using `npm start`. Configure these environment
   variables in the hosting dashboard:
   - `NODE_ENV=production`
   - `MONGODB_URI` with the production Atlas URI
   - `JWT_SECRET` with a private random value of at least 32 characters
   - `JWT_EXPIRES_IN` (optional; defaults to `1d`)
   - `CLIENT_URL` with the exact HTTPS origin serving the frontend
   - `PORT` only if the host does not provide it automatically
3. Configure the API host's health check as `/api/health/ready`. Atlas must allow
   connections from the API host, and the database deployment must support
   transactions. Use the host's fixed egress addresses where available; do not
   leave Atlas open to all IP addresses in production.
4. Deploy the `client` directory as a static Vite site. Use `npm ci` to install,
   `npm run build` to build, and `dist` as the publish directory. Set the build
   environment variable `VITE_API_URL` to the API's HTTPS origin followed by
   `/api` (for example, `https://api.example.com/api`). Without it, production
   builds use the same-origin `/api` path, which requires the host or reverse
   proxy to route API requests to the backend.
5. Configure the static host to rewrite unknown paths to `index.html` so direct
   navigation and refreshes on `/login`, `/register`, and `/app` load the React
   Router application.
6. After both services are deployed, verify the API health and readiness URLs,
   confirm browser requests reach the API without CORS errors, and test registration,
   login, company-scoped CRUD, inventory adjustments, and sale completion.

Keep all environment values in the hosting provider's secret/configuration
settings. Never commit `server/.env`, Atlas credentials, or production tokens.
Deployment of the actual services requires selecting a hosting provider and
configuring its account and production environment.

## Production monitoring and maintenance

- Monitor `/api/health` for process availability and `/api/health/ready` for API
  and MongoDB readiness. Alert on repeated readiness failures and elevated 5xx
  responses; provider health checks should use the readiness endpoint.
- In production, the API writes structured JSON request logs to stdout with a
  request ID, route pattern, status, and duration. It does not log request bodies,
  query strings, or authorization headers. Unexpected API errors return a
  request ID that can be used to find the corresponding server log.
- Use MongoDB Atlas automated backups or point-in-time recovery appropriate to the
  selected cluster and business recovery objectives. Schedule restore drills into
  an isolated database and verify restored records before relying on a backup.
- Rotate Atlas database credentials and `JWT_SECRET` through the hosting provider.
  Rotating `JWT_SECRET` invalidates existing access tokens, so plan for users to
  sign in again. Never include secret values in logs or incident reports.
- Before a release, run the documented tests and build, verify the production
  readiness check, and retain a rollback path to the previous client build and API
  release. Test schema/index changes against a staging database before production.
