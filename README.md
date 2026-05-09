# RegularIQ
# RegularIQ – Automated Compliance Intelligence for Restaurants

RegularIQ is a database‑driven compliance management platform designed for small and medium‑sized restaurant operators in the United States. It transforms the complex, multi‑jurisdictional burden of regulatory compliance into a clear, automated workflow.

**Why RegularIQ?**  
Restaurant owners spend ~200 hours/year on compliance and face fines up to $30,000 for missed renewals. Existing tools are either enterprise‑expensive (>$10k/year) or manual spreadsheets with no intelligence. RegularIQ bridges that gap.

## Key Features

- **Personalized Compliance Checklist** – Answers 10 onboarding questions to generate a tailored list of required permits, licences, and certifications (federal, state, local).
- **Real‑time Dashboard** – Live compliance score (0‑100%) with status badges (Valid, Expiring, Overdue, Missing).
- **Document Vault** – Secure file storage linked to each compliance item. Tracks expiry dates and document validity.
- **Automated Alerts** – Email reminders at 90, 60, 30, 14, 7, and 1 day before any deadline (Brevo integration).
- **AI Compliance Assistant** – Context‑aware chatbot powered by Groq API (Llama 3.3 70B) and Cohere API fallback.
- **Multi‑tenant Architecture** – Full data isolation per business using MongoDB with Mongoose ODM.
- **Subscription Management** – Stripe billing (Starter / Business / Professional) with 14‑day free trial.
- **Employee Certification Tracking** – Manage food handler cards, allergen training, and role‑based certificates.

## Tech Stack

| Layer | Technology |
|-------|-------------|
| Frontend | Next.js 14 (App Router), React, TypeScript, Tailwind CSS, shadcn/ui |
| Backend | Next.js API Routes, Node.js runtime |
| Database | MongoDB (NoSQL), Mongoose ODM, Redis (caching & sessions) |
| Authentication | Custom session management (iron‑session) |
| File Storage | Local filesystem (`/public/uploads`) with UUID naming |
| AI / LLM | Groq API (Llama 3.3 70B), Cohere API (Command A) |
| Payments | Stripe (test mode) |
| Email | Brevo (Sendinblue) |
| Geocoding | US Census Geocoding API |

## Project Status

✅ Working prototype with:  
- Onboarding & regulation engine  
- Compliance checklist & document vault  
- AI chatbot integration  
- Dashboard & alerts system  
- Multi‑tenant MongoDB schema  

📅 Developed as a semester project for **ADBMS (CS‑2202)** – Spring 2026  
👨‍💻 Team: Muhammad Arham, Zaryab Naveed, Saad Shamsi, Laiba Ayaz, Filza Talat  
🏫 Dawood University of Engineering & Technology – Department of Computer Science

## Getting Started

1. Clone the repository  
2. Install dependencies: `npm install`  
3. Set up environment variables (MongoDB URI, Groq API key, Stripe keys, etc.)  
4. Run development server: `npm run dev`  


## Future Work

- OCR document parsing  
- Mobile app (React Native)  
- Live regulatory feeds from government APIs  
- Admin analytics dashboard

## License

This project is for educational purposes as part of a university course.