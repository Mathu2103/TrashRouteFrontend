<div align="center">

# TrashRoute — Frontend

### A React web application connecting customers, waste collection companies, and administrators through a smart waste pickup and route coordination platform.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Mapbox](https://img.shields.io/badge/Maps-Mapbox-000000?logo=mapbox&logoColor=white)

</div>

---

## Overview

TrashRoute is a web-based waste collection and recycling coordination platform. It provides separate workflows for customers, waste management companies, and administrators.

Customers can submit waste pickup requests, provide pickup locations, track request progress, view notifications, and submit feedback. Companies can manage collection routes, view customer pickup locations on a map, and handle pickup-related workflows. Administrators can oversee users, requests, routes, reports, notifications, and contact messages.

The frontend is built with React and Vite and communicates with a separate PHP backend.

## Key Features

- **Landing Page:** Introduces the TrashRoute platform and its waste collection services.
- **Customer Registration & Login:** Customer account creation, login, OTP verification, and authentication state management.
- **Company Registration:** Dedicated company registration and verification workflow.
- **Role-based Navigation:** Protected application areas for customers, companies, and administrators.
- **Customer Pickup Requests:** Waste type selection, pickup location selection, request summary, and request tracking.
- **Pickup Tracking:** Visual pickup progress timeline and request history.
- **Customer Notifications:** Displays pickup and account-related notifications.
- **Company Dashboard:** Company home and waste preference interfaces.
- **Route Mapping:** Displays pickup locations on an interactive Mapbox map.
- **Route Planning:** Supports route-related workflows and route path optimization using Mapbox Directions with a nearest-neighbour fallback.
- **Company History & Feedback:** Company-side history and pickup feedback workflows.
- **Admin Dashboard:** Administrative overview and management interface.
- **Admin User Management:** Manage customer and company records.
- **Request & Route Management:** Review pickup requests, manage routes, and map requests to routes.
- **Reports:** Administrative reporting pages.
- **Notification Management:** Manage system notifications.
- **Contact Form:** Contact submission interface.
- **Legal Pages:** Privacy Policy and Terms of Service pages.

## Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | Component-based user interface |
| JavaScript (ES modules) | Frontend application logic |
| Vite 7 | Development server and production build |
| React Router DOM 7 | Client-side routing |
| Tailwind CSS 3 | Utility-first styling |
| Mapbox GL JS | Interactive maps and route visualization |
| React Map GL | React integration for Mapbox |
| Google Maps React API package | Google Maps integration package included in dependencies |
| Chart.js | Data visualization |
| React Chart.js 2 | React chart components |
| Lucide React | Interface icons |
| ESLint | Code linting |

## Application Areas

| Area | Main functionality |
|---|---|
| Public | Landing page, login, registration, contact, privacy policy, terms |
| Customer | Customer home, waste type selection, location pin, pickup summary, tracking, history, notifications, feedback |
| Company | Company home, waste preferences, route access, route map, history, notifications, feedback |
| Admin | Dashboard, customer management, company management, requests, routes, route mapping, reports, notifications, feedback, contact messages |

## Project Structure

```text
TrashRouteFrontend/
├── public/
│   └── images/                  # Images and visual assets
├── src/
│   ├── admin/                   # Admin pages and components
│   ├── company/                 # Company pages and route workflows
│   ├── customer/                # Customer pickup and tracking pages
│   ├── components/              # Shared components and route guards
│   ├── context/                 # Authentication context
│   ├── utils/                   # Map, validation, and cookie helpers
│   ├── App.jsx                  # Application routes
│   ├── LandingPage.jsx
│   ├── Login.jsx
│   ├── CustomerSignUp.jsx
│   ├── CompanySignUp.jsx
│   ├── OtpVerification.jsx
│   ├── ContactForm.jsx
│   ├── PrivacyPolicy.jsx
│   ├── TermsOfService.jsx
│   ├── footer.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
└── eslint.config.js
```

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm
- PHP backend running locally
- Mapbox access token for map features

### 1. Clone the repository

```bash
git clone https://github.com/Mathu2103/TrashRouteFrontend.git
cd TrashRouteFrontend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the backend URL

The frontend currently contains local backend URLs in several components and context files, using a path similar to:

```text
http://localhost/Trashroutefinal1/Trashroutefinal/TrashRouteBackend
```

Update those references to match the location where the PHP backend is installed. For easier maintenance, consider moving the backend base URL into a shared environment configuration.

### 4. Configure Mapbox

The project uses Mapbox for interactive maps and route directions. Review `src/components/MapboxProvider.jsx` and the relevant map utility files for token configuration.

Do not commit private or restricted API tokens. Use an environment variable and configure allowed URL origins in your Mapbox account.

### 5. Start the development server

```bash
npm run dev
```

Vite will print the local development URL in the terminal. Open that URL in your browser.

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Creates the production build |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs ESLint checks |

## Backend Integration

The PHP backend is maintained in a separate repository:

[TrashRoute Backend](https://github.com/Mathu2103/TrashRouteBackend)

The frontend uses the backend for authentication, OTP workflows, customer pickup requests, route operations, notifications, feedback, and administrative data.

Make sure Apache/PHP and the MySQL/MariaDB database are running before testing features that require backend access.

## Configuration & Customization

- **Backend API URL:** Update the local PHP backend URLs used by the application.
- **Mapbox:** Configure the Mapbox access token used by the map provider and route map.
- **Images:** Replace or update visual assets under `public/images/`.
- **Routing:** Application routes are defined in `src/App.jsx`.
- **Authentication:** Shared authentication state and API login/logout logic are managed in `src/context/AuthContext.jsx`.

## Notes & Credits

This repository is maintained as a fork/continuation of an existing project. This README describes the code and dependencies found in the uploaded source. It does not claim that all original implementation work was independently created by the current maintainer. Preserve original contributor attribution and review the original repository's license before redistributing modified code.

---

<div align="center">

**TrashRoute — Frontend**

</div>
