# 🩺 CareLink – See a Doctor Without the Long Trip

A lightweight, mobile-friendly telehealth web application designed to connect patients with healthcare specialists from home—supporting low-data connections, multilingual doctor discovery, virtual consultations, e-prescriptions, and a personal health record vault.

## Live Demo
* **GitHub Pages:** [https://gracysharma777.github.io/carelink-telehealth-demo/](https://gracysharma777.github.io/carelink-telehealth-demo/)
* **Vercel Deployment:** [https://carelink-telehealth-demo.vercel.app/](https://carelink-telehealth-demo.vercel.app/)

## Key Features
* **Multilingual Doctor Discovery (`Find a doctor`):** Browse and filter 13 specialists across 10 medical fields (General Physician, Pediatrician, Gynecologist, Dermatologist, Orthopedic, ENT, Cardiologist, Eye Specialist, Dentist, Psychiatrist) by name, specialty, or spoken language (Telugu, Hindi, English, Urdu, Tamil, Malayalam, Marathi, Kannada, Gujarati).
* **Instant Slot Booking (`My appointments`):** Book Video or low-data Chat consultations with SMS reminder toggles and easy appointment cancellation.
* **Interactive Consultation Room (`Consultation`):** Simulated video call view paired with a low-bandwidth live chat interface, automated doctor responses, and one-tap health record sharing.
* **Automated E-Prescriptions (`Prescriptions`):** Generates specialty-specific digital prescriptions at the end of a consultation session.
* **Personal Health Record Vault (`Record vault`):** Store and manage medical reports, allergies, vaccinations, and past illnesses locally using browser storage.
* **Adaptive Light & Dark Mode:** Automatically adjusts to the user's device theme preference with zero external dependencies.

## Tech Stack
* **Frontend:** Single-file HTML5, CSS3 (Custom Properties & Responsive Grid), Vanilla JavaScript
* **Data Persistence:** Browser `localStorage` for appointments, prescriptions, and health records
* **Hosting:** GitHub Pages & Vercel

## How to Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/gracysharma777/carelink-telehealth-demo.git](https://github.com/gracysharma777/carelink-telehealth-demo.git)
