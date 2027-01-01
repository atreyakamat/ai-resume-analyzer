# AI Resume Analyzer

Upload a resume and get written feedback, stronger bullet points and tips for passing applicant tracking systems (ATS). The app calls itself Glacier AI on screen.

## What it does

- Takes a PDF of up to 5 MB and reads the text from it.
- Sends the text to Google Gemini and returns:
  - overall feedback
  - rewritten bullet points
  - ATS tips
  - a rewritten summary

## Stack

Next.js 15, React, TypeScript, Tailwind CSS, `pdfjs` and the Gemini API.

## Run it

```bash
npm install
npm run dev     # http://localhost:3000
```

Set `NEXT_PUBLIC_GEMINI_API_KEY` in `.env.local`. That is the name the code reads today; `.env.example` still says `GEMINI_API_KEY`.

## Known gaps

- Next.js can include any variable starting with `NEXT_PUBLIC_` in browser code. Rename the key to a server-only name before hosting this publicly.
- The upload text mentions DOCX, but only PDF files are accepted.
