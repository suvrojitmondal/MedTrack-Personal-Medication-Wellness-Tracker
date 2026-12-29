# 🩺 MedTrack — Personal Medication & Wellness Tracker

**MedTrack** is a lightweight, single-file personal medication and wellness web application designed to help users manage their medicine inventory, track recurring dose schedules, monitor expiry and low-stock alerts, log daily mood/symptoms, and pull general Indian medicine reference information via **Tata 1mg**.

🔗 **Live Demo:** [suvrojitmondal.github.io/MedTrack-Personal-Medication-Wellness-Tracker/medtrack_personal_medication_wellness_tracker.html](https://suvrojitmondal.github.io/MedTrack-Personal-Medication-Wellness-Tracker/medtrack_personal_medication_wellness_tracker.html)

📄 **App Source File:** [medtrack_personal_medication_wellness_tracker.html](https://github.com/suvrojitmondal/MedTrack-Personal-Medication-Wellness-Tracker/blob/main/medtrack_personal_medication_wellness_tracker.html)

📦 **Repository:** [github.com/suvrojitmondal/MedTrack-Personal-Medication-Wellness-Tracker](https://github.com/suvrojitmondal/MedTrack-Personal-Medication-Wellness-Tracker)

---

## ✨ Key Features

- **📊 Smart Dashboard & Proactive Alerts**
  - Automatically flags **Expired**, **Expiring Soon (≤ 30 days)**, and **Low-Stock** medicines with one-click **+ Restock** actions.
  - Displays **Today's Doses** with instant status logging and automatic stock deduction when marked as *Taken*.
  - Includes a **Quick Mood Check-In** widget and recent wellness summary.

- **💊 Medicine Inventory & Tata 1mg Companion**
  - Track medicine name, dosage, current stock quantity, unit, refill threshold, expiry date, food instructions, and personal notes.
  - **Auto-Fill (1mg AI):** Pulls general reference details for Indian medicines (Salt/Composition, Manufacturer, Possible Reasons/Uses, Common Side Effects, and Key Precautions).
  - Direct **Tata 1mg** search link on every medicine card for quick external reference.

- **📅 Schedule & Adherence Logging**
  - Set recurring days of the week and time slots (*Morning, Afternoon, Evening, Night*, or custom times).
  - Use the **7-day quick strip** or date picker to log **Taken**, **Skipped**, or **Missed** doses for today or any past date.
  - Tracks **7-day** and **14-day** adherence rates visually.

- **😊 Daily Mood & Symptom Check-Ins**
  - Log daily mood, energy level (1–5), common symptoms, linked medicines, and custom notes.
  - **Urgent Safety Guardrails:** Selecting or typing red-flag symptoms (e.g., *chest pain*, *difficulty breathing*, *severe allergic reaction*) immediately surfaces a high-visibility **Urgent Symptom Safety Alert** with emergency contact numbers (**112 / 108** in India, **911** in the US).

- **📈 History, Insights & Data Portability**
  - View a 14-day color-coded adherence grid and a searchable, filterable mood/symptom timeline.
  - **JSON Export & Import:** Download a full backup of your data or restore it anytime.
  - **Load Sample Data:** One-click demo mode to explore alerts, schedules, and history immediately.

- **📱 Responsive Design**
  - Adapts seamlessly between a desktop sidebar layout and a mobile bottom-navigation bar.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, Vanilla JavaScript (ES Modules), Tailwind CSS (CDN), Font Awesome Icons
- **Persistence:** Firebase Firestore (with automatic local/session fallback) + JSON Export/Import
- **AI Integration:** Gemini API for Indian medicine reference auto-fill
- **Architecture:** Zero-build, single-file web application (`index.html`)

---

## 🚀 Getting Started

Because MedTrack is built as a single self-contained HTML file, no build tools or package installations are required.

### Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/suvrojitmondal/MedTrack-Personal-Medication-Wellness-Tracker.git
   ```
2. Open `index.html` directly in any modern web browser.
3. Click **Load Sample Data** on the Dashboard (or under **Backup**) to explore the app right away.

### Deploy on GitHub Pages
1. Go to your repository **Settings** → **Pages**.
2. Under **Build and deployment**, select **Deploy from a branch** → **`main`** → **`/ (root)`**, then click **Save**.
3. Your live app will be available at:
   `https://suvrojitmondal.github.io/MedTrack-Personal-Medication-Wellness-Tracker/`

---

## ⚠️ Medical Disclaimer

**Not Medical Advice:** MedTrack is a personal organization and wellness tracking tool. Any medicine descriptions, possible uses, side effects, or precautions fetched via AI or linked to Tata 1mg are for **general educational reference only**. Always follow your prescribing doctor's instructions and consult a qualified healthcare professional or pharmacist before starting, stopping, or changing any medication. In a medical emergency, contact local emergency services immediately.

---

## 👤 Author

**Suvrojit Mondal**  
GitHub: [@suvrojitmondal](https://github.com/suvrojitmondal)
