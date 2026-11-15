# Subverse

Subverse is a subscription-tracking web application for keeping recurring charges organized in one place. Users can record subscription details, review upcoming renewal dates, and see estimated monthly and yearly spending normalized to USD.

> **Repository scope:** This repository contains the Next.js frontend only. Authentication and subscription data are delegated to a separate HTTP API configured through `BASE_URL`; no backend implementation, database schema, or database credentials are included here.

## Features

- **Account access:** Sign-up and sign-in forms with client-facing validation errors.
- **Subscription overview:** List subscriptions with cost, next charge, recurrence, and status; display monthly and yearly totals.
- **Subscription management:** Create, view, edit, cancel, and permanently delete subscription records.
- **Upcoming renewals:** Show the renewals returned by the backend's upcoming-renewals endpoint.
- **Billing information:** Capture a name, amount, currency, billing frequency, category, payment method, and start date. The form previews the next payment date.
- **Spending normalization:** Convert daily, weekly, monthly, and yearly prices into monthly/yearly equivalents. The current currency conversion uses fixed rates in `utils/currency.ts` rather than a live exchange-rate service.
- **Public landing page:** Product overview and links to account creation and sign-in.

## Technology Stack

- **Frontend/runtime:** TypeScript, Next.js 16 (App Router), React 19.
- **Styling:** Tailwind CSS 4 through the Tailwind PostCSS plugin.
- **Validation:** Zod 4 schemas for authentication and subscription form data.
- **JWT handling:** `jwt-decode` decodes the API token to obtain a user ID for the profile and subscription requests. Token verification is not performed by this frontend library.
- **Linting/build:** ESLint 9 with the Next.js Core Web Vitals and TypeScript configurations; Next.js build and production server scripts.
- **Backend/database:** Not part of this repository. The frontend calls a separately hosted API; its server framework and database are not specified by the frontend code.

## Architecture

Next.js App Router pages render the public landing page, authentication screens, and subscription workspace. Subscription data is fetched in server components through server actions in `actions/Subscription.ts`; those actions read the `token` cookie and call the external API using `BASE_URL`. Client components invoke server actions for form submissions and subscription changes, keeping the API token out of browser-side component code. The backend remains responsible for authentication, persistence, and the API response contract.

## Project Structure

```text
app/
  (auth)/                  Sign-in and sign-up routes
  (dashboard)/             Authenticated subscription routes and layout
  globals.css              Global stylesheet
  layout.tsx               Root document layout and metadata
  page.tsx                 Landing page route
actions/
  Signin.ts                Sign-in server action and token cookie creation
  Signup.ts                Sign-up server action
  Signout.ts               Token cookie removal
  Subscription.ts          Server actions for subscription API operations
components/
  landing/                 Landing page presentation
  Navbar.tsx               User profile lookup and account navigation
  Subscription*.tsx        Subscription list, form, details, and card UI
  SigninForm.tsx           Sign-in form
  SignupForm.tsx           Sign-up form
schemas/
  auth.schema.ts           Sign-up and sign-in validation
  subscription.schema.ts   Subscription form validation
 types/
  Subscription.ts          Subscription and update data types
utils/
  currency.ts              Currency symbols and fixed USD conversion rates
  formatRenewalDate.ts     Renewal date display helper
  subscriptionTotals.ts    Monthly/yearly equivalent and total calculations
public/                    Static image assets, including logos
package.json               Scripts and dependency declarations
package-lock.json          npm dependency lockfile
next.config.ts             Next.js configuration
postcss.config.mjs         Tailwind CSS PostCSS plugin configuration
tsconfig.json              TypeScript configuration and @/* import alias
```

### Application routes

| Path | Purpose |
| --- | --- |
| `/` | Public landing page |
| `/signin` | Sign-in form |
| `/signup` | Account registration form |
| `/subscriptions` | Subscription list and spending totals |
| `/subscriptions/create` | Add a subscription |
| `/subscriptions/[id]` | View, edit, cancel, or delete a subscription |
| `/subscriptions/upcoming-renewals` | Upcoming renewals returned by the API |

The `(auth)` and `(dashboard)` directories are Next.js route groups and do not appear in the URL. The dashboard layout checks for the presence of the `token` cookie and redirects unauthenticated requests to `/signin`.

## Requirements

- Node.js compatible with the installed Next.js 16 release.
- npm.
- Access to the companion API, including its base URL and endpoints described below.

The repository does not pin a Node.js version. Use a currently supported Node.js release compatible with Next.js 16.

## Installation and Setup

1. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/Sisco1212/Subverse-frontend.git
   cd Subverse-frontend
   ```

2. Install the locked dependencies:

   ```bash
   npm ci
   ```

3. Configure the API base URL in a local `.env.local` file at the project root:

   ```dotenv
   BASE_URL=http://localhost:YOUR_API_PORT
   ```

   Replace the example value with the origin of the companion API. The frontend appends paths such as `/auth/sign-in` to this value, so do not include a trailing slash. The API itself must be running and implement the required endpoints. `.env*` files are ignored by Git.

4. Start the frontend in development mode:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000).

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `BASE_URL` | Yes | Base origin for the external backend API. Used by server actions and the server-rendered navbar to make API requests. |
| `NODE_ENV` | Set by the runtime | Next.js environment setting. The sign-in action sets the auth cookie's `secure` flag when `NODE_ENV` is `production`; it is generally supplied by the framework/runtime rather than configured manually. |

No API key or database credential is defined by this frontend. Any credentials required by the companion API should be configured and protected on that backend, not exposed as `NEXT_PUBLIC_*` frontend variables.

## Running and Quality Checks

```bash
# Development server
npm run dev

