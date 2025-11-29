# Convertify-Multi-Format-Engine

# 📂 Convertify (Multi-Format Engine)

<!-- BADGES -->
![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Aiogram](https://img.shields.io/badge/Aiogram-Async-blue?style=for-the-badge&logo=telegram&logoColor=white)
![PDF Tools](https://img.shields.io/badge/Tools-PDF2DOCX-orange?style=for-the-badge)
![Privacy](https://img.shields.io/badge/Privacy-100%25-green?style=for-the-badge&logo=lock)

> **Current Status:** ⚪ Archived (Source Code Only)
> **Processing Speed:** < 3s per MB

## ⚡ The Mission
Online file converters are slow, riddled with ads, and insecure. **Convertify** is a Telegram-based utility that performs complex file format transformations directly in the chat interface. It ensures **Zero-Knowledge Privacy**—files are processed in RAM and deleted immediately after conversion.

<img width="892" height="583" alt="image" src="https://github.com/user-attachments/assets/1831f91e-899d-4866-be49-41163d6d1842" />


## ⚙️ Core Capabilities (The Matrix)
*As seen in the control panel:*

### 📄 Document Operations
- **PDF ➔ DOCX:** Converts read-only PDFs into editable Word documents while preserving layout.
- **DOCX ➔ PDF:** Locks editable documents into professional standard PDFs.
- **PDF ➔ Markdown:** Extracts clean text for developers and documentation.

### 📊 Data & Visuals
- **PDF ➔ Excel:** Scrapes tables from PDFs and converts them into editable `.xlsx` spreadsheets.
- **PDF ➔ Images:** Renders PDF pages into high-quality JPG/PNG.
- **Images ➔ PDF:** Compiles multiple images into a single document.

<img width="1210" height="244" alt="image" src="https://github.com/user-attachments/assets/6391b952-fe97-402d-bf03-c9afbf7348df" />

---

## 🛠️ Technical Architecture

The bot uses a modular architecture to handle different file streams asynchronously.

**Libraries Used:**
- `pdf2docx` & `docx2pdf`: For core document transformation.
- `pandas` / `openpyxl`: For table extraction and Excel generation.
- `Pillow (PIL)`: For image manipulation.
- `Aiogram`: For handling concurrent user requests.


[python][aiogram][[asyncio][automatation][telegram-bot]
