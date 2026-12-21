<h1 align="center">MICS 2028 · Ashesi University</h1>

<p align="center">
  <b>MSc / MPhil Intelligent Computing Systems · Class of 2028</b><br>
  Sixteen engineers, researchers and builders from across Ghana, learning to put data science and AI<br>
  to work in secure, real-world systems. This org holds everything we build together.<br>
  <a href="https://asumics.online"><b>asumics.online</b></a>
</p>

<p align="center">
  <img alt="Members" src="https://img.shields.io/badge/members-16-1f4e79?style=flat-square">
  <img alt="Courses this semester" src="https://img.shields.io/badge/courses-5-1f4e79?style=flat-square">
  <img alt="Public repos" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Forgs%2FASU-MICS-2028&query=%24.public_repos&label=public%20repos&color=1f4e79&style=flat-square">
  <img alt="Semester" src="https://img.shields.io/badge/semester-Fall_2026-2e7d32?style=flat-square">
  <img alt="Graduating" src="https://img.shields.io/badge/graduating-2028-b03a2e?style=flat-square">
</p>

<p align="center">
  <a href="#the-programme">Programme</a> ·
  <a href="#what-we-do">What we do</a> ·
  <a href="#the-class">The class</a> ·
  <a href="#groups">Groups</a> ·
  <a href="#repositories">Repositories</a> ·
  <a href="#playbooks">Playbooks</a> ·
  <a href="#how-we-work">How we work</a>
</p>

---

## The programme

