# Medical Appointment Booking

**StayHealthy** is a healthcare platform that connects patients with doctors
anytime, anywhere, built for remote and underserved communities. This
repository contains the complete StayHealthy React application (IBM Front-End
Developer capstone), built on top of the course starter code
(`Landing_Page/`).

StayHealthy lets patients create an account, search for doctors by specialty,
book and cancel appointments, and leave reviews after a visit.

## Prerequisites

- [Node.js](https://nodejs.org/) **18 or newer** (npm is included)
- Git

## Setup instructions

1. Install the dependencies:

   ```bash
   npm install
   ```

2. Start the small back-end API (registration, login, doctors, appointments):

   ```bash
   node server/api.cjs     # http://127.0.0.1:4000
   ```

3. In a second terminal, start the React front-end:

   ```bash
   npm run dev             # http://127.0.0.1:5173
   ```

4. Open http://127.0.0.1:5173 in your browser.

## Using the app

- **Sign up** - create an account from the *Sign Up* page (name, email,
  password and phone number).
- **Log in** - sign in with your email and password; the session is kept by
  the app while you navigate.
- **Search doctors** - on the home page, filter the doctor list by name and
  specialty (e.g. General Physician, Dermatologist, Pediatrician).
- **Book an appointment** - pick a doctor, choose a date and time slot, and
  confirm the booking.
- **Cancel appointments** - open *Appointments* to see your bookings and
  cancel one you no longer need.
- **Give reviews** - after an appointment, leave a rating and comment for the
  doctor from the appointments page.

## Production build

```bash
npm run build             # output in dist/
```

Preview the production build with `npm run preview`.

## Project structure

```
src/
├── components/             # Reusable UI pieces (Navbar, DoctorCard,
│                           # FindDoctorSearch, AppointmentForm,
│                           # AppointmentFormIC, GiveReviews,
│                           # Notification, ProfileCard)
├── pages/                  # Route pages: Home, Login, Sign_Up,
│                           # Appointments, Profile
├── context/AuthContext.jsx # Session state
├── App.jsx                 # Navbar + application-wide Notification + routes
├── AppRoutes.jsx
└── api.js                  # Client helpers for the API
server/api.cjs              # Node API used by the front-end (port 4000)
screenshots/                # Submission screenshots
docs/                       # Build output, curl evidence, patient report
Landing_Page/               # Original starter-code landing page
```
