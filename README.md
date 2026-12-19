<a id="top"></a>
<div align="center">

<img src="assets/banner.svg" alt="Shreya Adhikary - AI, Web Dev, 3D and Tech" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=2800&pause=900&color=E58AAE&center=true&vCenter=true&width=760&height=40&lines=Edge+AI+on+Raspberry+Pi;Interpretable+ML+%26+NLP;Full-stack+web+with+React+Node+Flask;3D+on+the+web+with+Three.js;Verilog+and+RISC-V+CPU+design" alt="Typing intro"/>

<br/>

<a href="#top"><img src="https://img.shields.io/badge/HOME-722F37?style=for-the-badge&labelColor=120A12&color=722F37" alt="HOME"/></a> <a href="#about"><img src="https://img.shields.io/badge/ABOUT-722F37?style=for-the-badge&labelColor=120A12&color=722F37" alt="ABOUT"/></a> <a href="#projects"><img src="https://img.shields.io/badge/PROJECTS-722F37?style=for-the-badge&labelColor=120A12&color=722F37" alt="PROJECTS"/></a> <a href="#skills"><img src="https://img.shields.io/badge/SKILLS-722F37?style=for-the-badge&labelColor=120A12&color=722F37" alt="SKILLS"/></a> <a href="#hackathons"><img src="https://img.shields.io/badge/HACKATHONS-722F37?style=for-the-badge&labelColor=120A12&color=722F37" alt="HACKATHONS"/></a> <a href="#contact"><img src="https://img.shields.io/badge/CONTACT-722F37?style=for-the-badge&labelColor=120A12&color=722F37" alt="CONTACT"/></a>

<br/>

<img src="https://img.shields.io/badge/B.TECH_CSE-VIT_BHOPAL-722F37?style=for-the-badge&labelColor=120A12&logo=graduationcap&logoColor=E58AAE" alt="B.Tech CSE"/>
<img src="https://img.shields.io/badge/BATCH-2029-722F37?style=for-the-badge&labelColor=120A12&color=722F37" alt="Batch 2029"/>
<img src="https://img.shields.io/badge/FOCUS-AI_%C2%B7_WEB_%C2%B7_3D-E58AAE?style=for-the-badge&labelColor=722F37&logoColor=120A12" alt="Focus"/>
<img src="https://komarev.com/ghpvc/?username=shreya25bce11282-cpu&label=PROFILE+VIEWS&color=722F37&labelColor=120A12&style=for-the-badge" alt="Profile views"/>

<img src="assets/divider.svg" width="100%" alt=""/>

</div>

<a id="about"></a>
<img src="assets/headers/about.svg" alt="About Me" width="100%"/>

I'm a second-year B.Tech Computer Science student at VIT Bhopal. My projects sit where machine learning meets working systems, and I like to own them end to end: the model, the backend, the data and the interface.

**AEGIS-Eco** runs YOLOv8-Nano on a Raspberry Pi 5 and drives real relays, with smoothing, hysteresis and sensor failsafes so it behaves sensibly when inputs are noisy or missing. The **AI Cognitive Study Coach** is a full-stack application on PostgreSQL with a validated API, a weighted burnout score and an optional Gemini-powered coach. In **Behavior Analysis** I used regression and mediation analysis, grounded in cognitive psychology, to show that sleep quality predicts stress better than sleep duration. Alongside these I build interfaces, including a scroll-driven 3D site for Techfest, IIT Bombay and a wellness platform prototype for first-year students.

I care most about two things: systems that degrade gracefully when something fails, and analysis that can explain its results. I'm looking for internship and project opportunities in applied AI, full-stack development and edge computing.

<table align="center"><tr><td align="center" width="25%"><h2>2nd</h2><sub><b>YEAR B.TECH CSE</b></sub></td><td align="center" width="25%"><h2>6</h2><sub><b>FEATURED PROJECTS</b></sub></td><td align="center" width="25%"><h2>3</h2><sub><b>FOCUS AREAS</b></sub></td><td align="center" width="25%"><h2>2</h2><sub><b>TECHFEST IIT BOMBAY BUILDS</b></sub></td></tr></table>

