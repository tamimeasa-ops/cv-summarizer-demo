# CV Summarizer: Demo

A static demo of an AI tool I built during my Tamheer training at the Ministry of Education (General Department of HR Operations, Recruitment).

**Live demo:** https://tamimeasa-ops.github.io/cv-summarizer-demo/

> All names, organizations, universities and numbers in this demo are fictional and do not belong to any real person or entity.

## The problem

Summarizing candidate CVs by hand took time, and every summary came out in a different format. I wanted one consistent summary per candidate, ready to present.

## What the tool does

- Upload candidate CVs and get a structured summary: qualifications, experience and skills.
- Export the summaries as PowerPoint slides on a fixed template, grouped by sector.
- Suggest the best-fit departments for each candidate based on their career history.
- Keep a candidate database with search, filters and side-by-side comparison.
- Show a statistics dashboard and import/export candidates with Excel.

## How the full version works

1. The CV text is extracted.
2. Personal identifiers (name, ID number, phone, email) are replaced with tags locally, before anything leaves the device.
3. Only the redacted text is sent to an AI model through an API, with a prompt that defines a fixed output format.
4. The tool searches a knowledge base of the departments' guide and job descriptions to find the best-fit departments for the candidate.
5. The name is linked back to the summary, and the result is exported to PowerPoint.

I didn't train a model from scratch. My work was the prompt design, the output structure, the department matching and the PowerPoint generation.

## About this demo

- One HTML file. No server and no internet connection needed.
- Any uploaded file is replaced with fixed sample data.
- Data is saved only in your browser (localStorage).
- Semantic search and real AI summaries are not available in this static version.

## Tech

- **Demo:** HTML, CSS, JavaScript, JSZip (PowerPoint export), SheetJS (Excel)
- **Full version:** Python, Flask, AI model API

## Run it locally

Download `index.html` and open it in any browser.

---

Built by Tamim Almutairi · [LinkedIn](https://www.linkedin.com/in/tamim-al-mutairi-40698836b/)
