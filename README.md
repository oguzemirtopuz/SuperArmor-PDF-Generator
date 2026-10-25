<div align="center">

[![Serverless](https://img.shields.io/badge/Architecture-Serverless-blue?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Web/API)
[![AI Engine](https://img.shields.io/badge/AI-Groq_%7C_Llama_3.3_70B-orange?style=for-the-badge)](https://console.groq.com)
[![Vision OCR](https://img.shields.io/badge/Vision-Groq_Vision_OCR-purple?style=for-the-badge)](https://console.groq.com)
[![PDF Generator](https://img.shields.io/badge/Output-jsPDF_Client--Side-red?style=for-the-badge)](https://github.com/parallax/jsPDF)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<h1>🛡️ SuperArmor PDF Generator</h1>
<h3>Paste a YouTube transcript. Upload your exam scenario. Download a battle-ready study guide.</h3>

<p><em>Serverless · Groq Vision OCR · Llama 3.3 70B · Client-side PDF generation · No backend required</em></p>

</div>

<div align="center">
  <img src="preview.gif" alt="Project Preview" width="100%" />
</div>

---

## 🎯 What Problem Does This Solve?

Students preparing for structured exams (like the Turkish MEB Senaryoları system) face a painful gap: exam questions follow predefined scenarios, but study materials are generic. Cross-referencing YouTube lecture transcripts against specific exam scenario matrices is a manual, error-prone process that takes hours.

**SuperArmor PDF Generator** collapses that process to under 5 minutes:

1. Upload the exam scenario image — Groq Vision OCR parses it into a structured topic matrix
2. Paste your YouTube transcript (from NotebookLM or any source)
3. Hit generate — the AI engineers a complete PDF study guide optimized for that exact exam scenario

The output isn't a generic summary. It's a precision-engineered document that identifies every trap zone, pre-programs reflexive answers, and gives you a zero-hour review table for the final 30 minutes before the exam.

---

## 👥 Who This Is For

- **Students** preparing for structured Turkish national exams (MEB scenario format)
- **Educators** who want to generate scenario-aligned study materials from lecture content
- **Developers** interested in serverless AI application architecture (zero backend, client-side PDF)
- **Anyone** who needs to convert raw transcript content into a structured, exam-ready document

---

## ⚡ Key Benefits

- **Zero backend:** The entire application runs in your browser — no server, no database, no installation
- **Groq-speed AI:** Llama 3.3 70B via Groq delivers the analysis in seconds, not minutes
- **Precision OCR:** Groq Vision parses exam scenario images directly — no manual data entry required
- **Trap-zone identification:** The AI doesn't just summarize — it finds the 85+ high-risk areas where exam marks are typically lost
- **Pedagogically structured output:** The PDF follows a proven 6-section structure, not a generic dump of information
- **Privacy by design:** Your Groq API key is stored only in your browser's `localStorage` — it never touches any intermediate server

---

## 🧠 The "Super Armor" Protocol

The generated PDF follows a strict, pedagogically optimized 6-section structure:

| Section | Content |
|---|---|
| 1. **Strategic Overview** | Exam scope, question distribution matrix, topic weights |
| 2. **Concept Mapping** | Critical formulas and core terminology in tabular format |
| 3. **Scenario-Aligned Q&A** | Anticipated questions matching the exam scenario with step-by-step reasoning |
| 4. **Trap Zones (Red Flags)** | 85+ high-risk areas where students typically lose marks |
| 5. **Reflex Strategies (Green Zones)** | Pre-programmed correct responses for predictable teacher patterns |
| 6. **Zero-Hour Review** | High-density condensed table for the final 30 minutes before the exam |

---

## 🛠️ Technical Architecture

```
SuperArmor PDF Generator (Fully Serverless)
│
├── Client-Side Core (Vanilla HTML + CSS3 + ES6 JS)
│   ├── No framework dependencies
│   ├── All logic runs in the browser
│   └── No build step required
│
├── AI Layer (Groq API — client-side calls)
│   ├── Primary: llama-3.3-70b-versatile
│   └── Fallbacks: llama3-70b-8192, mixtral-8x7b-32768
│
├── Vision OCR (Groq Vision API)
│   ├── Model: meta-llama/llama-4-scout-17b-16e-instruct
│   ├── Input: Exam scenario image upload
│   └── Output: Structured topic/code/question-count matrix
│
├── Document Engine (Client-Side)
│   ├── jsPDF — dynamic PDF rendering
│   ├── jsPDF-AutoTable — structured table generation
│   └── Custom styling: Navy headers, Red trap zones, Green reflex zones
│
└── Security
    ├── API key stored in localStorage only
    ├── Keys sent only to groq.com — no intermediate server
    └── No user data collected or transmitted
```

**Aesthetic Design of the Output PDF:**
- Headers: `#1a1a2e` (Deep Navy) — promotes focused reading
- Trap Zones: `#e94560` (Vibrant Red) borders with `#fff3f3` background
- Reflex Zones: `#1a6b3c` (Forest Green) borders with `#f0fff6` background
- Q&A Blocks: `#f0f8ff` (Ice Blue) — separates active problem-solving from passive review

---

## 🚀 Quick Start

No server. No npm. No setup.

```bash
git clone https://github.com/oguzemirtopuz/SuperArmor-PDF-Generator.git
cd SuperArmor-PDF-Generator
```

Simply open `index.html` in Chrome, Edge, Brave, or Firefox.

### Configure Your API Key

On Step 1 of the application, enter your free Groq API key.

Get one at: [console.groq.com/keys](https://console.groq.com/keys)

*(Your key is stored only in your browser's localStorage — never sent anywhere except directly to Groq)*

### Generate Your PDF

1. **Configure:** Input your Groq API key
2. **Upload:** Add the exam scenario image (processed via Groq Vision OCR)
3. **Paste:** Add your YouTube transcript or NotebookLM summary
4. **Validate:** Review and edit the parsed topic/question matrix
5. **Generate:** Trigger the AI pipeline — PDF downloads automatically

---

## 🗺️ Roadmap

- [ ] English-language exam format support
- [ ] Multiple scenario image upload (multi-topic exam)
- [ ] Custom section weighting (adjust trap zone count)
- [ ] Export to DOCX format
- [ ] Saved study guide history (IndexedDB)

---

## 🤝 Contributing

Contributions welcome. Priority areas:
- English and other language exam format templates
- Alternative PDF styling themes
- Additional AI model support

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/oguzemirtopuz">Oğuz Emir Topuz</a></sub>
  <br/>
  <sub>⭐ If this helped you nail your exam, star the repo.</sub>
</div>
