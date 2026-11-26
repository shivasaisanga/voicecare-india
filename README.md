# 🩺 VoiceCare India

**Voice-first appointment booking, token check and triage for government Primary Health Centres (PHCs).**
Speak in Hindi, Telugu, Tamil, Kannada, English or a mix. No app maze, no typing in native scripts.

> Built for the Scaler × Flow hackathon, Round 2: *"Build a working voice-first prototype for India."*

## 🔴 Live demo
Open `index.html` (or the deployed link) in **Chrome / Edge / Android Chrome** and tap the mic.
No install, no build step, **no API keys, no secrets**.

## The problem
Patients (elderly, daily-wage workers, rural families) travel early and queue 3-4 hours for a PHC token. Booking apps need smartphones, registration and reading or typing in complex scripts.

## The solution
Tap the mic and speak naturally: *"Mujhe do din se bukhar hai, kal subah token milega kya?"*
The agent understands, asks only what is missing, books the nearest PHC with a free slot, and replies **by voice in the same language**, plus a visual token card and SMS preview.

## ✨ Features
- 🎤 Voice in / voice out (Web Speech API), 5 languages, auto language switch from script
- 🔀 Code-switching (Hinglish, Teluglish) keyword understanding
- 🧠 Slot filling: asks only for missing time (morning / afternoon)
- ✅ Low-confidence guard: below 70% ASR confidence it asks a **yes/no** verification
- 🚨 Emergency detection (chest pain, breathlessness, etc.) → "call 108", no booking
- 🩹 Rule-based triage: routine / priority / urgent tag on the token
- 💊 Free medicine stock lookup and token availability per PHC
- 🏥 Chooses the PHC with the shortest queue and open slots
- 🎫 Glassmorphism ticket card, simulated SMS, booking history (localStorage)
- ⌨️ Typing and sample-phrase fallback when the mic or browser is unsupported

## Architecture
```mermaid
flowchart LR
  U[👵 Patient speaks] --> ASR[Speech Recognition<br/>hi / te / ta / kn / en-IN]
  ASR --> C{Confidence ≥ 70%?}
  C -- No --> V[Yes / No re-verification] --> ASR
  C -- Yes --> NLU[Intent + symptom + slot extraction]
  NLU --> E{Emergency?}
  E -- Yes --> H[🚨 Call 108 advice]
  E -- No --> S{Time known?}
  S -- No --> Q[Ask morning or afternoon] --> ASR
  S -- Yes --> DB[(PHC slots and medicine stock)]
  DB --> B[Book nearest free slot + triage level]
  B --> TTS[Voice reply in same language]
  B --> T[🎫 Token card + SMS]
```

## Conversation flow
```mermaid
sequenceDiagram
  participant P as Patient
  participant A as VoiceCare Agent
  participant D as PHC Database
  P->>A: "Mujhe bukhar hai, doctor dikhana hai"
  A->>P: "Subah aana chahenge ya dopahar?"
  P->>A: "Subah"
  A->>D: reserve morning slot (nearest PHC)
  D-->>A: Token 15, Dr. Lakshmi Rao
  A->>P: Voice confirmation in Hindi
  A->>P: Token card + SMS
```

## Run locally
```bash
git clone https://github.com/shivasaisanga/voicecare-india
cd voicecare-india
python3 -m http.server 8000   # then open http://localhost:8000 in Chrome
```
Deploy free: GitHub Pages (Settings → Pages → main / root) or drag the folder to Vercel/Netlify.

## Impact
Reaches the 300M+ non-English-speaking citizens; target: >85% calls booked without human fallback, queue time from hours to under 20 minutes.

## Main risk and mitigation
Dialect or noise errors could mis-triage. Mitigations: confidence threshold + yes/no check, emergency-first rules, conservative triage, human fallback at the PHC.

## Roadmap
Toll-free IVR via Twilio/Exotel, WhatsApp voice notes, Bhashini/Whisper ASR for dialects, real HMIS/e-Sanjeevani integration, ASHA-worker mode.

## Tech
HTML, CSS, vanilla JS, Web Speech API (SpeechRecognition + SpeechSynthesis). PHC data is simulated.

## Author
Sanga Shiva Sai · [GitHub](https://github.com/shivasaisanga)
