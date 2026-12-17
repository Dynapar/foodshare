# FoodShare — SDG 12 Full Stack Capstone

FoodShare is a community food redistribution platform. Donors (restaurants, shops, households and community kitchens) can publish surplus-food listings. Receivers (NGOs and community groups) can browse available listings and request a pickup. Donors can then mark requests completed or make a listing available again.

## SDG alignment
**UN SDG 12: Responsible Consumption and Production**, especially Target 12.3, which aims to halve per-capita global food waste at retail and consumer levels and reduce food losses along production and supply chains.

## Features
- Donor and receiver registration and login with hashed passwords and JWT authentication.
- Role-based permissions for posting donations, requesting food and managing donor listings.
- Browse and search available food by title or pickup location.
- Donation details: category, quantity, description, pickup location and pickup deadline.
- Request workflow: Available → Requested → Completed (or back to Available if declined).
- Personal dashboard with activity counts and donation/request history.
- Responsive interface for desktop and mobile.

## Technology stack
- Frontend: React 18, Vite, React Router, Axios, Lucide React, CSS.
- Backend: Node.js, Express.js.
- Database: MongoDB with Mongoose.
- Security: bcrypt password hashing, JWT, Helmet, CORS and API rate limiting.

## Run locally
Requirements: Node.js 18+ and MongoDB Community Server or a MongoDB Atlas database.

1. Copy `backend/.env.example` to `backend/.env` and set `MONGODB_URI` and a long random `JWT_SECRET`.
2. Install dependencies from the project root:
   ```bash
   npm install
   npm run install:all
   ```
3. Start both applications:
   ```bash
   npm run dev
   ```
4. Open the frontend at `http://localhost:5173`. The API runs at `http://localhost:5000`.

To run separately, use `npm run dev --prefix backend` and `npm run dev --prefix frontend` in separate terminals.

## API overview
| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Create donor/receiver account |
| POST | `/api/auth/login` | Public | Sign in |
| GET | `/api/donations` | Public | Browse/search donations |
| GET | `/api/donations/mine` | Signed in | View own listings/requests |
| POST | `/api/donations` | Donor | Publish a food listing |
| POST | `/api/donations/:id/request` | Receiver | Request a listing |
| PATCH | `/api/donations/:id/status` | Donor | Complete or reopen listing |
| GET | `/api/health` | Public | API health check |

## Important project limitations
This is an academic prototype. It does not verify food safety, donor identity, receiver eligibility, or legal compliance. It does not arrange transport or payment. A real deployment should add moderation, food-safety guidance, pickup verification, privacy controls, audit logs, automated expiry, notifications and location-aware matching. Do not upload real personal data for a classroom demo.

## GitHub submission
Create a public repository named `foodshare-sdg-capstone`, upload this folder, and replace the placeholder repository URL in the project report with the actual GitHub URL. No repository has been published automatically.

## Optional demo data
After configuring `backend/.env` and starting MongoDB, run this from the `backend` directory:
```bash
node src/scripts/seed.js
```
It creates two local demo accounts and sample listings. Both demo accounts use `FoodShareDemo123!`. These credentials are for local classroom testing only; remove the demo accounts and use real secure credentials before any public deployment.
