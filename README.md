<div align="center">

# 🌾 Krashak.AI — Farmer Voice Contact Center (`karzo`)

**UNESCO India–Africa Hackathon (AGRI12) — AI-based voice-assisted contact center and advisory portal for farmers.**

[![React](https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.2-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Alan AI](https://img.shields.io/badge/Voice-Alan_AI-2563EB?style=flat-square)](https://alan.app/)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

</div>

---

## 🎯 Problem Statement (AGRI12)

> An AI-based voice-assisted Contact Center for assisting farmers with agricultural queries. Farmers can log issues via phone calls, SMS, or web and receive automated voice guidance with actionable recommendations.

## ✨ Key Modules

| Feature | Path | Description |
|---|---|---|
| **Crop Recommendation** | `src/pages/crop` | Data-backed crop guidance tailored to farmer inputs |
| **Disease Prediction** | `src/pages/disease` | Plant disease diagnostics and mitigation advice |
| **Fertilizer Advisory** | `src/pages/fertilizer` | Nutrient and fertilizer recommendations |
| **SMS Support** | `src/pages/sms` | SMS query logging and response workflow |
| **Voice Assistant** | `src/pages/voice` | Voice-guided interaction powered by `@alan-ai/alan-sdk-web` |

## 🛠️ Tech Stack

- **Frontend:** React 18, React Router DOM 6, Create React App, Tailwind CSS 3
- **Voice & API:** `@alan-ai/alan-sdk-web`, `axios`
- **Design & Tooling:** Figma, Canva, Postman, Git

## 🚀 Getting Started

```bash
npm install
npm start
```

Open `http://localhost:3000` in your browser, or run `npm run build` for a production bundle.
