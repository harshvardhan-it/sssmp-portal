# शासकीय शिक्षक संगठन मध्यप्रदेश (SSSMP Portal)
### Digital Membership Registration & Management Portal
**पंजीयन क्रमांक: 01/01/01/38865**

A professional, responsive React + TypeScript + Tailwind CSS web portal built for **शासकीय शिक्षक संगठन मध्यप्रदेश**, faithfully reproducing the visual identity, typography, layout, and user experience of the reference design.

> **Implementation status:** The frontend is a bilingual portal UI. The backend is a separate Express + TypeScript + MongoDB/Mongoose implementation covering authentication, members, locations, administration, memberships, renewals, and Razorpay test-mode payments. The frontend administrator dashboard is a demo-data prototype and is not connected to the backend admin APIs in this phase. Payment activation is not enabled; production payment keys are rejected. See [backend/README.md](backend/README.md) for the API, phases, and setup details.

---

## 🏗️ Monorepo Project Structure

```text
sssmp-portal/
├── backend/
│   ├── src/
│   │   ├── app.ts, server.ts
│   │   ├── config/          # database, env
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── scripts/
│   │   ├── data/            # provisional MP district/annexure JSON
│   │   └── *.test.ts        # registration, auth, membership, payment tests
│   ├── package.json
│   ├── tsconfig.json
│   └── README.md            # API, phases, setup, deployment, payments
├── frontend/
│   ├── public/
│   │   ├── favicon.svg
│   │   ├── icons.svg
│   │   └── logo.jpg         # Official organization emblem
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── contexts/        # i18n, auth, carousel
│   │   ├── data/
│   │   ├── locales/         # hi.json, en.json
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── types/
│   │   ├── App.tsx
│   │   ├── index.css
│   │   └── main.tsx
│   ├── index.html
│   ├── package.json
│   └── ...
├── storage/
│   └── uploads/             # local development uploads
├── .env.example
└── README.md
```

---

## 🚀 Getting Started

### 1. Frontend (standalone UI)

```bash
cd frontend
npm install
npm run dev        # http://localhost:5173
npm run build
npm run lint
```

The frontend is the React UI; API-backed features need the backend and `VITE_API_BASE_URL` (the client defaults to `http://localhost:5000/api/v1`). Set it from `.env.example`; see [backend/README.md](backend/README.md) for the API contract.

### 2. Backend (API implementation)

```bash
cd backend
npm install            # Windows: npm.cmd install
npm run dev            # Windows: npm.cmd run dev
npm run typecheck      # Windows: npm.cmd run typecheck
npm test               # Windows: npm.cmd test
```

Create a `.env` file from `.env.example` and set at least:

- `MONGODB_URI` — MongoDB connection string (local or Atlas)
- `JWT_SECRET` — long random secret
- `JWT_EXPIRES_IN` — token lifetime
- `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `RAZORPAY_ENVIRONMENT` — test-mode keys only

See [backend/README.md](backend/README.md) for the full variable list, the phase scripts, the seed/import workflow, and the production safety notes. The backend requires MongoDB. The repository includes provisional MP district/block seed data; official block data is not included, and the production seed command is blocked. Use the verified external JSON workflow for real location data.

### 3. Production build

```bash
cd frontend && npm run build
cd ../backend && npm run build
```

---

## 🎨 Visual Identity & Design System

- **Primary Navy**: `#102F50`
- **Emerald Green**: `#049B70`
- **Notice Red**: `#E52528`
- **Cream Background**: `#FAF9F5` with subtle dotted patterns
- **Typography**: Dual bilingual support (Hindi default / English toggle) using Google Fonts *Noto Sans Devanagari* and *Inter*.
- **Original Logo**: Official organization emblem featuring the golden wreath, book, flame, and registration ribbon.

---

## 📋 Frontend Features & Routes

### 1. Public Pages

| Route | Page | Description |
|---|---|---|
| `/#/` | **मुख पृष्ठ (Home)** | Top navy information bar, hero carousel, 2 subscription plans, 4-step registration process, objectives, live statistics, notice board. |
| `/#/about` | **संगठन परिचय (About)** | Organization mission, core values, working domains, and statutory background. |
| `/#/leadership` | **संगठन नेतृत्व (Leadership)** | Executive hierarchy across State and Divisional levels with configurable roles. |
| `/#/notices` | **सूचनाएँ व परिपत्र (Notices)** | Filterable circulars, government orders, and downloadable sample PDFs. |
| `/#/gallery` | **चित्र दीर्घा (Gallery)** | Photo gallery with category tags and interactive image viewer modal. |
| `/#/contact` | **संपर्क सूत्र (Contact)** | State headquarters address, phone, emails, and online teacher inquiry form. |