```python
class Engineer:
    role       = "B.Tech CSE @ VIT Bhopal (2025-2029)"
    focus      = ["Applied AI / ML", "Edge + embedded systems", "Full-stack web", "3D on the web"]
    languages  = ["Python", "JavaScript", "TypeScript", "Verilog"]
    shipping   = [
        "AEGIS-Eco: YOLOv8-Nano occupancy sensing on a Raspberry Pi 5",
        "Interpretable ML on cognition, sleep and behaviour",
        "GPT-powered question answering over PDF and Word files",
    ]
    exploring  = ["Indian Sign Language recognition", "Pipelined RISC-V CPU (eYRC Logic Quest)"]
    principle  = "Build it end to end, then explain why it works."
```

### Engineering focus

| Area | What I've built | Techniques |
|---|---|---|
| **Edge AI** | AEGIS-Eco occupancy and energy controller | Motion-gated inference, temporal smoothing, hysteresis control, sensor failsafes |
| **NLP and ML** | Fake news detector, resume screener, document Q&amp;A | TF-IDF + logistic regression, NLP skill matching, GPT over uploaded documents |
| **Applied cognitive ML** | Sleep, stress and cognitive fatigue analysis | Regression and mediation analysis guided by cognitive load theory |
| **Full-stack** | AI Cognitive Study Coach | Express and PostgreSQL API with Zod validation, React dashboard, optional Gemini integration |
| **Web and 3D** | Techfest 3D site, Campus Companion | React, TypeScript, React Three Fiber, GSAP, post-processing |
| **Hardware** | eYRC Logic Quest | Verilog, pipelined RISC-V CPU |

<div align="center"><img src="assets/divider.svg" width="100%" alt=""/></div>

<a id="projects"></a>
<img src="assets/headers/projects.svg" alt="Featured Projects" width="100%"/>

### [AEGIS-Eco (Team Techtides)](https://github.com/shreya25bce11282-cpu/codeverse_techtides)
*A privacy-first edge device that only spends energy when someone is actually in the room.*

| | |
|---|---|
| **Problem** | Fans and lights stay on in empty rooms, and a single bad camera frame must not flip the room to empty. |
| **Approach** | A motion gate wakes YOLOv8-Nano. The headcount is the median of recent detections, with a 16 s grace window. The fan runs only when occupied and warm, using a 24 to 26 C hysteresis band. If the feed goes quiet for 10 s, devices fall back to OFF. Manual overrides auto-revert. |
| **Stack** | <img src="https://img.shields.io/badge/Python-722F37?style=flat-square&labelColor=120A12" alt="Python"/> <img src="https://img.shields.io/badge/Flask-722F37?style=flat-square&labelColor=120A12" alt="Flask"/> <img src="https://img.shields.io/badge/YOLOv8-Nano-722F37?style=flat-square&labelColor=120A12" alt="YOLOv8-Nano"/> <img src="https://img.shields.io/badge/OpenCV-722F37?style=flat-square&labelColor=120A12" alt="OpenCV"/> <img src="https://img.shields.io/badge/SQLite-722F37?style=flat-square&labelColor=120A12" alt="SQLite"/> <img src="https://img.shields.io/badge/SSE-722F37?style=flat-square&labelColor=120A12" alt="SSE"/> <img src="https://img.shields.io/badge/gpiozero-722F37?style=flat-square&labelColor=120A12" alt="gpiozero"/> <img src="https://img.shields.io/badge/Raspberry_Pi_5-722F37?style=flat-square&labelColor=120A12" alt="Raspberry_Pi_5"/> |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#120A12','primaryBorderColor':'#E58AAE','primaryTextColor':'#FFF4F8','lineColor':'#D9487E','fontFamily':'monospace'}}}%%
flowchart LR
    CAM["Pi Camera"] --> GATE["OpenCV motion gate"] --> YOLO["YOLOv8-Nano"] --> SMOOTH["Median smoothing + 16 s grace window"] --> API
    BMP["BMP280 (I2C) indoor temp"] --> API
    OWM["OpenWeatherMap outdoor temp"] --> API
    API["Flask API"] --> DB[("SQLite")]
    API --> SSE["Server-Sent Events"] --> DASH["Live dashboard"]
    API --> CTRL["Control logic: occupancy + 24-26 C hysteresis"] --> RELAY["Relay board: fan, light 1, light 2"]
    classDef n fill:#120A12,stroke:#E58AAE,color:#FFF4F8;
    class CAM,GATE,YOLO,SMOOTH,API,BMP,OWM,DB,SSE,DASH,CTRL,RELAY n;
