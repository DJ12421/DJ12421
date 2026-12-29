<div align="center">
  <a href="https://dj12421.github.io/"><img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:140D28,45:38206A,100:7C3AED&amp;height=220&amp;section=header&amp;text=Dhruv%20Jain&amp;fontColor=F5F3FF&amp;fontSize=58&amp;fontAlignY=38&amp;animation=fadeIn" alt="Dhruv Jain"></a>
  <a href="#about"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=600&amp;size=21&amp;pause=1200&amp;color=A78BFA&amp;center=true&amp;vCenter=true&amp;width=620&amp;lines=Software+Engineering;Applied+AI+%26+Computer+Vision;Full-Stack+Product+Development" alt="Software engineering, applied AI and computer vision, full-stack product development"></a>
</div>

<p align="center">
  <a href="https://www.pes.edu/"><img src="https://img.shields.io/badge/B.Tech-Computer_Science-4C1D95?style=flat-square&amp;labelColor=18112B" alt="B.Tech in Computer Science"></a>
  <a href="https://www.pes.edu/"><img src="https://img.shields.io/badge/PES_University-5B21B6?style=flat-square" alt="PES University"></a>
  <a href="https://in.linkedin.com/in/d16r7v-17a8n"><img src="https://img.shields.io/badge/Bengaluru-India-4338CA?style=flat-square&amp;labelColor=18112B" alt="Bengaluru, India"></a>
</p>

<p align="center">
  <a href="https://dj12421.github.io/"><img src="https://img.shields.io/badge/Portfolio-6D28D9?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://in.linkedin.com/in/d16r7v-17a8n"><img src="https://img.shields.io/badge/LinkedIn-4338CA?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://github.com/DJ12421"><img src="https://img.shields.io/badge/GitHub-211633?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub"></a>
</p>

<p align="center">
  <a href="https://github.com/DJ12421"><img src="https://komarev.com/ghpvc/?username=DJ12421&amp;label=Profile%20views&amp;color=6d28d9&amp;style=flat-square" alt="Profile views"></a>
  <a href="https://github.com/DJ12421?tab=followers"><img src="https://img.shields.io/github/followers/DJ12421?style=flat-square&amp;label=Followers&amp;color=5B21B6&amp;labelColor=18112B" alt="GitHub followers"></a>
  <a href="https://github.com/DJ12421?tab=repositories&amp;sort=stargazers"><img src="https://img.shields.io/github/stars/DJ12421?style=flat-square&amp;label=Stars%20earned&amp;color=4338CA&amp;labelColor=18112B" alt="Stars earned across GitHub repositories"></a>
</p>

---

## About

I'm Dhruv Jain, a computer science undergraduate at PES University in Bengaluru. I build software across browser, desktop, and research prototypes, with a focus on applied AI, full-stack development, and product engineering.

My projects include a local-first optimizer with browser OCR, a Gemini-assisted journal with explicit controls over shared context, and a video scene graph pipeline that returns timestamped evidence. I care about keeping interfaces clear, making results inspectable, and choosing where data should live early in the design.

**Open to** software engineering and applied AI internships, early-career roles, and open-source collaboration.

---

