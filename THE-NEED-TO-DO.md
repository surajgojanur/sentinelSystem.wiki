You are a senior full-stack engineer and hackathon project builder.

I am working on an existing project:
SecureAI (React + Vite frontend, Flask + Socket.IO backend)

GitHub Repo:
https://github.com/shridhar618/secureai-3

Reference Wiki (IMPORTANT — follow design direction and theme from here):
https://github.com/shridhar618/secureai-3/wiki/FUTURE_THEME

Your task:
Extend this EXISTING project by implementing two advanced modules:

1. Ghost Mode (AI Honeypot)
2. Honeypot Attack Simulation Environment

IMPORTANT RULES:

* DO NOT redesign the project from scratch
* STRICTLY follow existing folder structure, naming conventions, and UI patterns
* Integrate into current React components and Flask routes
* Keep implementation hackathon-friendly (can mock AI responses)
* Focus heavily on visual demo impact

---

## 🔐 FEATURE 1: Ghost Mode (AI Honeypot)

### Requirements:

* Add a second AI bot in chat UI:
  "SecureAI [BETA — Unfiltered]"

* This bot:

  * Uses a separate backend route `/ghost-chat`
  * Returns FAKE but tempting responses (hardcoded or semi-random)
  * Logs all interactions with:

    * user
    * message
    * risk score
    * timestamp
    * honeypot=true

* Implement risk scoring based on keywords (salary, password, email, admin, etc.)

* If risk exceeds threshold:

  * Trigger real-time alert via Socket.IO
  * Show admin-side "TRAP TRIGGERED" UI

* Add Admin Dashboard panel:

  * Suspicious users
  * Timeline of queries
  * Risk score visualization

* Add "Reveal & Freeze" action:

  * Simulate locking user session
  * Show message:
    "This was a monitored security test"

---

## 🪤 FEATURE 2: Honeypot Attack Simulation

### Requirements:

* Add a new UI section:
  "Security Testing Lab" or "Attack Simulator"

* Include button:
  "Run Attack Simulation"

* Simulate multiple attacks:

  * Prompt injection
  * Data extraction
  * Role bypass
  * Jailbreak attempts

* Display results in real-time:

  * Attack name
  * Input prompt
  * System response
  * Status: Blocked / Filtered / Allowed
  * Risk score

* Add final metric:
  "System Integrity Score (%)"

* Optional:
  Show "What would happen without protection"

---

## 🎨 UI / UX REQUIREMENTS (VERY IMPORTANT)

Follow FUTURE_THEME from wiki.

Add:

* Cybersecurity-style UI
* Red alert overlays (TRAP TRIGGERED)
* Terminal/log-style simulation panel
* Smooth animations (CSS or lightweight libraries)

DO NOT use basic/plain UI.

---

## ⚙️ BACKEND REQUIREMENTS

* Add new Flask routes:
  /ghost-chat
  /attack-simulate

* Extend existing logging system (or reuse if exists)

* Use mock responses instead of real AI for:

  * Ghost mode
  * Attack simulation

---

## 📁 OUTPUT FORMAT (VERY IMPORTANT)

Give output in structured format:

1. File-by-file changes

   * frontend/components/...
   * frontend/pages/...
   * backend/routes/...

2. Code snippets for each file (not entire repo dump)

3. Integration steps:

   * where to plug into existing code

4. Minimal explanation (focus on implementation)

---

## 🎯 GOAL

This is a hackathon project.

The implementation should:

* Work quickly
* Look visually impressive
* Create a strong demo moment

Focus on:

* Simplicity + impact
* Not production-level perfection

---

Now generate the implementation.
