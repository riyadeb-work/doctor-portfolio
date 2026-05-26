# Dr. Arvind Sharma | Neurosurgeon Portfolio & Clinical Portal

A modern, mobile-first, desktop-optimized Single Page Application (SPA) designed for medical practitioners.

This portal functions as both:

- A premium public-facing portfolio showcasing credentials, specialties, awards, and professional achievements.
- An interactive private dashboard for patients and healthcare providers.

Built as a fully self-contained frontend application, the platform delivers fast performance, seamless navigation, and effortless deployment without requiring any backend setup.

---

# 🚀 Live Demo & Quick Start

To run the application locally:

1. Download or clone the project.
2. Open the `index.html` file in any modern web browser.

No compilation, package installation, or database configuration is required.

---

# 🔑 Demo Credentials

## Patient Portal

- Enter any **10-digit mobile number**
- Use any **4-digit OTP**

## Doctor Portal

| Field      | Value      |
|------------|------------|
| Username   | `drsharma` |
| Password   | `password` |

---

# 🛠️ Tech Stack & Architecture

The application is built entirely as a client-side Single Page Application (SPA) inside a single self-contained file.

## Core Technologies

| Layer | Technology |
|------|-------------|
| Structure & Semantics | HTML5 |
| Styling | Tailwind CSS v3 (CDN) |
| Icons | Phosphor Icons |
| Typography | Google Fonts (Inter & Playfair Display) |
| Logic & Routing | Vanilla JavaScript (ES6+) |
| Navigation | Hash-based Routing (`window.location.hash`) |
| State Management | Reactive In-Memory JavaScript State |

---

# 🌟 Key Features

---

## 1. Public Portfolio & Profile

### Hero Section
- High-resolution clinical imagery
- Strong value proposition
- Direct appointment booking CTAs

### Specialties Showcase
Categorized expertise cards including:

- Brain Tumors
- Spinal Disorders
- Neurotrauma
- Minimally Invasive Procedures

### Qualifications & Awards
Structured dual-column presentation featuring:

- Academic timeline
- Certifications
- Research highlights
- Medical recognitions and awards

### Detailed About Section
Comprehensive professional biography covering:

- Clinical philosophy
- Surgical expertise
- Research interests
- Patient care approach

---

## 2. Secure Patient Portal

### Passwordless Authentication
Simulated production-style:

- Mobile number verification
- OTP-based login flow

### Appointment Booking System
Patients can:

- Book clinic visits
- Schedule teleconsultations
- Select preferred dates and times
- Add patient details

### My Appointments Dashboard
Features include:

- Appointment history
- Upcoming consultation tracking
- Video consultation join links
- Contextual status actions

---

## 3. Comprehensive Doctor Portal

### Adaptive Clinical Dashboard
Responsive sidebar navigation optimized for:

- Desktop workflows
- Tablet interaction
- Mobile touch gestures

### Schedule Visualizer
Color-coded event management:

| Event Type | Color |
|------------|--------|
| Operation Theater | Red |
| Clinic Consultations | Blue |
| Academic / Staff Meetings | Yellow |

### Dynamic Event Management
Doctors can instantly:

- Add surgeries
- Schedule clinics
- Create meetings
- Update agenda items in real time

### Responsive Schedule List
Supports:

- Flexible layouts
- Inline deletion
- Touch-friendly controls
- Responsive wrapping
- Smooth micro-interactions

---

## 4. Teleconference Suite

### Mock Video Consultation Room
Includes:

- Fullscreen video interface
- Consultation countdown timer
- Remote participant indicators

### Interactive Media Controls
Functional controls for:

- Camera toggle
- Microphone toggle
- Reactive visual states

| Status | Indicator |
|--------|------------|
| Muted | Red |
| Active | Grey |

---

# 🎨 Design System & UI/UX Principles

## Premium Medical Theme

The UI uses a carefully selected healthcare-inspired palette:

| Purpose | Color |
|---------|--------|
| Architectural Base | Slate Blue `#0f172a` |
| Clinical Accent | Sky Blue `#0369a1` |
| Status Indicators | Emerald / Amber |

---

## Mobile-First Interaction Design

### Optimized Touch Targets
Interactive elements maintain:

- Minimum 44px tap height
- Comfortable mobile accessibility
- Smooth thumb interaction

### Custom Toast Notification System
Instead of browser `alert()` popups, the application uses:

- Elegant slide-in notifications
- Status-based color coding
- Non-intrusive user feedback

---

## Dashboard Layout Optimization

The doctor workspace uses:

```css
h-[calc(100vh-80px)]
