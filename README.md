<div align="center">

# María Serrano

**Analytics marketer.** MS in Marketing (analytics track) at UT Austin McCombs · Junior Marketing Director at Óberon TSI, Bogotá

*"I market the way I swim: with heart, and by the numbers."*

[**Marketing Job Search Finder (live)**](https://mariaserrano01.github.io/digitalportfolio/job-search-finder/) · [**mariaserrano.co**](https://mariaserrano.co) · [**LinkedIn**](https://www.linkedin.com/in/maria-camila-serrano-lopez/)

</div>

---

## 1 · Marketing Job Search Finder

[![Marketing Job Search Finder: the screen splits into analytical and strategic roles](job-search-finder/docs/shot-jobsearch.jpg)](https://mariaserrano01.github.io/digitalportfolio/job-search-finder/)

A single-page tool that answers one question for marketing job seekers: *which openings deserve my time?* Pick any country (United States first) and the screen splits into **analytical roles** (analytics, insights, growth, CRM, digital) and **strategic roles** (strategy, brand, operations, communications), each filtered by role type, work arrangement, job type, level, industry and pay.

| Section | What it does |
|---|---|
| **Job search** | 65 open roles in the United States and Colombia (verified November 21, 2026), explained card by card: what the job is, where it sits in marketing, requirements, what to study, how to approach it. |
| **Learn the areas** | The eight areas of marketing, grouped into analytical and strategic: the question each area answers, methods, tools, role types, where the jobs are, what to study. |
| **Dream Jobs** | A shortlist ranked 0–100 against the viewer's resume, interests and salary targets, with favorites, statuses, notes and CSV/JSON export. |

Anyone can bring their own profile: upload a resume (PDF, Word or text) for a keyword match against every posting, set salary targets per currency, add openings in any country, promote any opening to Dream Jobs and export the data. Everything runs in the browser; nothing is uploaded anywhere.

**Grounded in the MS in Marketing curriculum.** The role taxonomy, the "What to study" note on every opening, the "Master's courses that prepare you" list on every area and Dream Job, and the role-fit rating were written from the published curriculum of the UT Austin McCombs MS in Marketing, core and electives alike: Marketing Management, Financial Management, Statistics for Marketing, Marketing Analytics I–III, Data Analysis, Data Analytics & Dynamic Pricing, Brand & Growth Strategy, Design Thinking, Data Visualization & Storytelling, SQL, Experimental Design, Human Insights, Consumer Behavior, Market Data & Demand Modeling, Digital Marketing & Measurement, Marketing Channels, AI in Marketing, Clients, Consulting & Communication, Consumer Well-Being, The Role of Marketing in Societal Bias and the Marketing Intelligence Capstone. Only course titles and concepts appear here; no course materials and no personal data from the author's own search (salary targets, previous pay, visa notes, ratings) are in the repository.

**Stack:** one HTML file, vanilla JavaScript, HTML-bar charts with a colorblind-checked palette, light and dark mode, phone layout, no build step.
**Project:** [live page](https://mariaserrano01.github.io/digitalportfolio/job-search-finder/) · [project README](job-search-finder/README.md)

<details>
<summary>More screenshots</summary>

![Dream Jobs: ranked table, pay vs your minimum, skills the postings ask for](job-search-finder/docs/shot-dreamjobs.jpg)

![Learn the areas: the eight areas of marketing with their role types](job-search-finder/docs/shot-areas.jpg)

</details>

## 2 · mariaserrano.co

[**mariaserrano.co**](https://mariaserrano.co) is the long-form version of this profile, told as one story: *Water* (open-water swimming, Oceanman World Final 2024), *Work* (marketing at Óberon TSI: Oberon 360, LUNA and Oberon News), *Race* (the charity race created for Fundación Abraza un Sueño), *Approach* (a four-step, data-driven method for testing marketing ideas) and *Now* (the master's at McCombs, skills and goals). Documented in [`personal-website/`](personal-website/).

---

## 3 · Market Research Case: when the brand gives you no data

A team case for a marketing case competition at McCombs. The client, a heritage Western-boot brand, gave us no internal data, so we designed and fielded two original surveys (162 clean respondents, 512 conjoint choices) and ran seven methods in R: brand funnel, driver regression, choice-based conjoint, factor analysis + k-means segmentation, a randomized message A/B test, TURF and willingness-to-pay.

What the data said: the problem was reach, not appeal; the gate was identity, not price; and the shoppers most moved by heritage language were the least likely to buy. The recommendation was a fit-first entry experience, not a discount.

The folder holds the research design and the brand-free figures; the code is team work and is not published (walkthrough on request). Project: [`market-research-case/`](market-research-case/) · [project README](market-research-case/README.md)

---

## 4 · Loved or Punished: what athletes reward in gels and hydration drinks

[![Regression coefficients by attribute, for gels and hydration](loved-or-punished/figures/08_regression_coefficients.png)](loved-or-punished/)

My final project for AI and Data Analysis at McCombs, written as a memo for a marketing team. I took 84,769 Amazon reviews of energy gels and hydration drinks and asked what makes an endurance athlete love or punish a product. I tagged each review by what it talks about (stomach, cramps, texture, energy, flavor, price, recommendation, packaging), found the reviews that mention training or racing, and ran a regression for each segment in Python.

What the data said: in gels, the stomach and energy move the rating and flavor does not; in hydration, people reward a drink that stops cramps; gels and mass hydration drinks have different buyers (36.5% of gel reviews mention training, 1.7% of Gatorade's); and the biggest punishment is a leaking or damaged pack.

Memo and figures (the notebooks are not published; walkthrough on request): [`loved-or-punished/`](loved-or-punished/) · [project README](loved-or-punished/README.md) · [memo (PDF)](loved-or-punished/memo/Loved_or_Punished_memo.pdf)

---

## Repository map

```
digitalportfolio/
├── index.html                 Landing page for GitHub Pages
├── job-search-finder/         Marketing Job Search Finder
│   ├── index.html             The whole app, one file
│   ├── README.md              What it does, privacy, sample data
│   ├── sample-resume.txt      A resume to try the resume match with
│   └── docs/                  Screenshots
├── market-research-case/      Market research case (research design, figures)
│   ├── README.md              Research design, methods, findings, limitations
│   └── figures/               Seven brand-free charts
├── loved-or-punished/         Amazon reviews of gels and hydration drinks (memo, figures)
│   ├── README.md              Question, data, method, findings, limitations
│   ├── memo/                  The memo as a PDF
│   └── figures/               Eight charts
├── personal-website/          mariaserrano.co, documented
│   └── README.md
└── LICENSE                    All rights reserved
```

---

<div align="center">

Bogotá · Austin · [LinkedIn](https://www.linkedin.com/in/maria-camila-serrano-lopez/) · [mariaserrano.co](https://mariaserrano.co)

</div>

---

© 2026 María Camila Serrano López. All rights reserved. This repository is a portfolio showcase: you may view it, but you may not copy, reuse, modify or redistribute its code, text, figures, data or methods without written permission. See [LICENSE](LICENSE).