```
<sub>AEGIS-Eco data flow. My part: the Flask backend with relay control, and the dashboard frontend.</sub>

### [AI Cognitive Study Coach](https://github.com/shreya25bce11282-cpu/ai-cognitive-study-coach-)
*A full-stack study tracker that turns session data into a burnout risk score and coaching feedback.*

| | |
|---|---|
| **Problem** | Students rarely notice fatigue building until their performance has already dropped. |
| **Approach** | Users log timed sessions (classic or Pomodoro) and rate focus and fatigue. An Express API on PostgreSQL computes a weighted 0 to 100 burnout score from fatigue, focus decline, weekly volume and session frequency, and adds XP, streaks and achievements. An optional Gemini coach answers from the user's own session history, and the app degrades gracefully without an API key. Requests are validated with Zod and secured with Helmet, CORS and production rate limiting. |
| **Stack** | <img src="https://img.shields.io/badge/React_18-722F37?style=flat-square&labelColor=120A12" alt="React_18"/> <img src="https://img.shields.io/badge/Vite-722F37?style=flat-square&labelColor=120A12" alt="Vite"/> <img src="https://img.shields.io/badge/Express-722F37?style=flat-square&labelColor=120A12" alt="Express"/> <img src="https://img.shields.io/badge/PostgreSQL-722F37?style=flat-square&labelColor=120A12" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/Gemini_API-722F37?style=flat-square&labelColor=120A12" alt="Gemini_API"/> <img src="https://img.shields.io/badge/Zod-722F37?style=flat-square&labelColor=120A12" alt="Zod"/> <img src="https://img.shields.io/badge/Recharts-722F37?style=flat-square&labelColor=120A12" alt="Recharts"/> <img src="https://img.shields.io/badge/Framer_Motion-722F37?style=flat-square&labelColor=120A12" alt="Framer_Motion"/> |


### [Behavior Analysis Project](https://github.com/shreya25bce11282-cpu/Behavior-analysis-project)
*A theory-driven analysis of how sleep quality and duration relate to stress.*

| | |
|---|---|
| **Problem** | Sleep duration is the usual metric, but it may not be what actually drives stress. |
| **Approach** | Cleans and explores the Kaggle Sleep Health and Lifestyle dataset, then fits simple and multivariate regression and a mediation analysis. Sleep quality shows a strong negative relationship with stress (coefficient about -1.27), while duration has little independent effect (about -0.10), consistent with cognitive load theory. Limitations such as self-reported data and stress as a proxy for mood are documented. |
| **Stack** | <img src="https://img.shields.io/badge/Python-722F37?style=flat-square&labelColor=120A12" alt="Python"/> <img src="https://img.shields.io/badge/Pandas-722F37?style=flat-square&labelColor=120A12" alt="Pandas"/> <img src="https://img.shields.io/badge/Statsmodels-722F37?style=flat-square&labelColor=120A12" alt="Statsmodels"/> <img src="https://img.shields.io/badge/Scikit--learn-722F37?style=flat-square&labelColor=120A12" alt="Scikit--learn"/> <img src="https://img.shields.io/badge/Seaborn-722F37?style=flat-square&labelColor=120A12" alt="Seaborn"/> <img src="https://img.shields.io/badge/Jupyter-722F37?style=flat-square&labelColor=120A12" alt="Jupyter"/> |


### [Document Q&amp;A System](https://github.com/shreya25bce11282-cpu/Document-Based-Question-Answering-System)
*Ask questions across multiple PDF and Word documents.*

| | |
|---|---|
| **Problem** | Finding specific answers across several long documents is slow. |
| **Approach** | A Streamlit app that uploads documents to the OpenAI Files API and queries them with the Responses API (gpt-4.1-mini), with no orchestration framework. It supports several documents per question, per-session chat history and downloadable answers. |
| **Stack** | <img src="https://img.shields.io/badge/Python-722F37?style=flat-square&labelColor=120A12" alt="Python"/> <img src="https://img.shields.io/badge/Streamlit-722F37?style=flat-square&labelColor=120A12" alt="Streamlit"/> <img src="https://img.shields.io/badge/OpenAI_API-722F37?style=flat-square&labelColor=120A12" alt="OpenAI_API"/> |


### [Campus Companion](https://github.com/shreya25bce11282-cpu/Campus-companion)
*A front-end prototype for a student mental wellness platform.*

| | |
|---|---|
| **Problem** | First-year students face homesickness, academic pressure and social adjustment, often without knowing where to find support. |
| **Approach** | Seven screens built with React 19, TypeScript, Vite and Tailwind CSS 4: landing page, daily mood check-in, mood journal with Recharts visualisations, peer support, counselling hub, emergency support and a resource library. The check-in chat currently uses rule-based replies as a placeholder for a future AI companion. |
| **Stack** | <img src="https://img.shields.io/badge/React_19-722F37?style=flat-square&labelColor=120A12" alt="React_19"/> <img src="https://img.shields.io/badge/TypeScript-722F37?style=flat-square&labelColor=120A12" alt="TypeScript"/> <img src="https://img.shields.io/badge/Vite-722F37?style=flat-square&labelColor=120A12" alt="Vite"/> <img src="https://img.shields.io/badge/Tailwind_CSS-722F37?style=flat-square&labelColor=120A12" alt="Tailwind_CSS"/> <img src="https://img.shields.io/badge/Recharts-722F37?style=flat-square&labelColor=120A12" alt="Recharts"/> <img src="https://img.shields.io/badge/Radix_UI-722F37?style=flat-square&labelColor=120A12" alt="Radix_UI"/> |


### [Techfest 3D Interactive Website (UI/UX)](https://github.com/shreya25bce11282-cpu/Build-in-3D-techfest)
*A scroll-driven 3D site built for Techfest, IIT Bombay.*

| | |
|---|---|
| **Problem** | Make a festival landing site feel like an experience rather than a page. |
| **Approach** | A procedural React Three Fiber scene whose camera is driven by GSAP ScrollTrigger, so scrolling flies you through the structure. Adds post-processing (bloom, chromatic aberration, vignette and film noise), cursor parallax, and a Framer Motion glassmorphism overlay with an event modal. |
| **Stack** | <img src="https://img.shields.io/badge/React-722F37?style=flat-square&labelColor=120A12" alt="React"/> <img src="https://img.shields.io/badge/Three.js-722F37?style=flat-square&labelColor=120A12" alt="Three.js"/> <img src="https://img.shields.io/badge/React_Three_Fiber-722F37?style=flat-square&labelColor=120A12" alt="React_Three_Fiber"/> <img src="https://img.shields.io/badge/GSAP-722F37?style=flat-square&labelColor=120A12" alt="GSAP"/> <img src="https://img.shields.io/badge/Framer_Motion-722F37?style=flat-square&labelColor=120A12" alt="Framer_Motion"/> <img src="https://img.shields.io/badge/Vite-722F37?style=flat-square&labelColor=120A12" alt="Vite"/> |

<details>
<summary><b>More from my repositories</b></summary>
<br/>

| Repository | What it does |
|---|---|
| [`Fake-News-Detection-System`](https://github.com/shreya25bce11282-cpu/Fake-News-Detection-System) | NLP + Logistic Regression classifier with a Streamlit UI |
| [`Resume-Screening-Tool`](https://github.com/shreya25bce11282-cpu/Resume-Screening-Tool) | Ranks resumes against a job description using NLP |
| [`YOLO-Object-Detection`](https://github.com/shreya25bce11282-cpu/YOLO-Object-Detection) | Object detection with deep neural networks |
| [`Predicting-Cognitive-Fatigue-from-Digital-Interaction-Patterns`](https://github.com/shreya25bce11282-cpu/Predicting-Cognitive-Fatigue-from-Digital-Interaction-Patterns) | Interpretable ML for cognitive fatigue, grounded in cognitive load theory |
| [`Cyborg-Themed-Landing-Page-Development`](https://github.com/shreya25bce11282-cpu/Cyborg-Themed-Landing-Page-Development) | NEXUS VII, an animated cyborg-brand landing page for Techfest IIT Bombay |
| [`CodeMind-AI-Project-Exhibition`](https://github.com/shreya25bce11282-cpu/CodeMind-AI-Project-Exhibition) | AI project built for an exhibition |

</details>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""/></div>

<a id="skills"></a>
<img src="assets/headers/skills.svg" alt="Tech Stack and Skills" width="100%"/>

<div align="center">

<h4>AI, ML and Data</h4>
<p>
<img src="https://img.shields.io/badge/Python-722F37?style=for-the-badge&logo=python&logoColor=E58AAE&labelColor=120A12" alt="Python"/>
<img src="https://img.shields.io/badge/Pandas-722F37?style=for-the-badge&logo=pandas&logoColor=E58AAE&labelColor=120A12" alt="Pandas"/>
<img src="https://img.shields.io/badge/Scikit--learn-722F37?style=for-the-badge&logo=scikitlearn&logoColor=E58AAE&labelColor=120A12" alt="Scikit--learn"/>
<img src="https://img.shields.io/badge/Statsmodels-722F37?style=for-the-badge&labelColor=120A12" alt="Statsmodels"/>
<img src="https://img.shields.io/badge/YOLOv8-722F37?style=for-the-badge&logo=opencv&logoColor=E58AAE&labelColor=120A12" alt="YOLOv8"/>
<img src="https://img.shields.io/badge/OpenCV-722F37?style=for-the-badge&logo=opencv&logoColor=E58AAE&labelColor=120A12" alt="OpenCV"/>
<img src="https://img.shields.io/badge/OpenAI_API-722F37?style=for-the-badge&logo=openai&logoColor=E58AAE&labelColor=120A12" alt="OpenAI_API"/>
<img src="https://img.shields.io/badge/Gemini_API-722F37?style=for-the-badge&logo=googlegemini&logoColor=E58AAE&labelColor=120A12" alt="Gemini_API"/>
<img src="https://img.shields.io/badge/Jupyter-722F37?style=for-the-badge&logo=jupyter&logoColor=E58AAE&labelColor=120A12" alt="Jupyter"/>
</p>

<h4>Web Development</h4>
<p>
<img src="https://img.shields.io/badge/JavaScript-722F37?style=for-the-badge&logo=javascript&logoColor=E58AAE&labelColor=120A12" alt="JavaScript"/>
<img src="https://img.shields.io/badge/TypeScript-722F37?style=for-the-badge&logo=typescript&logoColor=E58AAE&labelColor=120A12" alt="TypeScript"/>
<img src="https://img.shields.io/badge/React-722F37?style=for-the-badge&logo=react&logoColor=E58AAE&labelColor=120A12" alt="React"/>
<img src="https://img.shields.io/badge/Node.js-722F37?style=for-the-badge&logo=nodedotjs&logoColor=E58AAE&labelColor=120A12" alt="Node.js"/>
<img src="https://img.shields.io/badge/Express-722F37?style=for-the-badge&logo=express&logoColor=E58AAE&labelColor=120A12" alt="Express"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-722F37?style=for-the-badge&logo=tailwindcss&logoColor=E58AAE&labelColor=120A12" alt="Tailwind_CSS"/>
<img src="https://img.shields.io/badge/HTML5-722F37?style=for-the-badge&logo=html5&logoColor=E58AAE&labelColor=120A12" alt="HTML5"/>
<img src="https://img.shields.io/badge/CSS3-722F37?style=for-the-badge&logo=css3&logoColor=E58AAE&labelColor=120A12" alt="CSS3"/>
<img src="https://img.shields.io/badge/Vite-722F37?style=for-the-badge&logo=vite&logoColor=E58AAE&labelColor=120A12" alt="Vite"/>
</p>

<h4>3D and Creative Tech</h4>
<p>
<img src="https://img.shields.io/badge/Three.js-722F37?style=for-the-badge&logo=threedotjs&logoColor=E58AAE&labelColor=120A12" alt="Three.js"/>
<img src="https://img.shields.io/badge/React_Three_Fiber-722F37?style=for-the-badge&logo=react&logoColor=E58AAE&labelColor=120A12" alt="React_Three_Fiber"/>
<img src="https://img.shields.io/badge/GSAP-722F37?style=for-the-badge&logo=greensock&logoColor=E58AAE&labelColor=120A12" alt="GSAP"/>
<img src="https://img.shields.io/badge/Framer_Motion-722F37?style=for-the-badge&logo=framer&logoColor=E58AAE&labelColor=120A12" alt="Framer_Motion"/>
</p>

<h4>Backend, Databases and Hardware</h4>
<p>
<img src="https://img.shields.io/badge/Flask-722F37?style=for-the-badge&logo=flask&logoColor=E58AAE&labelColor=120A12" alt="Flask"/>
<img src="https://img.shields.io/badge/PostgreSQL-722F37?style=for-the-badge&logo=postgresql&logoColor=E58AAE&labelColor=120A12" alt="PostgreSQL"/>
<img src="https://img.shields.io/badge/SQLite-722F37?style=for-the-badge&logo=sqlite&logoColor=E58AAE&labelColor=120A12" alt="SQLite"/>
<img src="https://img.shields.io/badge/Streamlit-722F37?style=for-the-badge&logo=streamlit&logoColor=E58AAE&labelColor=120A12" alt="Streamlit"/>
<img src="https://img.shields.io/badge/Raspberry_Pi-722F37?style=for-the-badge&logo=raspberrypi&logoColor=E58AAE&labelColor=120A12" alt="Raspberry_Pi"/>
<img src="https://img.shields.io/badge/Verilog-722F37?style=for-the-badge&labelColor=120A12" alt="Verilog"/>
</p>

<h4>Tools</h4>
<p>
<img src="https://img.shields.io/badge/Git-722F37?style=for-the-badge&logo=git&logoColor=E58AAE&labelColor=120A12" alt="Git"/>
<img src="https://img.shields.io/badge/GitHub-722F37?style=for-the-badge&logo=github&logoColor=E58AAE&labelColor=120A12" alt="GitHub"/>
</p>
</div>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""/></div>

<a id="hackathons"></a>
<img src="assets/headers/hackathons.svg" alt="Hackathons and Challenges" width="100%"/>

| Event / Team | Project | What it is |
|---|---|---|
| **Team Techtides** | AEGIS-Eco | Raspberry Pi occupancy system that saves energy |
| **Smart India Hackathon** | Blind-Spot Patrol Drone | A drone that patrols the gaps in CCTV coverage |
| **Design2Code 2.0** | Student Expense and Budget Tracker | React app for student budgeting |
| **eYRC Logic Quest** | Verilog design tasks | Pipelined RISC-V CPU, built with Quartus and ModelSim |

<img src="assets/headers/education.svg" alt="Education" width="100%"/>

| | |
|---|---|
| **B.Tech, Computer Science Engineering** | VIT Bhopal University |
| **2025 to 2029** | Currently in 2nd year |

<div align="center"><img src="assets/divider.svg" width="100%" alt=""/></div>

<img src="assets/headers/stats.svg" alt="GitHub Stats" width="100%"/>

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=shreya25bce11282-cpu&show_icons=true&include_all_commits=true&bg_color=120A12&title_color=E58AAE&icon_color=E58AAE&text_color=FFF4F8&border_color=722F37&ring_color=E58AAE&hide_border=false" alt="GitHub stats"/>
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shreya25bce11282-cpu&layout=compact&langs_count=8&bg_color=120A12&title_color=E58AAE&icon_color=E58AAE&text_color=FFF4F8&border_color=722F37" alt="Top languages"/>

<br/>

<img src="https://streak-stats.demolab.com?user=shreya25bce11282-cpu&background=120A12&ring=E58AAE&fire=E58AAE&currStreakNum=FFF4F8&sideNums=FFF4F8&currStreakLabel=E58AAE&sideLabels=FFF4F8&dates=FFF4F8&stroke=722F37&border=722F37" alt="Contribution streak"/>

<img src="https://raw.githubusercontent.com/shreya25bce11282-cpu/shreya25bce11282-cpu/output/github-snake-custom.svg" alt="Contribution snake" width="100%"/>

</div>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""/></div>

<div align="center">

<a id="contact"></a>
<img src="assets/headers/connect.svg" alt="Lets Connect" width="100%"/>

<a href="https://www.linkedin.com/in/YOUR-LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-722F37?style=for-the-badge&logo=linkedin&logoColor=E58AAE&labelColor=120A12" alt="LinkedIn"/></a>
<a href="https://YOUR-PORTFOLIO.example"><img src="https://img.shields.io/badge/Portfolio-722F37?style=for-the-badge&logo=googlechrome&logoColor=E58AAE&labelColor=120A12" alt="Portfolio"/></a>
<a href="mailto:YOUR-EMAIL@example.com"><img src="https://img.shields.io/badge/Email-722F37?style=for-the-badge&logo=gmail&logoColor=E58AAE&labelColor=120A12" alt="Email"/></a>


</div>

<div align="center">
<img src="assets/footer.svg" alt="Thanks for visiting" width="100%"/>
</div>
