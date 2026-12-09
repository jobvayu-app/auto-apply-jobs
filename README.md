<p align="center">
  <a href="https://jobvayu.com/?utm_source=github&utm_medium=readme&utm_campaign=auto_apply_jobs"><img src="docs/images/jobvayu-logo-128.png" width="96" height="96" alt="JobVayu logo"></a>
</p>

<h1 align="center">JobVayu: Auto Apply for Jobs on LinkedIn, Naukri & Indeed</h1>

<p align="center">
  <b>Free Chrome extension for job application automation.</b><br>
  Opens each job, checks the match, answers the screening questions and fills every page,<br>then waits for your OK before it submits.
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/lndgpkegiegcacfmbcilnhiphkpoegnj"><img alt="Add to Chrome, free" src="https://img.shields.io/badge/Add%20to%20Chrome-free-ea580c?logo=googlechrome&logoColor=white"></a>
  <a href="https://jobvayu.com/guide/?utm_source=github&utm_medium=readme&utm_campaign=auto_apply_jobs"><img alt="User guide" src="https://img.shields.io/badge/User%20guide-jobvayu.com-e11d48"></a>
  <a href="https://www.youtube.com/watch?v=SRsFh3aCQNU"><img alt="Watch the 1-minute video" src="https://img.shields.io/badge/Video-1%20minute-red?logo=youtube&logoColor=white"></a>
</p>

<p align="center"><img src="docs/images/jobvayu-auto-apply-hero.jpg" width="820" alt="JobVayu Chrome extension auto applying to jobs on LinkedIn, Naukri and Indeed"></p>

---

## What is JobVayu?

**JobVayu** is a Chrome extension that **auto applies to jobs** on **LinkedIn Easy Apply**, **Naukri** and **Indeed**, and **autofills job application forms** on company career sites (Workday, Greenhouse, Lever, iCIMS). You save your profile and resume once. JobVayu then:

1. opens each job in your search results;
2. checks the **job match score** against your titles, skills and experience;
3. fills every page of the application and answers the screening questions (notice period, current and expected CTC, years per skill, yes/no);
4. **submits, or waits for your review** if you switch on *Review before submit*.

It runs **inside your own Chrome**, logged in as you. There's no password to hand over and no server logging in for you, and your profile, resume and answers stay in your browser.

> **No coding needed.** Unlike most auto apply bots on GitHub, you don't install Python, drivers or a config file. Install it from the Chrome Web Store and start. This repository holds the user documentation, FAQ and feedback for JobVayu. The extension itself is installed from the [Chrome Web Store](https://chromewebstore.google.com/detail/lndgpkegiegcacfmbcilnhiphkpoegnj).

## Features

| | Feature | What it does |
|---|---|---|
| ⚡ | **LinkedIn auto apply** | LinkedIn Easy Apply automation: job match score, every step filled, submit or review. Works on LinkedIn in English in any country. |
| 🤖 | **Naukri auto apply** | Applies through Naukri's apply flow and **answers the recruiter chatbot**. Naukri profile refresh keeps your profile "updated today". India. |
| 🧾 | **Indeed auto apply** | Completes Indeed **"Easily apply"** jobs: contact details, employer questions, resume. Indeed India and country sites in English. |
| 🎓 | **Internship auto apply (Beta)** | Students and new graduates: applies to internships on LinkedIn, Indeed and Naukri, **answering as a student** (year, stipend, start date). |
| 🏛️ | **Company Jobs + Autofill** | Searches company career sites; one-click **job application autofill** on Workday, Greenhouse, Lever, iCIMS and most careers pages. |
| 🧠 | **Smart answers that learn** | Answers from your profile and a personal answer bank. Any new question is asked once and remembered. |
| ✨ | **AI answers & cover letters (optional)** | Bring your own key: ChatGPT, Claude, Gemini, Groq (free tier) and 16 more, or a local model (Ollama, LM Studio). |
| 🛡️ | **Account Safety Guard** | Human pace (Breeze / Gust / Storm), hourly and daily limits per site, automatic pause on warnings. |
| 📧 | **Recruiter Email Finder** | Picks out recruiter emails from LinkedIn hiring posts. |
| 📊 | **Dashboard** | History of every application with status and skip reason; CSV export. Daily schedule on paid plans. |

