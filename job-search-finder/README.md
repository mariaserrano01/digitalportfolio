# Marketing Job Search Finder

A **marketing job finder**: pick any country (United States first) and the screen splits into **analytical roles** and **strategic roles**, each filtered by role type. Part of a marketing analytics portfolio. One HTML file, no build step, no framework, no server: everything runs in the browser.

**Live page:** https://mariaserrano01.github.io/digitalportfolio/job-search-finder/

## The three sections

1. **Job search.** Filter by **country** first (every country is listed; United States by default, Colombia in the sample), then the screen splits in two: **Analytical roles** (analytics, insights, growth, CRM, digital) and **Strategic roles** (strategy, brand, operations, communications), each with its own **role type** and area filter. Work arrangement (on-site, hybrid, remote), job type, level, industry, pay and skills apply to both sides. Every card explains what the job is, the requirements and, for the researched openings, where it sits in marketing, what to study and how to approach it. Below the split, KPI tiles and charts (openings by area, by role type, by work arrangement, by industry, pay ranges against your minimum) react to every filter. Any opening can be promoted to Dream Jobs with one click.
2. **Learn the areas.** The eight areas of marketing, grouped the same way. Analytical: Marketing Analytics, Consumer Insights & Market Research, Growth & Performance Marketing, CRM & Lifecycle Marketing, Product & Digital Marketing. Strategic: Marketing Strategy, Brand Management, Marketing Operations & Communications. Each card gives the question the area answers, what you do, methods, tools, the role types you will see in postings (clickable), where the jobs are and what to study.
3. **Dream Jobs.** A shortlist ranked with a Relevance score (0–100) built from your resume, your interests and your salary targets. Filters for country, track (analytical or strategic), area and role type, a detail view with the score breakdown, favorites, application status, 1–10 ratings, notes, CSV/JSON export, and charts (relevance of the top 15, published pay vs your minimum, the skills postings ask for colored by whether your resume has them, openings by area, role type and industry, your pipeline).

## Grounded in the MS in Marketing curriculum

What makes the tool more than a job board is the link to what a Master of Science in Marketing teaches. The role taxonomy, the **"What to study"** note on every opening, the **"Master's courses that prepare you"** list on every area and Dream Job, and the role-fit rating were written from the published curriculum of the UT Austin McCombs MS in Marketing:

| Term | Courses |
|---|---|
| **Summer** | Marketing Management · Financial Management · Statistics for Marketing |
| **Fall** | Marketing Analytics I · Data Analysis · Data Analytics & Dynamic Pricing · Brand & Growth Strategy · Design Thinking · electives: Clients, Consulting & Communication · Consumer Well-Being · Data Visualization & Storytelling · Experimental Design · Human Insights |
| **Spring** | Marketing Intelligence Capstone · Marketing Analytics II · Market Data & Demand Modeling · Consumer Behavior · Digital Marketing & Measurement · electives: AI in Marketing · Marketing Analytics III · Marketing Channels · The Role of Marketing in Societal Bias · SQL |

Each of the eight areas maps to the courses that prepare for it. For example, Marketing Analytics draws on Marketing Analytics I–III, Data Analysis, Statistics for Marketing, Data Visualization & Storytelling, SQL, Digital Marketing & Measurement and Market Data & Demand Modeling; Marketing Strategy draws on Marketing Management, Brand & Growth Strategy, Data Analytics & Dynamic Pricing, Financial Management, Market Data & Demand Modeling, Clients, Consulting & Communication and the Capstone. The full map is in the page's *How it works* section.

Only course titles and concepts appear in the repository: no course materials, slides, assignments, readings or names of instructors.

## Privacy by design

This public version was generated from a private dashboard by a build script that copies only whitelisted fields. It deliberately leaves out: the author's salary targets and previous pay, work-authorization and visa notes about the author, personal ratings, notes and application pipeline, and any internal identifiers. The salary targets in the page start empty for each viewer. Everything a viewer adds (resume, targets, openings) stays in their own browser and is never sent anywhere.

## Your profile and your data

- **Resume.** Upload a PDF, Word (.docx) or text file, or paste the text. The page scans it for the skills each posting asks for (its named tools plus a marketing, analytics and business skills lexicon) and shows a match percentage with the skills found and missing. The resume never leaves the browser, is kept in memory only and is gone on reload.
- **Salary targets.** A target and a minimum per currency: USD per year for the United States, COP per month for Colombia (other currencies appear when your openings use them). Every posting gets a Salary Match label against the pay the employer publishes; in Job search, "Hide below my minimum" uses the minimum.
- **My data.** Add your own openings (any marketing role, any country) and areas, hide the sample set, and export or import everything as one JSON file. Targets, openings, areas, favorites, statuses, ratings and notes are saved in this browser's local storage. Nothing is sent anywhere.

Light and dark mode, phone layout, keyboard-accessible, colorblind-checked chart palette.

## Sample data

`index.html` embeds a sample set: 65 open marketing roles in the United States and Colombia, plus a Dream Jobs tracker of 58 postings with open/closed status, found on job boards and the employers' own careers pages and verified on November 21, 2026; postings may have closed since. Dream Jobs fields: company, title (with the original title when the posting is in Spanish), official URL, requisition ID, location and arrangement, employment type, seniority, timing, industry, area and role type, published pay (currency, period, range, base vs total), the posting's own words on visa sponsorship, a paraphrased description, responsibilities, required and preferred qualifications and named tools. Descriptions are paraphrases, not posting text.

## Try it

Open `index.html`, click **Resume** at the top and drop in `sample-resume.txt` to see the resume match in action, then replace it with your own. Click **Add an opening** to add a posting of your own.

---

Built as a job-search portfolio project. The resume match is keyword-based and meant as a triage aid, not a judgment of anyone's qualifications. Pay marked as an estimate is an estimate, not the employer's figure.

---

© 2026 María Camila Serrano López. All rights reserved. This repository is a portfolio showcase: you may view it, but you may not copy, reuse, modify or redistribute its code, text, figures, data or methods without written permission. See [LICENSE](../LICENSE).
