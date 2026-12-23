# Bennett University × StepinStudent — Admissions Enquiry Website

A responsive Bennett University admissions enquiry landing page built with React JSX, Vite, Tailwind CSS, Framer Motion and Lucide React, with Java 21 Spring Boot REST APIs and MySQL persistence.

## Visual assets and design
- The header and footer use the Bennett University + NAAC A+ logo image hosted on Bennett University's official website: https://www.bennett.edu.in/wp-content/uploads/2025/01/NAAC-Logo-2025-webp-1.webp
- Campus/classroom/student photographs are loaded from Bennett University's own official website gallery image URLs. They are live remote assets, not bundled offline.
- The colour system follows the supplied official-site screenshots: deep navy/blue, Bennett red, white and pale blue-grey.
- Typography uses Montserrat for headings/navigation and Inter for body copy.

## Official Bennett information checked 23 December 2026
- Website: https://www.bennett.edu.in/
- Admissions: https://www.bennett.edu.in/admission/
- Apply portal: https://applications.bennett.edu.in/bu2027
- Official programmes: https://www.bennett.edu.in/programs/
- Eligibility: https://www.bennett.edu.in/admission/eligibility/
- Fee structure: https://www.bennett.edu.in/admission/fee-structure/
- Scholarships: https://www.bennett.edu.in/admission/scholarships/
- Contact: https://www.bennett.edu.in/contact-us/
- Address: Plot Nos. 8–11, TechZone II, Greater Noida 201310, Uttar Pradesh, India.
- Admissions email: admissions@bennett.edu.in
- Toll-free: 1800-103-8484; WhatsApp +91-88603-09257.
- Official admissions page currently advertises 2027 applications for UG/PG. Programme inventory and metrics can change; confirm live details with Bennett before launching campaigns.

## Authorization and privacy
This is a StepinStudent-operated enquiry and lead-management page, NOT Bennett University's official website or application portal. Do not imply ownership, endorsement or authorized partnership unless a written agreement exists. The university logo and official media are included as requested for development preview; obtain written permission for advertising/public deployment. The separate consent checkbox for sharing a lead with Bennett University must remain optional; do not share student data without explicit opt-in and a valid data-processing/partner agreement.

## Frontend
Requires Node.js LTS and npm.
```powershell
cd frontend
npm install
npm run dev
```
Open the local Vite URL shown in the terminal (normally http://localhost:5173).

## Backend
Requires Java 21, Maven and MySQL.
1. Configure MySQL using `backend/src/main/resources/db/schema.sql`.
2. Configure environment variables using `backend/.env.example`.
3. In a second terminal:
```powershell
cd backend
mvn clean install
mvn spring-boot:run
```
Set `LEAD_NOTIFICATION_EMAIL` to your StepinStudent inbox and configure SMTP. Gmail SMTP requires an App Password.

## Features
- Responsive Bennett-themed landing page with official logo and official-hosted image assets.
- Admissions 2027 hero and programme catalogue based on the official university website.
- Admission enquiry form with mobile/email validation and separate consent.
- UTM campaign attribution.
- Unique lead reference ID, MySQL persistence and email notification.
- Admin APIs to list leads, assign counsellors and update status.

## API
- `POST /api/leads`
- `GET /api/health`
- `GET /api/admin/leads` (X-Admin-Key)
- `PATCH /api/admin/leads/{id}/assign` (X-Admin-Key)
- `PATCH /api/admin/leads/{id}/status` (X-Admin-Key)

## Production checklist
Add production authentication/authorization (JWT/OIDC), CAPTCHA, rate limiting, audit trail, encryption at rest, privacy notice, retention/deletion policy, HTTPS, secure secrets, SPF/DKIM/DMARC, backups and monitoring. The admin key approach is a starter, not production identity management.