### 2. Membership Registration (`/#/register`)

- **3-Step Wizard**:
  - **Step 1: व्यक्तिगत विवरण (Personal Info)**: Full Name, Father's/Husband's Name, DOB, Gender, 10-digit Mobile, Email, Address.
  - **Step 2: पदस्थापना विवरण (Posting & Institution)**: District & dependent Block dropdown (configurable MP dataset), School Name, Designation, Employee Code.
- **Step 3: सदस्यता व सुरक्षा (Subscription & Account)**: Exactly **TWO** plans:
    - **पदाधिकारी सदस्य (Office Bearer)**: ₹1000 (Office Bearer Cadre)
    - **वार्षिक सदस्यता (Yearly Subscription)**: ₹120 (12 months)
    - Password creation, confirmation, review summary, and statutory terms checkbox.
- The backend implements its own plan constants, membership lifecycle, and payment state machine; see [backend/README.md](backend/README.md) for the authoritative server-side behavior.
- **Success Screen & Digital ID**: Generates a demo registration number (`SSSMP2025XXXX`) and an authentic, printable **Digital Membership ID Card (E-CARD)**.

### 3. Member Login (`/#/login`)

- Registration ID & 10-digit mobile number.
- Password with show/hide toggle & forgot-password prompt.
- Session Security (10 minutes) notice box.
- Demo quick-fill button (`SSSMP2025001` / `9876543210`).
- Verified digital membership card view and download.

### 4. Administrator Portal (`/#/admin/login` & `/#/admin/dashboard`)

- Multi-Level Scope: STATE > DISTRICT > BLOCK > MEMBER hierarchy.
- The frontend administrator dashboard is a **demo-data prototype** and is not connected to the backend admin APIs in this phase. The backend implements the corresponding admin APIs; see [backend/README.md](backend/README.md).
- Overview Metrics: Total members, Monthly subscriptions, Yearly subscriptions, Active members, Pending registrations, Demo revenue.
- Carousel & Media Manager: Add, activate/deactivate, reorder slides.
- Data Table: Search, District filter, Plan filter, Status filter, Pagination, Member Detail Modal, and 1-click Approval action.

---

## 🧱 Backend Implementation (summary)

The backend is a separate API implementation. See [backend/README.md](backend/README.md) for endpoints, phase details, and deployment/payment notes.

- **Authentication:** login/logout/me, session-version revocation, change-password, IP login rate limiting.
- **Members:** registration with `PENDING` payment/membership state, employee-code uniqueness, district/block validation, registration IDs.
- **Locations:** district/block read APIs, admin CRUD, provisional block import, unassigned-member assignment.
- **Administration:** `SUPER_ADMIN`, `STATE_ADMIN`, `DISTRICT_ADMIN`, `BLOCK_ADMIN` scopes, admin CRUD, audit logs.
- **Membership:** membership records, renewals, expiry scheduler, super-admin bootstrap.
- **Payments:** Razorpay test mode only; server-side order/verify/refund; production keys rejected; activation disabled until trusted payment evidence.

---

## 🌐 Deployment

- **Live frontend:** https://sssmp-frontend.onrender.com/
- **Backend:** implemented in `backend/`; deployment and configuration are documented in [backend/README.md](backend/README.md). The live portal is the frontend.
- **Payments:** Razorpay test mode only; production keys are rejected. Activation is disabled until trusted payment evidence is available.

---

## 🧪 Verification

- Frontend: `npm run lint`, `npm run build` (and `npm run preview` if needed).
- Backend: `npm run typecheck`, `npm test`; the test suite covers registration, auth, membership, locations, and payment/webhook flows. See the test scripts in `backend/package.json` and [backend/README.md](backend/README.md).
- The live frontend URL returns 200; the backend is a separate implementation documented in [backend/README.md](backend/README.md).

## Documentation

- [Backend API, phases, and setup](backend/README.md)

## Known Limitations

- The frontend administrator dashboard is a demo-data prototype, not connected to the backend admin APIs.
- Payment integration is test-mode only; production activation is not enabled.
- Official location data is not included; the seeders are insert-only and the production command is blocked.
- The live deployment is the frontend; the backend is not included in that live URL.