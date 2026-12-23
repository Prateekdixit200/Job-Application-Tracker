# 🚀 AI Job Search Workflow with Google Gemini

[![Author](https://img.shields.io/badge/Author-Prateek%20Dixit-1E3A5F?style=for-the-badge)](https://github.com/Prateekdixit200)
[![Powered by](https://img.shields.io/badge/Powered%20by-Google%20Gemini-4285F4?style=for-the-badge&logo=google-gemini&logoColor=white)](https://gemini.google.com/)
[![Workspace](https://img.shields.io/badge/Google-Sheets%20%7C%20Gmail%20%7C%20Chrome-34A853?style=for-the-badge)](https://workspace.google.com/)
[![License](https://img.shields.io/badge/Workflow-Free%20to%20Use-blue?style=for-the-badge)](#)

> **📄 Want the printable guide?**  
> To view or download the complete PDF version, **[click here to open the PDF](YOUR_PDF_LINK_HERE)** *(replace `YOUR_PDF_LINK_HERE` with your Google Drive or GitHub file link)*.

A practical, human-in-the-loop workflow that turns **Google Gemini**, **Chrome Skills**, **Google Sheets**, and **Gmail** into a personal job-search assistant—without hallucinating skills or losing control over what gets submitted.

---

## 🧭 Quick Navigation
- [Why This Workflow Works](#-why-this-workflow-works)
- [Step-by-Step Setup](#-step-by-step-setup)
- [Copy-Paste Prompts](#-copy-paste-prompts)
- [Job Application Tracker Schema](#-job-application-tracker-schema)
- [Best Practices](#-best-practices)
- [Author & Credits](#-author--credits)

---

## 💡 Why This Workflow Works
Instead of repeating your background in every new chat or manually copying job descriptions across 50 tabs, this setup connects four native tools into one repeatable loop:

1. **Chrome Skill (`chrome://skills/editor`)** — Keeps your exact resume, skills, and verified metrics grounded on every job listing.
2. **Gemini in Chrome (`Chrome if available`)** — Reads active, logged-in job portal tabs (LinkedIn, Naukri, Indeed, Workday, etc.).
3. **Google Sheets** — Acts as a live, structured application tracker.
4. **Gmail Connected App** — Checks confirmation emails and updates your tracker status automatically.

---

## 🛠️ Step-by-Step Setup

<details>
<summary><b>Step 1: Save Your Resume as a Reusable Chrome Skill</b> (Click to expand)</summary>

<br>

Open the Gemini side panel in Chrome and navigate to `chrome://skills/editor` (or click **Add skill**).

- **Name:** `reusable-job-search-skill`
- **Description:**
  > Analyzes job descriptions on LinkedIn, Naukri.com, Indeed, and company career portals (Barclays, American Express, Bank of America, Qualcomm, Deloitte, IBM, Capgemini, Virtusa, EY, Morgan Stanley, JPMorgan, Big 4, BCG) against my resume, scores the match, tailors bullet points without inventing skills, drafts a cover letter, and logs details to my Google Sheet tracker.
- **Instructions:** Paste your complete resume profile (education, skills, work experience, verified metrics, and projects) along with strict rules telling Gemini **never** to invent tools, numbers, or qualifications.
- **Toggle ON:** *Apply during relevant chats*.

</details>

<details>
<summary><b>Step 2: Configure Gemini Browser Settings</b> (Click to expand)</summary>

<br>

Go to `gemini.google.com` → **Browser Settings**:
- **Preferences:** Select **`Chrome if available`** so Gemini uses your local Chrome profile where you are already signed in to LinkedIn, Naukri, Indeed, and company career portals.
- **Permissions:** Set to **`Allow`** so Gemini can read and analyze open tabs smoothly.

</details>

<details>
<summary><b>Step 3: Build Your Live Google Sheet Tracker</b> (Click to expand)</summary>

<br>

1. Open a blank Google Sheet and rename it to **`Job Application Tracker`**.
2. Use the built-in **Gemini panel inside Sheets** to create a formatted table with dropdown status chips (`Shortlisted`, `Applied`, `Confirmed`, `Interview`).

</details>

---

## 📋 Copy-Paste Prompts

### 1️⃣ Batch Job-Search & Tailoring Prompt (Run in Chrome Side Panel)
Open 5–10 target job tabs, click into an active job posting, type `/reusable-job-search-skill`, and paste:

```text
/reusable-job-search-skill Analyze the job openings on my open tabs. Find up to 5-10 best-matching roles in India matching my resume profile (include international roles only if visa sponsorship is explicitly stated).

For each relevant role:
1. Score the match (1-10) with brief strengths and skill gaps.
2. Suggest tailored, ATS-friendly resume bullet edits without inventing skills.
3. Draft a concise cover letter (under 200 words).
4. Add the opportunity as a new row in my @Google Sheets "Job Application Tracker" (Company, Role, Job Link, Location, Match Score, Status, Date).

Stop and ask for my approval before submitting any application.
```

### 2️⃣ Gmail Confirmation Sync Prompt
After submitting a batch of approved applications, run this to update your tracker:

```text
@Gmail check for any new job application confirmation emails from the last 48 hours and update the Status and Date columns in my @Google Sheets "Job Application Tracker".
```

---

## 📊 Job Application Tracker Schema

| Column | Purpose |
| :--- | :--- |
| **Company** | Target organization name |
| **Role** | Exact job title from the portal |
| **Job Link** | Direct application URL |
| **Location** | Work location (India or visa-sponsored) |
| **Match Score** | 1–10 rating based strictly on verified resume alignment |
| **Status** | Dropdown chip (`Shortlisted`, `Applied`, `Confirmed`, `Interview`) |
| **Date** | Date logged or last updated |

---

## ✅ Best Practices Checklist

- [ ] **Run in small batches (5–10 roles):** Keeps browser sessions fast and prevents timeouts compared to asking for 100 roles at once.
- [ ] **Human-in-the-loop review:** Always review tailored bullet points, cover letters, and final application forms before clicking **Submit**.
- [ ] **Keep your skill updated:** Whenever you add a new project, metric, or certification to your resume, update `SKILL.md` in `chrome://skills/editor`.

---

## 👤 Author & Credits

Created by **Prateek Dixit**  
- GitHub: [@Prateekdixit200](https://github.com/Prateekdixit200)
- Printable PDF Guide: **[Click here to view the PDF](https://drive.google.com/file/d/1s8UTXsVx5IfsXhgDZaajDyQXlHsMtlDZ/view?usp=sharing)**

*If this workflow saved you time during your job search, consider giving this repo a ⭐!*