The [MSc/MPhil in Intelligent Computing Systems](https://ashesi.edu.gh/masters-in-intelligent-computing-systems/) is a two-year graduate programme at Ashesi University, Berekuso, Ghana. It trains computer science professionals to employ data science and artificial intelligence in engineering secure real-world systems, and it sits on three concentration areas:

| Concentration | Courses in the catalogue |
| --- | --- |
| **Software Engineering & Systems** | Software Engineering Essentials · Agile Methods · Software Measurement & Testing · Cloud Computing · Embedded Systems · Blockchain · Internet of Things |
| **Artificial Intelligence & Data Science** | Machine Learning & Data Science · Deep Learning · Natural Language Processing · Computer Vision · Autonomous Robotics |
| **Cybersecurity** | Cybersecurity Essentials · Security Architecture & Software Security · Security Management · Privacy-Preserving Systems · Cloud & IoT Security · AI & Security |

Everyone takes at least two courses from each concentration and goes deeper in one, then finishes with *Building Secure Intelligent Systems* (a team project course) and either an industry practicum (MSc) or a thesis (MPhil).

---

## What we do

Most of our courses run on **Prosits** (problem situations): Ashesi's problem-based learning format. Each Prosit is a multi-week brief set in a real Ghanaian or African context, worked on in a team of four to six, with a repo, a written report and a debrief or defence at the end. Everything below is Fall 2026.

| Code | Course | Teams | What we have built so far |
| --- | --- | :---: | --- |
| **ICS 530** | Software Engineering Essentials | 2 companies | Each "company" picks a product, writes a proposal, builds it with Scrum from 9 Nov to 18 Dec 2026 and presents at **ASERC** with a paper, slides and a live demo. [Nyansapo](https://github.com/ASU-MICS-2028/se-company-a-capstone) is building **Twɛn**, a virtual queue for outpatient clinics joinable by USSD, SMS or web; [Nkenten](https://github.com/ASU-MICS-2028/se-company-b-capstone) is Company B. |
| **ICS 534** | Cloud Computing | 3 teams | **Prosit 1 · AgroConnect:** offline-first farmer registration and extension services for rural Ghana. **Prosit 2 · HealthConnect Ghana:** offline-first health records, visits and referrals for community health workers, synced to an AWS event-driven backend. **Prosit 3 · SmartCity Accra:** IoT sensors, time-series storage, forecasting and alerting for the Accra Metropolitan Assembly. Terraform, auto-scaling, monitoring and cost control throughout. |
| **ICS 553** | Machine Learning Essentials | 4 groups | **Prosit 1:** where should Ghana's limited insecticide-treated bed nets go? DHS survey weighting, leakage-audited pipelines and district-level priority rankings. **Prosit 2 · NkwaPay:** responsible credit scoring for a mobile-money lender, trained on Kenyan loans, tested for transfer to Ghana, audited for fairness and regulation, shipped as a scoring service with plain-language reasons. **Capstone:** each group's own problem, e.g. weekly flood early warning for Ghana's 16 regions and next-day unhealthy-air warnings for Accra. |
| **ICS 554** | Natural Language Processing | 3 groups | **Prosit 1:** language models from scratch for **Ewe**, a low-resource Ghanaian language (n-gram with smoothing vs LSTM and transformer), plus adapting an open LLM to health and agriculture with LoRA. **Prosit 2:** a platform where a non-developer describes a backend in plain words and a team of LLM agents turns it into a running, tested API. **Prosit 3:** in progress. |
| **ICS 570** | Cybersecurity Essentials | 4 groups | **Lab 2:** a secure student-records portal with passkey (WebAuthn/FIDO2) sign-in, per-request server-side role and ownership checks, and an AES-256-GCM demo, with an evidence report of attack attempts and defences. |

The common thread: offline-first and low-connectivity design, low-resource languages, fairness and regulation, and infrastructure we can actually afford to run. We build for Ghana first.

---

## The class

Who we are, what we've published and what we're building this term are on the class site, **[asumics.online](https://asumics.online)**, with a full profile for each of us.

Each of us owns our own entry. To change yours, edit `data/people/<your-id>.json` in [asumics.online](https://github.com/ASU-MICS-2028/asumics.online) and open a pull request.

---

## Groups

Each course has its own teams, so everyone works with almost everyone over the semester. GitHub teams mirror these groups and grant write access to the matching repos.

| Course | Group | Members |
| --- | --- | --- |
| **ICS 530** Software Engineering | Company A · [Nyansapo](https://github.com/ASU-MICS-2028/se-company-a-capstone) | Eric · Henry B. · Joseph · Kobina · Liza · Micheal |
| | Company B · [Nkenten](https://github.com/ASU-MICS-2028/se-company-b-capstone) | Alice · Elise · Eugene · Germain · Henry O. · Isaac |
| **ICS 534** Cloud Computing | Group 1 · Upstream | Bernard · Germain · Liza · Mubarak |
| | Group 2 · Storm Surfers | Alice · Clifford · Eric · Henry B. · Isaac |
| | Group 3 · Highlanders | Elise · Eugene · Joseph · Perfect |
| **ICS 553** Machine Learning | Group 1 | Alice · Germain · Joseph · Liza |
| | Group 2 | Bernard · Eugene · Henry B. · Perfect |
| | Group 3 | Clifford · Eric · Kobina · Mubarak |
| | Group 4 | Elise · Henry O. · Isaac · Micheal |
| **ICS 554** NLP | Group 1 | Alice · Bernard · Eric · Joseph · Micheal |
| | Group 2 | Elise · Isaac · Kobina · Perfect |
| | Group 3 | Eugene · Henry B. · Henry O. · Liza |
| **ICS 570** Cybersecurity | Group 1 | Elise · Eugene · Joseph · Liza |
| | Group 2 | Alice · Germain · Isaac · Mubarak |
| | Group 3 | Clifford · Eric · Henry O. · Kobina |
| | Group 4 | Bernard · Micheal · Perfect |

---

## Repositories

Coursework repos are named `<course>-group-<n>-<assignment>`, for example `nlp-group-1-prosit-1` or `cs-group-3-assignment-1`. Software Engineering uses `se-company-<a|b>-capstone`.

| Prefix | Course | Assignments |
| --- | --- | --- |
| `se-` | ICS 530 Software Engineering Essentials | `capstone` |
| `cc-` | ICS 534 Cloud Computing | `prosit-1`, `prosit-2`, `prosit-3` |
| `mle-` | ICS 553 Machine Learning Essentials | `prosit-1`, `prosit-2`, `capstone` |
| `nlp-` | ICS 554 Natural Language Processing | `prosit-1`, `prosit-2`, `prosit-3` |
| `cs-` | ICS 570 Cybersecurity Essentials | `assignment-1` |

Shared: **[resources](https://github.com/ASU-MICS-2028/resources)** holds datasets, papers, tools and links we have found useful (Ashesi Data Repository, UG local-language speech data, and more). Contributions welcome by PR.

---

## Playbooks

**[playbooks](https://github.com/ASU-MICS-2028/playbooks)** is where to start when you need to do one of the jobs every group project has. Each is a prompt you paste into Claude Code (or another assistant), fill in, and let it run.

| When | Playbook |
| --- | --- |
| Day 1, before anyone writes code | [Set up the repo](https://github.com/ASU-MICS-2028/playbooks/blob/main/repo-setup.md): issues, PR templates, decision records, a secrets check and CI |
| Before the presentation | [Build the slide deck](https://github.com/ASU-MICS-2028/playbooks/blob/main/slide-deck.md): story first, its own palette, animations, speaker notes |
| Results are final, before hand-in | [Simplify the code](https://github.com/ASU-MICS-2028/playbooks/blob/main/simplification.md): less code, plain code, and proof no number changed |
| End of the project | [Write the README](https://github.com/ASU-MICS-2028/playbooks/blob/main/final-readme.md): turn your repo's README into its front page |
| Anything you write | [Writing rules](https://github.com/ASU-MICS-2028/playbooks/blob/main/WRITING.md): plain English, no AI tells |

Used one? Add your project to its log at the bottom with a PR, so the next group learns from it.

---

## How we work

- **Every task is a GitHub issue**, and most teams keep a plan per issue, a file per decision and a file per change (what changed, who was in charge, and how AI assistants were used).
- **Pull requests, not pushes to main.** Review rotates within a team so nobody rewrites another member's work unasked.
- **AI use is declared.** Each repo says which assistants were used and for what, in line with course policy.
- **Public by default, careful by default.** No secrets, no real personal data, no course handouts in the repos.
- **Ghana first.** Problems, data and users are local; the engineering has to work on a feature phone, a 2G connection and a small budget.
