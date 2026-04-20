# Price Tracker

<p align="center">
  <img src="https://img.shields.io/badge/Status-Live-success?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Project-Price%20Tracker-0ea5e9?style=for-the-badge" alt="Project" />
  <img src="https://img.shields.io/badge/Company-DNA-f59e0b?style=for-the-badge" alt="Company" />
  <img src="https://img.shields.io/badge/Team-Ahsan%20Faizan%20%26%20Saad%20Salman-8b5cf6?style=for-the-badge" alt="Team" />
</p>

<p align="center">
  A professional web platform to monitor and compare product pricing in one place.
</p>

<p align="center">
  Built as a Python-based automation solution to extract real-time FMCG product data from multiple live websites across the KSA market, streamline database updates, and provide an interactive analytics dashboard for historical price-trend analysis and deep-dive market insights.
</p>

---

## 🌐 Live Website

- **Visit now:** https://price-tracker-murex.vercel.app

---

## 📌 Project Details

- **Project Name:** Price Tracker
- **Company:** DNA
- **Developed By:** Ahsan Faizan and Saad Salman
- **Type:** Full-Stack Web Application
- **Primary Use Case:** Tracking and comparing product prices across multiple retail sources

---

## ✨ Highlights

- 📊 Price monitoring and tracking
- 🔎 Product exploration and filtering
- ⚡ Fast and responsive experience
- 🌍 Live deployment for easy access

---

## 🧩 Core Specifications

- Multi-source product tracking and normalization
- Unified product catalog for easier comparison
- Advanced filter support:
  - Site
  - Category
  - Brand
  - Unit size
  - Pack size
- Search options:
  - Exact name search
  - Fuzzy/contains search
- Sort options for catalogue exploration
- Paginated product listing for scalable browsing
- REST API-driven frontend integration

---

## 🏗️ System Architecture

-**Architecture:** Pipe & Filter
- **Frontend:** React + Vite single-page application
- **Backend:** FastAPI service exposing REST endpoints
- **Database:** PostgreSQL for product and pricing data
- **Deployment:**
  - Frontend on Vercel
  - Backend on Render

---

## 🛠️ Tech Stack

### Frontend

- React 18
- Vite 5
- React Router DOM
- Axios
- Recharts
- Framer Motion
- Tailwind CSS
- Lucide React

### Backend

- FastAPI
- Pydantic
- Uvicorn
- psycopg2-binary
- SQLAlchemy
- pandas
- requests
- python-dotenv
- APScheduler

### Database

- PostgreSQL

---

## 🔌 API Overview

Key API capabilities include:

- Product catalogue retrieval with pagination
- Dynamic filter options for the UI
- Product history and search history endpoints
- Comparison and summary endpoints for dashboard insights

The backend serves JSON responses and is consumed by the frontend through environment-configured API URLs.

---

## 🗂️ Data Workflow

- Data is collected from multiple sources
- Products are standardized (names, categories, brands, units)
- Records are merged into a unified structure
- Unified data powers filtering, comparison, and reporting in the dashboard

---

## ⚙️ Deployment Configuration

### Frontend (Vercel)

- Build Tool: Vite
- Build Command: `npm run build`
- Output Directory: `dist`
- Required Environment Variable:
  - `VITE_API_URL` = backend base URL

### Backend (Render)

- Runtime: Python + Uvicorn
- Required Environment Variables:
  - `PGHOST`
  - `PGPORT`
  - `PGUSER`
  - `PGPASSWORD`
  - `PGDATABASE`

---

## 🔐 Security and Operations Notes

- Keep database credentials private and rotate them periodically
- Use environment variables for all secrets
- Keep production and development configurations separated
- Monitor backend logs for database connectivity and API health

---

## 🏢 Organization

Developed for **DNA** as part of a professional software project.

---

## 🧑‍💻 Team

- **Ahsan Faizan**
- **Saad Salman**

---
