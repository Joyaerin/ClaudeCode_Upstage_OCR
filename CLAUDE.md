# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

**영수증 지출 관리 앱 (Receipt Expense Tracker)** — a lightweight web application where users upload receipt images/PDFs, and **Upstage Vision LLM** automatically parses the content into structured expense JSON. No database; all data persists in a server-side `expenses.json` file.

**Status**: Specification-only. No source code exists yet. The PRD (`PRD_영수증_지출관리앱.md`) and program overview (`프로그램개요서_영수증_지출관리앱.md`) define the full spec. Sample receipt images for testing live in `images/`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React v18 + Vite v5 + TailwindCSS v3 + Axios |
| Backend | Python FastAPI v0.111 + LangChain v0.2 |
| OCR | Upstage Document AI (`document-digitization-vision`) via `langchain-upstage` |
| Image processing | Pillow / pdf2image (Base64 encoding before LLM call) |
| Storage | `backend/data/expenses.json` (append-only array) |
| Deployment | Vercel (frontend static build + backend serverless via `@vercel/python`) |

---

## Environment Variables

| Variable | Purpose |
|---|---|
| `UPSTAGE_API_KEY` | Upstage API key for Vision LLM OCR |
| `VITE_API_BASE_URL` | Backend API base URL (injected at frontend build time) |
| `DATA_FILE_PATH` | Path to `expenses.json` on the backend |

> **Vercel caveat**: serverless functions do not persist the file system across requests. For a working deployment, either use `localStorage` on the frontend, or deploy the backend to Railway/Render instead of Vercel.

---

## Planned Directory Structure

```
receipt-tracker/
├── frontend/
│   ├── src/
│   │   ├── pages/          # Dashboard, UploadPage, ExpenseDetail
│   │   ├── components/     # DropZone, ParsePreview, ExpenseCard, Badge, Modal, Toast
│   │   └── api/            # Axios instance (VITE_API_BASE_URL base URL)
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── main.py             # FastAPI app entry point
│   ├── routers/            # upload.py, expenses.py, summary.py
│   ├── services/           # ocr_service.py (LangChain+Upstage), storage_service.py
│   ├── data/
│   │   └── expenses.json
│   └── requirements.txt
├── vercel.json
├── images/                 # Sample receipts for manual OCR testing
└── CLAUDE.md
```

---

## Commands (once implemented)

**Backend**
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload          # dev server on :8000
```

**Frontend**
```bash
cd frontend
npm install
npm run dev                         # dev server on :5173
npm run build                       # production build → dist/
```

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/upload` | Upload receipt (multipart/form-data), returns parsed JSON |
| `GET` | `/api/expenses?from=&to=` | List all expenses, optional date filter |
| `DELETE` | `/api/expenses/{id}` | Delete an expense by UUID |
| `PUT` | `/api/expenses/{id}` | Update an expense |
| `GET` | `/api/summary?month=` | Totals and per-category stats |

---

## Expense Data Schema

```json
{
  "id": "uuid-v4",
  "created_at": "2025-07-15T14:30:00Z",
  "store_name": "이마트 강남점",
  "receipt_date": "2025-07-15",
  "receipt_time": "13:25",
  "category": "식료품",
  "items": [
    { "name": "신라면 멀티팩", "quantity": 2, "unit_price": 4500, "total_price": 9000 }
  ],
  "subtotal": 10800,
  "discount": 500,
  "tax": 0,
  "total_amount": 10300,
  "payment_method": "신용카드",
  "raw_image_path": "uploads/receipt_20250715_001.jpg"
}
```

---

## LangChain / OCR Flow

```
File upload → PIL/pdf2image → Base64
  → ChatUpstage (system: "JSON 형식으로만 응답", user: base64 image + extraction prompt)
  → LangChain Output Parser
  → append to expenses.json
```

The `ocr_service.py` should use `ChatUpstage` with model `document-digitization-vision` and a strict JSON-only system prompt.

---

## Vercel Deployment Config

```json
{
  "builds": [
    { "src": "frontend/package.json", "use": "@vercel/static-build" },
    { "src": "backend/main.py", "use": "@vercel/python" }
  ],
  "routes": [
    { "src": "/api/(.*)", "dest": "backend/main.py" },
    { "src": "/(.*)", "dest": "frontend/dist/$1" }
  ]
}
```

---

## Key Constraints

- File uploads: JPG, PNG, PDF only, max 10 MB
- Supported receipt languages: Korean and English only
- No auth / login (single-user personal project)
- OCR success target: ≥ 80% on Korean/English receipts, response within 10 seconds
