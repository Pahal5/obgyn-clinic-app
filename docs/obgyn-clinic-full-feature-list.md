# OB-GYN Clinic Management System — Full Feature List
### Stack: Java 17 + Spring Boot + MySQL + React

---

## 1. Project Concept

A clinic management platform for an OB-GYN practice, covering the full loop of **patient intake → appointment scheduling → visit documentation → reporting**, with role-based access for patients, doctors, and clinic staff.

Unlike the bike rental project's "wow factor" (3D viewer), this system's differentiator is **clinical workflow depth** — pregnancy tracking, visit history timelines, and doctor/staff reporting that feel like a real practice tool rather than a generic CRUD demo.

---

## 2. Full Feature List (Everything the "Final Vision" Could Include)

### Patient-facing
- Patient registration/login (JWT-based auth)
- Patient portal: view upcoming appointments, past visit history, prescribed treatments
- Book/reschedule/cancel an appointment (with doctor and time-slot selection)
- **Pregnancy tracker** — current trimester/week, due date countdown, milestone timeline (first trimester screening, anomaly scan, glucose test, etc.)
- Visit summary access: diagnosis notes, prescribed treatment, doctor's follow-up instructions
- Upload/view lab reports & ultrasound images per visit
- Vaccination schedule tracker (e.g., Tdap, flu) with reminders
- Appointment reminders via email/SMS
- Prescription history & refill requests
- Secure messaging with clinic staff (non-emergency questions)
- Telemedicine video consultation option
- Multi-patient family accounts (e.g., managing a dependent's records)
- Insurance details on file, claim status view
- Feedback/rating after a visit

### Doctor-facing
- Doctor login with their own schedule view (day/week/month calendar)
- Patient chart view: full visit history, active pregnancy status, flagged risk factors
- Add visit notes, diagnosis, prescribed treatment directly tied to an appointment
- Mark high-risk pregnancy flags with reason (age, complications, prior history)
- Order lab tests / ultrasounds, view results once uploaded
- E-prescription generation (printable/downloadable)
- Block off unavailable time slots (leave, personal appointments)
- View own performance/workload report (appointments per week, no-show rate)

### Staff/Admin-facing
- Admin dashboard: appointments today, doctor workload, new patient registrations, revenue snapshot
- Patient record CRUD (create/search/update/archive)
- Doctor & staff management (add/edit/remove, assign specialization/role)
- Appointment management: book on behalf of a patient (walk-ins, phone bookings), reassign/cancel
- Staff shift scheduling (receptionist, nurse coverage per day)
- Billing & invoicing per visit, payment status tracking (paid/pending/overdue)
- Insurance claim submission tracking
- Inventory management for clinic supplies (basic stock levels, low-stock alerts)
- Reports export (CSV/Excel): appointments, revenue, patient demographics
- Audit log of record changes (who edited a patient's chart and when)
- Consent form management (digital signature capture for procedures)

### Ops / System
- Role-based access control (Patient, Doctor, Nurse, Receptionist, Admin)
- Email/SMS notification service (booking confirmation, reminders, overdue payment, results ready)
- Audit logging of all sensitive record access (HIPAA-style compliance mindset, even if not formally certified)
- Rate limiting / API security on public-facing endpoints
- Automated appointment conflict detection (no double-booking a doctor)
- Data backup/export tooling for clinic records
- Multi-location support (if the clinic expands to a second branch)

### "High-end" polish features
- Interactive pregnancy timeline visualization (week-by-week milestones, visually distinct from a plain list)
- Doctor calendar with drag-and-drop rescheduling
- Dashboard charts (recharts): appointments trend, doctor workload distribution, patient growth over time
- Dark/light theme toggle
- Print-friendly visit summary / prescription PDF generation
- Smart appointment slot suggestions (next available slot with preferred doctor)
- Patient satisfaction trend chart from post-visit feedback

---

## 3. MVP Feature List (What Actually Ships First)

The MVP proves the **core loop**: patient books → doctor sees & documents the visit → staff manages the operational side → basic reporting. Cut everything that isn't load-bearing for that loop.

**Included in MVP:**
1. User login (JWT, 3 roles: PATIENT, DOCTOR, ADMIN/STAFF — combine receptionist/admin into one role for MVP)
2. Patient record CRUD (staff-managed; patient self-registration can be v2)
3. Doctor & staff record CRUD (admin-managed)
4. Appointment booking: select doctor + date/time, conflict check, confirm/cancel
5. Visit documentation: doctor adds notes/diagnosis/treatment tied to a completed appointment
6. Basic patient portal: view own upcoming appointments + past visit summaries (read-only)
7. Admin dashboard: today's appointments, doctor workload report, new-patient count this month
8. Basic email confirmation on booking (Spring Mail, simple template)

**Explicitly deferred (v2+):**
- Pregnancy tracker with milestone visualization
- Lab report/ultrasound upload & storage
- Telemedicine video consults
- Billing/invoicing and insurance claims
- Vaccination reminders
- Secure patient-staff messaging
- Inventory management
- Multi-location support

This scoping mirrors the bike rental MVP philosophy: a beginner in Java should not attempt Spring Security + file uploads + notifications + reporting all at once. MVP = auth + CRUD + booking + one polished reporting screen.

---

## 4. Why This Scoping Works for a Beginner

Same reasoning as the bike rental system's MVP cut: every deferred feature (billing, notifications, file uploads, video) is a **separate skill investment** on top of the core CRUD/relationships/reporting loop that's already the hard part. Shipping the MVP first means there's always something demoable, and each deferred feature becomes a self-contained "next module" rather than a blocker to a working system.

**Suggested next-module order after MVP**, roughly by implementation cost vs. payoff:
1. Lab report/ultrasound upload (file handling — moderate new skill, high visible payoff)
2. Pregnancy tracker (mostly frontend visualization work on data you already have)
3. Billing/invoicing (new entity + PDF generation)
4. Notifications (Spring Mail/SMS integration — self-contained, doesn't touch existing entities)
5. Telemedicine (highest complexity, lowest urgency — genuine stretch goal)
