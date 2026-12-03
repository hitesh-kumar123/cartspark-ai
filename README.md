# CartSpark ⚡

### Autonomous E-Commerce Listing Studio Powered by Google Gemma 2

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.111%2B-009688?logo=fastapi&logoColor=white)
![Google Gemma 2](https://img.shields.io/badge/Google-Gemma%202-4285F4?logo=google&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20Inference-000000)
![Render](https://img.shields.io/badge/Render-Ready-46E3B7?logo=render&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**CartSpark** is an AI-powered e-commerce studio built for independent artisans, Etsy sellers, Amazon FBA merchants, and Shopify/eBay store owners. Built with **Google Gemma 2**, **FastAPI**, and **Ollama**, it generates SEO-optimized listings, calculates unit economics and charm pricing, and drafts empathetic customer review responses—without per-token cloud API bills.

---

## 📌 Overview

Writing high-converting product titles, marketplace search tags, benefit-driven bullet points, and customer replies takes **15–30 minutes per product**. Cloud LLM APIs help, but introduce recurring token costs and expose sensitive supplier pricing and unreleased product specs to third-party servers.

**CartSpark** solves this by running on **Google's open-weight Gemma 2** (`gemma2:2b` via local Ollama) with a built-in **Edge Engine** fallback so the app works immediately out of the box:

- **$0 Marginal API Cost:** Unlimited listing, pricing, and review generations without token billing.
- **100% Data Privacy:** Product specs, wholesale COGS, and shipping margins stay on your infrastructure.
- **Zero-Setup Fallback:** Automatically detects local Ollama (`http://localhost:11434`) and seamlessly falls back to the built-in Gemma 2 Edge Engine when Ollama is unavailable.

---

## 🚀 Key Features

1. **Multi-Marketplace Listing Studio**
   - **Etsy Mode:** Artisan copy with story-driven descriptions and 13 comma-separated search tags.
   - **Amazon Mode:** Conversion-focused titles, 5 benefit-driven bullet points, and backend search tags.
   - **Shopify & eBay Modes:** Clean product specifications, structured descriptions, and platform-tuned titles.
   - **Formatted & Markdown Views:** Toggle between rich preview and raw Markdown, copy to clipboard, or download `.md` files.

2. **Price & Margin Optimizer**
   - Computes break-even base cost, estimated marketplace fees, net profit, and actual margin percentage from COGS, shipping, fee %, and target margin %.
   - Suggests retail **charm pricing** (e.g., `$29.95`) alongside Gemma 2 positioning insights.

3. **Customer Review Copilot**
   - Generates tailored, brand-safe responses for 1-star to 5-star reviews.
   - Automatically adapts between **Brand Advocacy** (4–5 stars) and **De-escalation & Resolution** (1–3 stars) with customizable tone.

4. **Studio UI & Local Catalog**
   - Obsidian dark-mode workspace with vector SVG icons, quick-load product presets (*Artisan Pour-Over*, *Leather Cardholder*, *Soy Candle*), and live title character / word counters.
   - Browser `localStorage` catalog (`cartspark_catalog`) to save listings locally and export the entire catalog to **CSV** in one click.

---

## 🛠️ Tech Stack

- **AI Model & Inference:** Google Gemma 2 (`gemma2:2b`), Ollama Local REST API (`http://localhost:11434`), and built-in Gemma 2 Edge Engine
- **Backend:** Python 3.11+, FastAPI, Uvicorn, Pydantic
- **Frontend:** Vanilla HTML5, CSS3 (Glassmorphism & CSS Custom Properties), Vanilla JavaScript
- **Deployment:** Render (`render.yaml` included)

---

## 📂 Project Structure

```text
cartspark-ai/
├── app.py                   # FastAPI server, Pydantic schemas, API routes & static mount
├── gemma_engine.py          # Ollama Gemma 2 client, Edge Engine fallback, pricing & review logic
├── requirements.txt         # Python dependencies
├── render.yaml              # Render web service configuration
├── DEV_POST_SUBMISSION.md   # Hacktoberfest challenge write-up
└── static/
    ├── index.html           # Studio UI layout (Listing, Pricing, Review, Catalog drawer)
    ├── css/
    │   └── style.css        # Obsidian dark-mode design system
    └── js/
        └── app.js           # Client state, presets, Markdown/CSV export & localStorage catalog
```

---

## 💻 Quick Start

### 1. Clone & Install
```bash
git clone https://github.com/hitesh-kumar123/cartspark-ai.git
cd cartspark-ai
pip install -r requirements.txt
```

### 2. (Optional) Enable Local Gemma 2 via Ollama
Install [Ollama](https://ollama.com/) and pull/run Gemma 2:
```bash
ollama run gemma2:2b
```
> **Note:** If Ollama is not running locally, CartSpark automatically uses its built-in **Gemma 2 Edge Engine** so every feature works right away.

### 3. Run the Server
```bash
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```
Open **`http://127.0.0.1:8000`** in your browser. Interactive FastAPI docs are available at **`http://127.0.0.1:8000/docs`**.

---

## 🔌 API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Health check endpoint (`{"status": "healthy"}`) |
| `GET` | `/api/status` | Reports Ollama connection status, available models, and active engine |
| `POST` | `/api/generate-listing` | Generates title, hook, bullets, description, and tags for a target platform |
| `POST` | `/api/calculate-pricing` | Computes suggested price, charm price, fees, net profit, and margin insight |
| `POST` | `/api/generate-review-reply` | Drafts a sentiment-aware customer service response to a product review |

---

## 🌐 Deploy to Render

CartSpark includes a pre-configured `render.yaml`:
1. Push or connect this repository to [Render](https://render.com).
2. Create a new **Blueprint** or **Web Service** using `render.yaml`, or configure manually:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `python -m uvicorn app:app --host 0.0.0.0 --port $PORT`
   - **Health Check Path:** `/health`

---

## 🏆 Hacktoberfest 2026
Built for the **Hacktoberfest Open-Source AI Challenge: Week 2 — Side Hustle** (*Overall Winner*, *Best Use of Gemma*, and *Best Use of Render* tracks).

---

## 📄 License
MIT License — open source for creators, artisans, and side hustlers.
