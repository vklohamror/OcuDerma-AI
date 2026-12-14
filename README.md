
# OcuDerma AI ✚
**4-in-1 AI Diagnostic & Wellness Screening Lab (Eye • Skin • Hair • Nails)**

OcuDerma AI is a mobile-first, progressive web application powered by Google Gemini Vision AI. It analyzes user-captured photos of the **skin, eyes, hair/scalp, and nails** alongside reported symptoms to generate structured, laboratory-style preliminary wellness reports in **20+ global languages**.

---

## ✨ Key Features

- **4-in-1 Diagnostic Departments:**
  - 🧴 **Skin (Dermatology):** Preliminary screening for rashes, itching, fungal spots, eczema, and acne.
  - 👁️ **Eye (Ophthalmology):** Visual insights for eye redness, eyelid swelling, irritation, and discharge.
  - 💇‍♂️ **Hair & Scalp (Trichology):** Analysis for dandruff, flaking, patchy hair loss, and scalp irritation.
  - 💅 **Nails (Onychology):** Evaluation of nail discoloration (yellowing, paleness, bluish tint, dark streaks) and texture changes.
- **20+ World Languages:** Generates complete laboratory reports in Hindi, English, Spanish, Arabic, French, Bengali, Tamil, Telugu, Marathi, Gujarati, Punjabi, Urdu, Portuguese, Russian, German, Japanese, Chinese, Indonesian, Turkish, and Swahili.
- **Laboratory-Style Reports & PDF Export:** Creates formatted screening reports with unique Report IDs (`#OCD-XXXX`), patient details, severity badges, clinical observations, and one-click **PDF / Print** support.
- **Instant Sharing & Local Digital Records:** Share reports directly via WhatsApp or system share, and access past screening summaries stored privately on the device (`localStorage`).
- **Mobile-First & APK Ready:** Full-screen responsive layout (`100dvh`) with hardware back-button navigation support, ready for Capacitor Android builds.

---

## 🚀 How to Use

1. **Configure API Key:** Tap the **🔑 API** button in the top header and enter your Google Gemini API Key (stored locally on your device).
2. **Select Language:** Choose your preferred language from the top-right dropdown menu.
3. **Choose Department & Upload Photo:** Select **Skin, Eye, Hair, or Nails**, enter optional patient details, and capture or upload a clear photo in good natural lighting.
4. **Select Symptoms & Analyze:** Pick relevant symptoms and tap **Generate AI Lab Report** to view, share, or save your report as a PDF.

---

## 🛠️ Tech Stack

- **Frontend:** Single-file HTML5, CSS3, Vanilla JavaScript (Zero external framework dependencies)
- **AI Vision Engine:** Google Gemini 2.5 Flash Multimodal API (`response_mime_type: application/json`)
- **Storage & Export:** Browser `localStorage` for private on-device records & CSS `@media print` for PDF generation

---

## ⚠️ Medical Disclaimer

> **For Educational & Preliminary Screening Purposes Only:** OcuDerma AI does not provide medical diagnoses, prescribe medications, or replace professional healthcare advice. Always consult a qualified doctor, ophthalmologist, or dermatologist for accurate diagnosis and treatment.
> 
