# 🏥 MediCare General Hospital — Appointment Booking System

A fully functional, multi-page hospital appointment booking web application built with pure HTML, CSS, and JavaScript. No backend required — all data is stored in `localStorage`.

---

## 📁 Project Structure

```
hospital-booking/
├── index.html          # Home / Landing page
├── doctors.html        # Browse all doctors by specialty
├── booking.html        # Book an appointment
├── admin.html          # Admin portal & dashboard
├── css/
│   └── style.css       # Complete stylesheet
└── js/
    └── data.js         # All doctor data + utility functions
```

---

## 🚀 How to Run

Simply open `index.html` in any modern browser.

> **No server or installation required.** Works fully offline.

---

## 🩺 Features

### Patient Features
- **Home Page** — Overview of hospital, featured specialists, stats
- **Browse Doctors** — Filter by 7 specialties, search, sort by name/rating/experience/fee
- **Doctor Profiles** — Full bio, qualifications, available days, consultation fee
- **Appointment Booking** — 5-step form with real-time summary panel
- **Slot Selection** — Choose from doctor-specific time slots
- **Confirmation Modal** — Unique Appointment ID generated on booking
- **localStorage Persistence** — All bookings saved in browser

### Admin Features (Login Required)
- **Secure Login** — Username: `admin` / Password: `admin123`
- **Dashboard Overview** — Key stats: appointments, patients, revenue, specialty breakdown
- **Appointment Management** — View all bookings, search/filter, change status (Confirmed → Completed/Cancelled)
- **Patient Records** — Unique patient list derived from bookings
- **Doctor Directory** — All 70 doctors with sortable table, filter by specialty
- **Sidebar Navigation** — Quick access to each specialty's doctors

---

## 👨‍⚕️ Doctor Data

| Specialty         | Doctors |
|-------------------|---------|
| Cardiologists     | 10      |
| Neurologists      | 10      |
| Oncologists       | 10      |
| Surgeons          | 10      |
| Anesthesiologists | 10      |
| Pediatricians     | 10      |
| Neonatologists    | 10      |
| **Total**         | **70**  |

Each doctor profile includes:
- Full name and credentials
- Detailed biography
- Available days of the week
- Consultation fee
- Star rating
- Years of experience
- Time slots

---

## 🔐 Admin Credentials

| Field    | Value      |
|----------|------------|
| Username | `admin`    |
| Password | `admin123` |

---

## 🎨 Design

- **Dark navy + teal + gold** color palette
- **Playfair Display** (serif) + **DM Sans** typography
- Glassmorphism card effects
- Responsive for mobile, tablet, and desktop
- Smooth animations and hover states
- No external frameworks — pure HTML/CSS/JS

---

## 📋 Notes

- Appointment data is stored in your browser's `localStorage` under the key `appointments`
- To reset all data, use the "Clear All" button in the Admin panel, or clear browser localStorage
- The system uses unique appointment IDs (e.g., `APT-LX7K2M9`)