## Tech Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | [![TypeScript, JavaScript, Python, and C++](https://skillicons.dev/icons?i=ts,js,py,cpp&theme=dark)](https://github.com/DJ12421?tab=repositories) |
| **Frontend** | [![React, Vite, HTML, and CSS](https://skillicons.dev/icons?i=react,vite,html,css&theme=dark)](https://github.com/DJ12421/Tacet-Lab) |
| **Backend & Databases** | [![Node.js, Express, and Firebase](https://skillicons.dev/icons?i=nodejs,express,firebase&theme=dark)](https://github.com/DJ12421/4sight) · Neo4j · IndexedDB |
| **Cloud, DevOps & Tooling** | [![Google Cloud, Docker, Git, and GitHub](https://skillicons.dev/icons?i=gcp,docker,git,github&theme=dark)](https://github.com/DJ12421/4sight) |

---

## AI / ML Expertise

| Domain | Proficiency | Details |
| :--- | :--- | :--- |
| **Computer vision** | Applied development | Built a video pipeline for panoptic segmentation, tracking, and temporal relationship extraction. [Video Scene Graph](https://github.com/DJ12421/videosg) |
| **Generative AI** | Full-stack integration | Integrated Gemini into journal and decision workflows with bounded user-selected context. [Foresight](https://github.com/DJ12421/4sight) |
| **OCR** | Product implementation | Integrated local screenshot and window-frame processing with editable review before inventory import. [Tacet Lab](https://github.com/DJ12421/Tacet-Lab) |
| **NLP & predictive modeling** | Experimental modeling | Compared text and metadata features across logistic regression, XGBoost, and neural-network classifiers. [Goodreads prediction](https://github.com/DJ12421/Text-Based-Prediction-of-Book-Review-Popularity) |
| **Graph retrieval & evaluation** | Capstone research | Modeled video relationships in Neo4j and evaluated whether queries returned the expected evidence and time intervals. [Video Scene Graph](https://github.com/DJ12421/videosg) |

---

## Featured Projects

<details open>
<summary><strong>Tacet Lab</strong> · Local-first optimizer and damage simulator</summary>

A browser-based Wuthering Waves toolkit for managing gear, optimizing builds, and comparing team rotations.

| Area | Details |
| :--- | :--- |
| **Stack** | TypeScript, React, Vite, IndexedDB, Tesseract.js, Web Workers |
| **Scale** | Character and equipment catalogs, five-slot loadouts, and three-character teams |
| **Performance** | Parallel search and pruning of candidates that cannot improve the result |
| **Security** | Inventory stays on the device. OCR runs locally and window capture requires browser permission. |
| **Impact** | Brings scanning, inventory review, optimization, and damage analysis into one workflow |
| **Repository** | [Source](https://github.com/DJ12421/Tacet-Lab) · [Live app](https://dj12421.github.io/Tacet-Lab/) |

The optimizer searches against the active team scenario. Calculation traces show which buffs and stats contributed to the result.

</details>

<details>
<summary><strong>Foresight</strong> · Gemini-assisted decision journal</summary>

A full-stack journal that helps users commit to a decision, record the expected outcome, and review what happened.

| Area | Details |
| :--- | :--- |
| **Stack** | TypeScript, React, Express, Firebase Auth, Firestore, Cloud Run, Gemini |
| **Scale** | User-scoped journals, decisions, experiments, reviews, and a linked knowledge graph |
| **Performance** | Bounds the context sent for reflection and can run the sample journey without a model call |
| **Security** | Verified identity, owner-scoped records, server-side Gemini credential, and opt-in context sharing |
| **Impact** | Preserves the original reasoning and confidence for comparison with later outcomes |
| **Repository** | [Source](https://github.com/DJ12421/4sight) |

Built for the Google Gen AI Academy APAC Cohort 3 Ideathon. Pattern reflections cite the records they draw from so users can inspect the evidence.

</details>

<details>
<summary><strong>Video Scene Graph</strong> · Computer vision and graph retrieval</summary>

A capstone research prototype that extracts time-bounded object relationships from video and retrieves evidence clips.

| Area | Details |
| :--- | :--- |
| **Stack** | Python, PyTorch, Neo4j, Cypher, Parquet, Ollama |
| **Scale** | Segmentation, tracking, relation extraction, graph loading, query, and evaluation stages |
| **Performance** | Stores relationship intervals for querying and exports the matched clip when evidence is available |
| **Security** | Uses application-owned, read-only query templates and keeps each video in a separate namespace |
| **Impact** | Returns timestamped clips with provenance that can be checked against the source frames |
| **Repository** | [Source](https://github.com/DJ12421/videosg) |

The natural-language step selects a supported query and its parameters. The pipeline records the evidence path and distinguishes a true no-match from an unsupported question.

</details>

<details>
<summary><strong>VisionBot SDK</strong> · Android UI testing and visual automation</summary>

A Python SDK for building screen-driven Android test workflows from streamed frames, input actions, and state transitions.

| Area | Details |
| :--- | :--- |
| **Stack** | Python, Android Debug Bridge, computer vision, finite-state machines |
| **Scale** | Device streaming, action dispatch, normalized coordinates, and optional dashboard |
| **Performance** | Asynchronous frame capture and direct input dispatch |
| **Security** | Device access uses the operator's authorized ADB connection |
| **Impact** | Makes visual test workflows reusable across screen resolutions |
| **Repository** | [Source](https://github.com/DJ12421/VisionBot-SDK) |

The SDK keeps frame capture separate from action logic, letting test authors implement independent states and inspect transitions.

</details>

<details>
<summary><strong>Windows Macro Bot</strong> · Visual desktop workflow automation</summary>

A node-based editor for recording and replaying repeatable Windows workflows with input, color, and OCR steps.

| Area | Details |
| :--- | :--- |
| **Stack** | TypeScript, Electron, Windows desktop tooling, OCR |
| **Scale** | Saved workflows with loops, waits, mouse and keyboard actions, and visual checks |
| **Performance** | Runs steps against a selected window and supports conditional checks during playback |
| **Security** | Stops when the selected window loses focus and provides an emergency stop |
| **Impact** | Turns repetitive desktop interactions into editable, reusable workflows |
| **Repository** | [Source](https://github.com/DJ12421/Custom-Macro-Bot) · [Releases](https://github.com/DJ12421/Custom-Macro-Bot/releases) |

The editor lets users combine recorded interactions with explicit checks before running a workflow again.

</details>

<details>
<summary><strong>Discharge Report Generator</strong> · Windows document automation</summary>

A desktop application that captures discharge details and generates PDFs aligned to a preprinted form.

| Area | Details |
| :--- | :--- |
| **Stack** | Python, CustomTkinter, Jinja2, pdfkit, wkhtmltopdf, PyInstaller |
| **Scale** | Single-workstation application with a local CSV record log |
| **Performance** | Bundles the renderer with the executable and generates reports on the workstation |
| **Security** | Validates structured inputs and stores records locally |
| **Impact** | Standardizes form entry and output through one desktop workflow |
| **Repository** | [Source](https://github.com/DJ12421/Discharge-Report-Generator) |

Field validation and the document template keep the generated PDF aligned with the form's fixed layout.

</details>

<details>
<summary><strong>Project Maze Runner</strong> · Procedural first-person parkour</summary>

An Unreal Engine 5 prototype that combines generated 3D mazes with dashing, double jumping, and wall running.

| Area | Details |
| :--- | :--- |
| **Stack** | Unreal Engine 5, Blueprints, C++, Blender |
| **Scale** | Single-player Windows prototype with modular level pieces |
| **Performance** | Iterative randomized Prim's algorithm assembles connected mazes without recursive generation |
| **Security** | Local single-player scope |
| **Impact** | Supports replayable traversal testing across generated layouts |
| **Repository** | [Source](https://github.com/DJ12421/Project-Maze-Runner) |

The generator maps connectivity to reusable path pieces, keeping layout generation separate from movement design.

</details>

<details>
<summary><strong>Goodreads Popularity Prediction</strong> · NLP and model comparison</summary>

A machine learning course project that classifies book popularity using review text and metadata.

| Area | Details |
| :--- | :--- |
| **Stack** | Python, scikit-learn, XGBoost, Keras, NLTK, pandas |
| **Scale** | UCSD BookGraph review and metadata datasets |
| **Performance** | Compares sampling strategies, feature sets, and classifiers using accuracy and AUC |
| **Security** | Offline experiment using a public research dataset |
| **Impact** | Compares how text, sentiment, and metadata contribute to prediction |
| **Repository** | [Source](https://github.com/DJ12421/Text-Based-Prediction-of-Book-Review-Popularity) |

The experiments compare bag-of-words and TF-IDF with engineered features such as review length, sentiment, and part-of-speech ratios.

</details>

---

## Experience

### Co-founder & Club Head · G Cube, PES University

**Founded September 2024** · Bengaluru, India

Co-founded PES University's game development club and led programs where students could prototype, playtest, and present games.

- Designed the format and judging criteria for AltVerse, a 24-hour game jam, and led the organizing team.
- Mentored a team during the 24-hour DeltaTime 3.0 game jam.
- Helped run community events across game development, esports, and hands-on prototyping.

`Team Leadership` · `Game Development` · `Mentorship` · `Event Design`

[PES University club profile](https://www.clubs.pes.edu/g-cube/) · [LinkedIn activity](https://in.linkedin.com/in/d16r7v-17a8n)

---

## Achievements

<div align="center">

| Recognition | Details |
| :--- | :--- |
| **Delta Time · 1st in Art, 3rd Overall** | Built the core game mechanics and level progression for the team's entry, *9 Lives*. [Event recap](https://in.linkedin.com/in/d16r7v-17a8n) |
| **Google Gen AI Academy APAC · Cohort 3 Ideathon** | Built Foresight as an applied Gemini project. [Project](https://github.com/DJ12421/4sight) |
| **GitHub · Pull Shark ×2** | Recognition for merged pull requests. [GitHub achievements](https://github.com/DJ12421?achievement=pull-shark&tab=achievements) |

</div>

---

## Certifications

Public training and credential resources.

<p align="center">
  <a href="https://aws.amazon.com/certification/"><img src="https://img.shields.io/badge/AWS-Certification_Catalog-4C1D95?style=flat-square&amp;labelColor=18112B" alt="AWS certification catalog"></a>
  <a href="https://www.oracle.com/education/certification/"><img src="https://img.shields.io/badge/Oracle-Certification_Catalog-5B21B6?style=flat-square&amp;labelColor=18112B" alt="Oracle certification catalog"></a>
  <a href="https://nptel.ac.in/"><img src="https://img.shields.io/badge/NPTEL-Course_Catalog-4338CA?style=flat-square&amp;labelColor=18112B" alt="NPTEL course catalog"></a>
  <a href="https://learningnetwork.cisco.com/s/exam-topics-and-study-materials"><img src="https://img.shields.io/badge/Cisco-Certification_Resources-3730A3?style=flat-square&amp;labelColor=18112B" alt="Cisco certification resources"></a>
</p>

---

## Coding Profiles

My public code is on [GitHub](https://github.com/DJ12421?tab=repositories). The badges below link to practice platforms.

<p align="center">
  <a href="https://leetcode.com/problemset/"><img src="https://img.shields.io/badge/LeetCode-4C1D95?style=for-the-badge&amp;logo=leetcode&amp;logoColor=white" alt="LeetCode practice problems"></a>
  <a href="https://www.geeksforgeeks.org/explore"><img src="https://img.shields.io/badge/GeeksforGeeks-5B21B6?style=for-the-badge&amp;logo=geeksforgeeks&amp;logoColor=white" alt="GeeksforGeeks practice problems"></a>
  <a href="https://www.hackerrank.com/domains"><img src="https://img.shields.io/badge/HackerRank-4338CA?style=for-the-badge&amp;logo=hackerrank&amp;logoColor=white" alt="HackerRank practice problems"></a>
  <a href="https://www.codechef.com/practice"><img src="https://img.shields.io/badge/CodeChef-3730A3?style=for-the-badge&amp;logo=codechef&amp;logoColor=white" alt="CodeChef practice problems"></a>
</p>

---

## GitHub Analytics

<p align="center">
  <a href="https://github.com/DJ12421"><img width="475" src="https://github-readme-stats-fast.vercel.app/api?username=DJ12421&amp;show_icons=true&amp;hide_rank=true&amp;hide_border=true&amp;bg_color=18112B&amp;title_color=C4B5FD&amp;text_color=EDE9FE&amp;icon_color=A78BFA" alt="GitHub profile statistics"></a>
  <a href="https://github.com/DJ12421?tab=repositories"><img width="340" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=DJ12421&amp;layout=compact&amp;langs_count=6&amp;hide_border=true&amp;bg_color=18112B&amp;title_color=C4B5FD&amp;text_color=EDE9FE" alt="Top languages in public repositories"></a>
</p>

<p align="center">
  <a href="https://github.com/DJ12421"><img width="640" src="https://streak-stats.demolab.com?user=DJ12421&amp;hide_border=true&amp;background=18112B&amp;ring=8B5CF6&amp;fire=A78BFA&amp;currStreakNum=F5F3FF&amp;currStreakLabel=C4B5FD&amp;sideNums=F5F3FF&amp;sideLabels=DDD6FE&amp;dates=C4B5FD" alt="GitHub contribution streak"></a>
</p>

---

## GitHub Trophies

<p align="center">
  <a href="https://github.com/DJ12421?tab=achievements"><img src="https://trophy.ryglcloud.net/?username=DJ12421&amp;theme=tokyonight&amp;no-frame=true&amp;column=4&amp;margin-w=12&amp;margin-h=12" alt="GitHub profile trophies"></a>
</p>

---

## Contribution Activity

<p align="center">
  <a href="https://github.com/DJ12421"><img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=DJ12421&amp;bg_color=18112B&amp;color=DDD6FE&amp;line=A78BFA&amp;point=EDE9FE&amp;area=true&amp;area_color=6D28D9&amp;hide_border=true" alt="Recent GitHub contribution activity graph"></a>
</p>

---

## Contribution Snake

<p align="center">
  <a href="https://github.com/DJ12421"><img width="100%" src="https://readme-stats-theta-sepia.vercel.app/api/snake?username=DJ12421&amp;color_snake=%23A78BFA&amp;color_background=%2318112B&amp;color_dots=%23251A3B,%233D2463,%235B21B6,%237C3AED,%23C4B5FD" alt="Animated snake moving across the GitHub contribution calendar"></a>
</p>

---

## Current Focus

```yaml
learning:
  - Computer vision evaluation and graph retrieval
building:
  - Tacet Lab build optimization and team simulation
exploring:
  - Local-first software and AI workflows with inspectable results
open_to:
  - Software engineering and applied AI opportunities
  - Open-source collaboration
```

---

## Connect

<p align="center">
  <a href="https://in.linkedin.com/in/d16r7v-17a8n"><img src="https://img.shields.io/badge/LinkedIn-4338CA?style=for-the-badge" alt="Connect on LinkedIn"></a>
  <a href="https://github.com/DJ12421"><img src="https://img.shields.io/badge/GitHub-211633?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Follow on GitHub"></a>
  <a href="https://dj12421.github.io/"><img src="https://img.shields.io/badge/Portfolio-6D28D9?style=for-the-badge" alt="View the portfolio"></a>
</p>

---

<p align="center"><em>Make the behavior clear, the results inspectable, and the next change easy.</em></p>
<p align="center">
  <a href="#about"><img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:140D28,45:38206A,100:7C3AED&amp;height=105&amp;section=footer" alt="Back to the profile introduction"></a>
</p>
