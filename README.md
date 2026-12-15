# medipulse-pill-companion-for-patients-help
Offline-first mobile HealthTech app using smartphone camera, on-device AI, and local voice prompts to help chronic patients, older adults, and low-vision or low-literacy users identify pills, follow dosage schedules, and alert caregivers when doses are missed—built for iQOO Builders Cup.
# MediPulse: Offline Voice & Camera Pill Companion

**Track:** HealthTech — iQOO Builders Cup (India Edition)

## Overview
Millions of patients managing chronic conditions—especially older adults and people with low vision or limited literacy—miss doses or confuse look-alike pills when prescription labels are unclear or internet access is spotty. **MediPulse** is a mobile-first HealthTech app that uses the phone's camera and on-device AI to identify medication strips and tablets in real time, reading dosage instructions and reminders aloud in local languages using offline text-to-speech.

---

## Key Features
- **Real-Time Pill & Strip Recognition:** Uses the smartphone camera and lightweight on-device computer vision/OCR to identify tablets, blister packs, and dosage labels without cloud latency.
- **Multilingual Voice Guidance:** Converts dosage instructions, timing, and warnings into clear spoken audio in local Indian languages via on-device Text-to-Speech (TTS).
- **Offline-First Architecture:** Runs core vision and speech models locally on the device so medication checks work reliably in rural areas or low-connectivity zones while keeping health data private.
- **Caregiver Safety Alerts:** Sends automated reminders to the patient and notifies a designated family caregiver if a scheduled dose goes unconfirmed past a set window.

---

## Mobile Hardware & On-Device AI Stack
- **Camera & Sensors:** Continuous autofocus frame capture with flashlight/low-light assist for reading glossy blister packs.
- **On-Device Inference:** Quantized mobile vision + OCR models (e.g., TensorFlow Lite / ONNX Runtime / MediaPipe) optimized for smartphone NPU/DSP acceleration.
- **Voice & Accessibility:** Local TTS engine with high-contrast UI and large tap targets designed for low-vision and elderly users.
- **Local Storage:** Encrypted on-device medication schedule and adherence log (SQLite / Room) with optional lightweight SMS/push caregiver sync.

---

## Proposed Repository Structure
```text
medipulse-pill-companion/
├── README.md                 # Project overview, architecture & setup
├── docs/
│   ├── architecture.md       # On-device AI pipeline & offline data flow
│   └── pitch-deck.pdf        # Round 1 concept deck
├── mobile-app/               # Android / Flutter mobile client (Prototype)
└── models/                   # Quantized OCR & pill classification model configs