# Production build
npm run build

# Run the built application
npm start

# Lint
npm run lint
```

`npm start` serves the production build and should be run after `npm run build`. No automated test script or test suite is configured in `package.json`.

## API Integration

There are no Next.js API route handlers in this repository. The following table documents the external API routes called by the frontend. All paths are appended to `BASE_URL`; the backend must define their request/response formats. Authenticated requests send `Authorization: Bearer <token>`.

| Method | Backend path | Purpose | Authentication |
| --- | --- | --- | --- |
| `POST` | `/auth/sign-up` | Create an account with name, email, and password | No bearer token |
| `POST` | `/auth/sign-in` | Authenticate with email and password; frontend expects `data.data.token` in the JSON response | No bearer token |
| `GET` | `/users/{userId}` | Load the signed-in user's profile for the navbar | Bearer token |
| `POST` | `/subscriptions` | Create a subscription | Bearer token |
| `GET` | `/subscriptions/user/{userId}` | Retrieve a user's subscriptions | Bearer token |
| `GET` | `/subscriptions/{id}` | Retrieve one subscription | Bearer token |
| `PATCH` | `/subscriptions/{id}` | Send changed subscription fields | Bearer token |
| `DELETE` | `/subscriptions/{id}` | Permanently delete a subscription | Bearer token |
| `PATCH` | `/subscriptions/{id}/cancel` | Cancel a subscription while retaining its record | Bearer token |
| `GET` | `/subscriptions/renewals/upcoming` | Retrieve upcoming renewals | Bearer token |

Registration and sign-in payloads are validated with `schemas/auth.schema.ts`. New subscription fields are validated with `schemas/subscription.schema.ts`; edits send only fields that differ from the original values. API error handling expects JSON responses with an `error` field in several failure paths.

## Authentication and Security

- Sign-in and sign-up are submitted through Next.js server actions and validated with Zod before requests are sent to the backend.
- On successful sign-in, the returned token is stored in a cookie named `token` with `HttpOnly`, `SameSite=Lax`, and root-path attributes. The cookie is marked `Secure` in production.
- Sign-out deletes the `token` cookie.
- The dashboard layout redirects to `/signin` when the cookie is absent. API calls include the token as a bearer credential where required; the backend must authenticate and authorize protected operations.
- `jwt-decode` is used to read the token's `userId` claim for API lookups. Decoding a JWT does not validate its signature or establish that it is still valid; authorization should be enforced by the API.
- Set `BASE_URL` to a trusted HTTPS API origin in production. Do not put secrets in client-exposed environment variables or commit local environment files.

## Data Model

No database models, migrations, or persistence implementation are present in this frontend repository. The frontend's `ISubscription` interface describes the subscription data it consumes: optional `_id`, `name`, `price`, `currency`, `frequency`, `category`, `paymentMethod`, optional `status`, and `renewalDate`. The detail and update UI also uses a `startDate`. These are frontend data shapes, not a complete or authoritative database schema. The backend owns user/subscription relationships, persistence, and renewal-date calculation.

Supported form values in the frontend include currencies `USD`, `NGN`, `EUR`, and `GBP`; billing frequencies `daily`, `weekly`, `monthly`, and `yearly`; and categories `Entertainment`, `News`, `Lifestyle`, `Technology`, `Finance`, `Politics`, and `Other`.

## Deployment

The repository metadata links to a Vercel-hosted frontend at [subverse-frontend.vercel.app](https://subverse-frontend.vercel.app). The source includes the standard Next.js `build` and `start` scripts; no Docker, Compose, or deployment workflow configuration is present in the repository.

For deployment, configure `BASE_URL` in the hosting provider's server-side environment settings to point to the deployed companion API, then deploy this Next.js application using a compatible Node.js runtime or the provider's Next.js integration. Ensure the API is reachable from the frontend server and allows the required requests. Production sign-in cookies use the `Secure` attribute.

## Screenshots

Screenshots are not currently included in the repository. Add product captures under a tracked directory such as `docs/screenshots/` and link them here when available.

<!-- Example: ![Subscription dashboard](docs/screenshots/subscriptions.png) -->

## Possible Future Improvements

These are suggestions, not descriptions of current functionality:

- Replace the fixed currency conversion rates with a maintained exchange-rate source and display the rate timestamp.
- Add automated tests for server actions, validation, and subscription total calculations.
- Document and version the companion API contract, including response schemas and error formats.
- Implement actual reminder delivery if renewal notifications are desired; this frontend currently displays dates and upcoming-renewal data but does not send notifications.

## Author and Acknowledgements

The GitHub repository is owned by [Sisco1212](https://github.com/Sisco1212). The project uses Next.js, React, TypeScript, Tailwind CSS, and Zod; the dependency details are maintained in `package.json` and `package-lock.json`.