## Quick start: auto apply for jobs in 10 minutes

1. **Install:** [Add JobVayu to Chrome](https://chromewebstore.google.com/detail/lndgpkegiegcacfmbcilnhiphkpoegnj) and pin it to the toolbar.
2. **Profile:** open *Dashboard → Profile* and upload your resume (PDF/Word). It is read inside your browser and fills your profile.
3. **Answers:** add notice period, current/expected CTC, experience per skill and preferred locations once.
4. **Start:** open LinkedIn, Naukri or Indeed, click the site in the JobVayu popup, search your job title and press **Start automatic apply**.
5. **Review:** keep *Review before submit* on for your first runs.

<p align="center"><img src="docs/images/jobvayu-popup-dashboard.jpg" width="760" alt="JobVayu popup with one-click auto apply buttons for LinkedIn, Naukri, Indeed and Company Jobs"></p>

## Guides

- [LinkedIn auto apply](docs/linkedin-auto-apply.md): Easy Apply automation, step by step
- [Naukri auto apply](docs/naukri-auto-apply.md): chatbot answers, daily limit, profile refresh
- [Indeed auto apply](docs/indeed-auto-apply.md): "Easily apply" jobs
- [Internship auto apply](docs/internship-auto-apply.md): for students and new graduates
- [Is auto apply safe?](docs/safety.md): account safety and where your data goes
- [FAQ](docs/faq.md)
- Full user guide on the website: **https://jobvayu.com/guide/**

## Auto apply bot vs JobVayu extension

Many people search for a *LinkedIn auto apply bot* or a *job application bot on GitHub*. Here's how JobVayu differs from a typical script:

| | Typical Python bot | JobVayu |
|---|---|---|
| Setup | Python, browser drivers, config file | Install from the Chrome Web Store |
| Your password | Often stored in a config file | Never asked; you're already logged in |
| Where it runs | A separate automated browser | Your own Chrome, on the real job pages |
| Safety limits | Up to you | Account Safety Guard: pace, hourly/daily caps, pause on warnings |
| Review before submit | Rarely | One switch |
| Naukri chatbot | Rarely | Yes |
| Updates when sites change | You fix the code | Updated automatically by Chrome |

## Plans

- **Free:** 5 applications a day, every day. No account, no card.
- **Paid keys:** from a 1-day pass. No daily limit from JobVayu (each job site's own limits apply), plus the daily schedule. One-time payment, no auto-renew. See **[jobvayu.com plans](https://jobvayu.com/#buy)**.

## Privacy

Your profile, resume and saved answers stay **in your browser**. Only the licence key is checked online. Read the [privacy policy](https://jobvayu.com/privacy/).

## Feedback and support

- 🐞 Found a problem or have a feature idea? [Open an issue](../../issues/new/choose). Please **don't paste your resume, phone or email** in an issue.
- 📧 Support: support@JobVayu.com
- 🌐 Website: https://jobvayu.com · ▶️ YouTube: https://www.youtube.com/@JobVayu · LinkedIn: https://www.linkedin.com/company/jobvayu

## Articles

<!-- After each Medium article is published, add its link here -->
- [How to Auto Apply for Jobs on LinkedIn, Naukri and Indeed in 2026](https://medium.com/@jobvayu/how-to-auto-apply-for-jobs-on-linkedin-naukri-and-indeed-in-2026-6d1b7a2fd286) (Medium)
- *Naukri Auto Apply: How to Apply to Naukri Jobs Automatically (and Safely)* (Medium)
- *Internship Auto Apply: A Student's Guide* (Medium)
- *Auto Apply Job Bots on GitHub vs a Chrome Extension: Which Is Safer?* (Medium)

---

<sub>JobVayu is an independent tool and is not affiliated with LinkedIn, Naukri.com, Indeed or Google. Use automation responsibly and follow each job site's terms.</sub>
