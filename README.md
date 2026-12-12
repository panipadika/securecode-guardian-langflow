SecureCode Guardian — Hybrid Multi-Provider AI Agent

**Capstone Project — IBM SkillsBuild University Education x Hacktiv8 (AI Agent for Programming)**

- **Nama:** Pani Padika
- **NIM:** 19242553
- **Program Studi:** Sistem Informasi
- **Universitas:** Universitas Bina Sarana Informatika (UBSI) PSDKU Kota Tasikmalaya
- **Platform:** IBM Langflow Desktop

---

Project Overview

**Ringkasan Project**
**SecureCode Guardian** adalah aplikasi **Multi-Agent AI** berbasis **IBM Langflow Desktop** untuk mengaudit celah keamanan kode lintas bahasa pemrograman (**Python, PHP, JavaScript, dan Java**) secara otomatis serta menghasilkan kode perbaikan yang aman (*secure refactoring*).

Proyek ini menerapkan arsitektur **Hybrid Multi-Provider Routing** dengan dua Agent spesialis:
1. **Agent 1 — Security Auditor (`openai/gpt-oss-120b` via Groq)** dilengkapi tools `Web Search` dan `URL` untuk audit keamanan mendalam berbasis standar **OWASP Top 10**.
2. **Agent 2 — Refactor Engineer (`gemini-3.8-flash` via Google Generative AI)** untuk menyusun skor keamanan, tabel tingkat risiko (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`), kode *secure refactoring* berkomentar, dan checklist pencegahan.

### Problem Statement
Mahasiswa IT dan developer pemula sering menulis kode fungsional tanpa menyadari celah keamanan kritis seperti SQL Injection, XSS, Command Injection, *hardcoded API key*, atau *weak password hashing*. Audit kode secara manual membutuhkan keahlian keamanan siber yang mendalam dan waktu lama, sementara penggunaan satu model AI generik dengan prompt sederhana sering menghasilkan analisis yang dangkal, format tidak konsisten, dan rentan terkena batas kuota token (*rate limit*).

### Target Users
- Mahasiswa Sistem Informasi / Informatika
- Junior Software Developer & Freelance Programmer
- Peserta bootcamp atau praktikum pemrograman yang ingin memastikan keamanan kode sebelum *deployment*

---

## 🏗️ Arsitektur Multi-Agent (Hybrid Multi-Provider)

```text
 [ URL ] ───────(Tools)──┐
                         ├──▶ [ Agent 1: Security Auditor ]
 [ Web Search ] (Tools)──┘      Model: openai/gpt-oss-120b (Groq)
                                Chat History: 2
 [ Chat Input ] ─(Input)────▶   │
                                ▼ (Response -> Input)
                              [ Agent 2: Refactor Engineer ]
                                Model: gemini-3.8-flash (Google)
                                Chat History: 2
                                │
                                ▼ (Response)
                              [ Chat Output ]
```

### Kelebihan Arsitektur Dual-Model Spesialis
- **Spesialisasi Tugas (*Separation of Concerns*):** Analisis keamanan berat + *tool calling* OWASP ditangani model `120B` di Groq, sementara penulisan kode perbaikan & laporan panjang ditangani `gemini-3.8-flash`.
- **Distribusi Beban API:** Memisahkan request ke 2 provider (Groq & Google) mencegah *bottleneck* dan risiko *rate limit* pada satu penyedia API.
- **Output Utuh Tanpa Terpotong:** Kapasitas *output token* `gemini-3.8-flash` yang luas memastikan tabel audit dan kode perbaikan tampil lengkap.
- **Efisiensi Token:** Parameter `Number of Chat History = 2` pada kedua Agent menjaga konsumsi token tetap rendah di bawah batas TPM (*Tokens Per Minute*).

---

##  Prompt Architecture (3-Layer & Iterasi)

### 1. Prompt Layering (3-Layer Structure)
Setiap Agent dibangun menggunakan 3 lapisan instruksi:
- **Layer 1 — Role & Context:** Identitas peran spesialis (*Senior Application Security Auditor* & *Senior Software & Security Engineer*) serta acuan standar OWASP Top 10.
- **Layer 2 — Task & Requirements:** Tugas terukur (deteksi celah, klasifikasi `CRITICAL/HIGH/MEDIUM/LOW`, verifikasi OWASP via `Web Search`, meneruskan kode asli secara utuh, lalu membuat skor 1–10, tabel risiko, kode perbaikan berkomentar, dan 3 checklist *best practice*).
- **Layer 3 — Constraints & Output:** Format Markdown terstruktur berbahasa Indonesia yang jelas dan suportif, kode bebas *syntax error*, mengganti *hardcoded secret* dengan *environment variable*, serta *syntax highlighting* sesuai bahasa pemrograman.

### 2. Iterasi Prompt & Arsitektur (*Targeted Refinement*)

| Iterasi | Perubahan yang Dilakukan | Masalah / Evaluasi Sebelumnya | Hasil Setelah Perbaikan |
| :--- | :--- | :--- | :--- |
| **Iterasi 1 (Baseline)** | 1 Agent dengan prompt sederhana | Hasil terlalu umum, tidak ada klasifikasi risiko, struktur output tidak konsisten | Jadi acuan awal untuk perbaikan terarah |
| **Iterasi 2 (Multi-Agent + 3-Layer)** | Memecah jadi 2 Agent berantai + menerapkan Prompt 3-Layer + meneruskan kode asli utuh ke Agent 2 | 1 Agent kewalahan mengerjakan audit sekaligus refactoring rapi | Output terstruktur (skor, tabel risiko, kode aman) dan konsisten lintas bahasa |
| **Iterasi 3 (Hybrid Multi-Provider)** | Memindahkan Agent 2 dari `qwen/qwen3.8-27b` (Groq) ke `gemini-3.8-flash` (Google) | Terkena `RateLimitError` OTPM 1.000 token pada model Qwen free tier Groq | Output kode perbaikan & laporan tampil penuh tanpa terpotong |
| **Iterasi 4 (Optimasi Memori)** | Mengatur `Number of Chat History = 2` pada Agent 1 & Agent 2 | Pengujian beruntun lintas bahasa menumpuk history default (`100`) hingga kena error `TPM Limit 8000` di Groq | Token per request turun drastis dan pengujian beruntun berjalan stabil |

---

##  Hasil Pengujian Multi-Bahasa
`SecureCode Guardian` telah diuji pada 4 bahasa pemrograman dengan celah OWASP Top 10:
- **Python:** SQL Injection, Hardcoded API Key, Plaintext Password
- **PHP:** SQL Injection, Reflected XSS, Weak Hashing (`md5`), Hardcoded DB Password
- **JavaScript (Frontend / Node.js):** DOM XSS (`innerHTML`), Code Injection (`eval`), Command Injection, Path Traversal
- **Java (JDBC):** SQL Injection (`Statement`), Hardcoded JWT Secret, Sensitive Error Exposure

---

##  Screenshots

### Canvas Arsitektur Langflow
![Canvas Architecture](screenshots/01-canvas-architecture.png)

### Hasil Pengujian di Playground
![Playground Test Python](screenshots/03-playground-python.png)
![Playground Test PHP](screenshots/04-playground-php.png)

---

##  Cara Menjalankan Flow Ini
1. Install dan buka **IBM Langflow Desktop**.
2. Import file `SecureCode-Guardian.json` ke project Langflow.
3. Konfigurasi **Model Providers**:
   - **OpenAI Compatible (Groq):** Base URL `https://api.groq.com/openai/v1` + Groq API Key (pilih `openai/gpt-oss-120b` di Agent 1).
   - **Google Generative AI:** Google AI Studio API Key (pilih `gemini-3.8-flash` di Agent 2).
4. Buka **Playground**, tempel potongan kode yang ingin diaudit, lalu kirim.
