# Summarize.ai

**A web app that turns long English or Hindi text, or an entire Excel sheet of stories, into short summaries in one click.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-4-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![SheetJS](https://img.shields.io/badge/SheetJS-xlsx-217346?logo=microsoftexcel&logoColor=white)
![RapidAPI](https://img.shields.io/badge/RapidAPI-NLP_APIs-0055DA)

![English Summarizer](docs/screenshots/english.png)

---

## ⚡ At a glance

| | |
|---|---|
| **What it does** | Shortens long text while keeping the key sentences |
| **Languages** | English and Hindi |
| **Input types** | Pasted text, or an `.xlsx` / `.xls` file for bulk processing |
| **Output** | Summary on screen (copy with one click), or a downloadable Excel file |
| **Type** | Front-end web app (React) that calls NLP APIs |

---

## 🧩 Features

| Feature | Route | What happens |
|---|---|---|
| **English Summarizer** | `/` | Paste 500+ characters → get a summary about 40% of the original length |
| **Hindi Summarizer** | `/hindi` | Paste Hindi text → translated, summarized, and translated back to Hindi |
| **Data-Set (Excel) Summarizer** | `/app` | Upload a sheet of stories → every row is summarized → download `outputData.xlsx` |

<table>
  <tr>
    <td><img src="docs/screenshots/hindi.png" alt="Hindi Summarizer" /></td>
    <td><img src="docs/screenshots/bulk-excel.png" alt="Excel bulk summarizer" /></td>
  </tr>
  <tr>
    <td align="center">Hindi Summarizer</td>
    <td align="center">Excel bulk summarizer</td>
  </tr>
</table>

---

## 🔍 How it works

### English
```mermaid
flowchart LR
    A[English text<br/>500+ chars] --> B[Text Analysis API<br/>extractive summary, 40%] --> C[Summary + copy button]
```

### Hindi
Summarization models work best in English, so Hindi text takes a round trip through translation:

```mermaid
flowchart LR
    A[Hindi text] --> B[Translate<br/>Hindi → English] --> C[Summarize<br/>40%] --> D[Translate<br/>English → Hindi] --> E[Hindi summary]
```

### Excel (bulk)
```mermaid
flowchart LR
    A[Upload .xlsx] --> B[SheetJS parses rows<br/>Title = col B, Story = col C]
    B --> C[For each story:<br/>translate → summarize 60% → translate back]
    C --> D[Results re-sorted<br/>to original row order]
    D --> E[Download outputData.xlsx<br/>Story · Summary]
```

- Rows are processed in parallel, with a short delay between calls to stay inside the API's rate limit.
- Results come back out of order, so they are re-sorted to match the original sheet before download.

---

## 🛠️ Tech stack

| Layer | Tools |
|---|---|
| UI | React 18, React Router 6, Tailwind CSS, Flowbite, Material UI icons |
| Build | Vite 4, ESLint |
| File handling | SheetJS (`xlsx`): reads the uploaded sheet in the browser and writes the output file |
| NLP | RapidAPI **Text Analysis** (summarization) and **Text Translator** (Hindi ⇄ English) |

---

## 🚀 Run it locally

**Prerequisites:** Node.js 18+ and a free [RapidAPI](https://rapidapi.com) key subscribed to the *Text Analysis* and *Text Translator* APIs.

```bash
git clone https://github.com/Vishwadeep08/summarize-ai.git
cd summarize-ai
npm install

cp .env.example .env        # then paste your key into .env
npm run dev                 # opens on http://localhost:5173
```

`.env`
```
VITE_RAPIDAPI_KEY=your_rapidapi_key_here
```

### Excel input format
| A | B (Title) | C (Story) |
|---|---|---|
| 1 | Headline one | Long text to summarize… |
| 2 | Headline two | Long text to summarize… |

The first row is treated as the header.

---

## 📁 Project structure

```
src/
├── App.jsx              # Routes: /, /hindi, /app
├── EnglishSum.jsx       # English summarizer page
├── HindiSum.jsx         # Hindi pipeline: translate → summarize → translate
├── ExcelSummarizer.jsx  # Bulk Excel upload, processing and download
├── Navbar.jsx           # Top navigation
└── backend.js           # Early Node CLI prototype for reading Excel files
```

---

## ⚠️ Known limitations

- API calls run in the browser, so the key is visible in network requests. A small backend proxy would hide it.
- Quality depends on the third-party summarization and translation APIs; the translation round trip can lose nuance in Hindi.
- Free RapidAPI plans have request limits, so very large sheets can hit them.
- Minimum input length is 500 characters for the text summarizers.

## 🗺️ Roadmap

- [ ] Move API calls behind a Node/Express proxy
- [ ] Add a progress bar for bulk Excel jobs
- [ ] Let users pick the summary length
- [ ] Try a native Hindi summarization model to skip the translation step
- [ ] Deploy a live demo

---

## 👤 Author

**Vishwadeep Almore** · [GitHub](https://github.com/Vishwadeep08)
