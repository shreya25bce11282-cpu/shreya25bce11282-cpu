<div align="center">

<img src="assets/banner.svg" alt="Shreya Adhikary - AI, Web Dev, 3D and Tech" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=2800&pause=900&color=E5C158&center=true&vCenter=true&width=760&height=40&lines=Edge+AI+on+Raspberry+Pi;Interpretable+ML+%26+NLP;Full-stack+web+with+React+Node+Flask;3D+on+the+web+with+Three.js;Verilog+and+RISC-V+CPU+design" alt="Typing intro"/>

<br/>

<img src="https://img.shields.io/badge/B.TECH_CSE-VIT_BHOPAL-722F37?style=for-the-badge&labelColor=0D0D11&logo=graduationcap&logoColor=E5C158" alt="B.Tech CSE"/>
<img src="https://img.shields.io/badge/BATCH-2029-722F37?style=for-the-badge&labelColor=0D0D11&color=722F37" alt="Batch 2029"/>
<img src="https://img.shields.io/badge/FOCUS-AI_%C2%B7_WEB_%C2%B7_3D-E5C158?style=for-the-badge&labelColor=722F37&logoColor=0D0D11" alt="Focus"/>
<img src="https://komarev.com/ghpvc/?username=shreya25bce11282-cpu&label=PROFILE+VIEWS&color=722F37&labelColor=0D0D11&style=for-the-badge" alt="Profile views"/>

<img src="assets/divider.svg" width="100%" alt=""/>

</div>

## 🍷 About Me &amp; Impact

```python
class Shreya:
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
| **Applied cognitive ML** | Behaviour and cognitive fatigue analysis | Interpretable models guided by cognitive load theory |
| **Web and 3D** | Techfest 3D site, Campus Companion | React, TypeScript, React Three Fiber, GSAP, post-processing |
| **Hardware** | eYRC Logic Quest | Verilog, pipelined RISC-V CPU |

<div align="center"><img src="assets/divider.svg" width="100%" alt=""/></div>

## 🔶 Featured Projects

### 🔶 [AEGIS-Eco (Team Techtides)](https://github.com/shreya25bce11282-cpu/codeverse_techtides)
*A privacy-first edge device that only spends energy when someone is actually in the room.*

| | |
|---|---|
| **Problem** | Fans and lights stay on in empty rooms, and a single bad camera frame must not flip the room to empty. |
| **Approach** | A motion gate wakes YOLOv8-Nano. The headcount is the median of recent detections, with a 16 s grace window. The fan runs only when occupied and warm, using a 24 to 26 C hysteresis band. If the feed goes quiet for 10 s, devices fall back to OFF. Manual overrides auto-revert. |
| **Stack** | <img src="https://img.shields.io/badge/Python-722F37?style=flat-square&labelColor=0D0D11" alt="Python"/> <img src="https://img.shields.io/badge/Flask-722F37?style=flat-square&labelColor=0D0D11" alt="Flask"/> <img src="https://img.shields.io/badge/YOLOv8-Nano-722F37?style=flat-square&labelColor=0D0D11" alt="YOLOv8-Nano"/> <img src="https://img.shields.io/badge/OpenCV-722F37?style=flat-square&labelColor=0D0D11" alt="OpenCV"/> <img src="https://img.shields.io/badge/SQLite-722F37?style=flat-square&labelColor=0D0D11" alt="SQLite"/> <img src="https://img.shields.io/badge/SSE-722F37?style=flat-square&labelColor=0D0D11" alt="SSE"/> <img src="https://img.shields.io/badge/gpiozero-722F37?style=flat-square&labelColor=0D0D11" alt="gpiozero"/> <img src="https://img.shields.io/badge/Raspberry_Pi_5-722F37?style=flat-square&labelColor=0D0D11" alt="Raspberry_Pi_5"/> |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0D0D11','primaryBorderColor':'#E5C158','primaryTextColor':'#F5F5F7','lineColor':'#9E2A2B','fontFamily':'monospace'}}}%%
flowchart LR
    CAM["Pi Camera"] --> GATE["OpenCV motion gate"] --> YOLO["YOLOv8-Nano"] --> SMOOTH["Median smoothing + 16 s grace window"] --> API
    BMP["BMP280 (I2C) indoor temp"] --> API
    OWM["OpenWeatherMap outdoor temp"] --> API
    API["Flask API"] --> DB[("SQLite")]
    API --> SSE["Server-Sent Events"] --> DASH["Live dashboard"]
    API --> CTRL["Control logic: occupancy + 24-26 C hysteresis"] --> RELAY["Relay board: fan, light 1, light 2"]
    classDef n fill:#0D0D11,stroke:#E5C158,color:#F5F5F7;
    class CAM,GATE,YOLO,SMOOTH,API,BMP,OWM,DB,SSE,DASH,CTRL,RELAY n;
```
<sub>AEGIS-Eco data flow. My part: the Flask backend with relay control, and the dashboard frontend.</sub>

### 🔶 [AI Cognitive Study Coach](https://github.com/shreya25bce11282-cpu/ai-cognitive-study-coach-)
*A study fatigue and burnout tracker.*

| | |
|---|---|
| **Problem** | Students notice burnout only after it has already hurt their performance. |
| **Approach** | Express and PostgreSQL backend with a React client that tracks study fatigue and surfaces it as feedback. |
| **Stack** | <img src="https://img.shields.io/badge/React-722F37?style=flat-square&labelColor=0D0D11" alt="React"/> <img src="https://img.shields.io/badge/Express-722F37?style=flat-square&labelColor=0D0D11" alt="Express"/> <img src="https://img.shields.io/badge/Node.js-722F37?style=flat-square&labelColor=0D0D11" alt="Node.js"/> <img src="https://img.shields.io/badge/PostgreSQL-722F37?style=flat-square&labelColor=0D0D11" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/JavaScript-722F37?style=flat-square&labelColor=0D0D11" alt="JavaScript"/> |


### 🔶 [Behavior Analysis Project](https://github.com/shreya25bce11282-cpu/Behavior-analysis-project)
*A theory-driven study of sleep, cognition and mood.*

| | |
|---|---|
| **Problem** | Black-box models can predict outcomes but cannot say why. |
| **Approach** | Variables are chosen from cognitive psychology (attention, working memory, cognitive load) and modelled with interpretable ML, so the results can be explained, not just scored. |
| **Stack** | <img src="https://img.shields.io/badge/Python-722F37?style=flat-square&labelColor=0D0D11" alt="Python"/> <img src="https://img.shields.io/badge/Jupyter-722F37?style=flat-square&labelColor=0D0D11" alt="Jupyter"/> <img src="https://img.shields.io/badge/Interpretable_ML-722F37?style=flat-square&labelColor=0D0D11" alt="Interpretable_ML"/> <img src="https://img.shields.io/badge/Cognitive_Load_Theory-722F37?style=flat-square&labelColor=0D0D11" alt="Cognitive_Load_Theory"/> |


### 🔶 [Document Q&amp;A System](https://github.com/shreya25bce11282-cpu/Document-Based-Question-Answering-System)
*Chat with your PDF and Word files.*

| | |
|---|---|
| **Problem** | Finding answers across several long documents is slow. |
| **Approach** | Upload PDF or DOCX files, query across multiple documents, keep per-session chat history and export answers. Calls the OpenAI API directly, with no LangChain. |
| **Stack** | <img src="https://img.shields.io/badge/Python-722F37?style=flat-square&labelColor=0D0D11" alt="Python"/> <img src="https://img.shields.io/badge/Streamlit-722F37?style=flat-square&labelColor=0D0D11" alt="Streamlit"/> <img src="https://img.shields.io/badge/OpenAI_API-722F37?style=flat-square&labelColor=0D0D11" alt="OpenAI_API"/> <img src="https://img.shields.io/badge/NLP-722F37?style=flat-square&labelColor=0D0D11" alt="NLP"/> |


### 🔶 [Campus Companion](https://github.com/shreya25bce11282-cpu/Campus-companion)
*A mental wellness platform for college freshers.*

| | |
|---|---|
| **Problem** | First-years deal with homesickness, academic pressure and social adjustment, often alone. |
| **Approach** | A mobile-first React 18 and TypeScript app with AI-driven emotional support, peer networks, counselling resources and Recharts-based progress views. |
| **Stack** | <img src="https://img.shields.io/badge/React_18-722F37?style=flat-square&labelColor=0D0D11" alt="React_18"/> <img src="https://img.shields.io/badge/TypeScript-722F37?style=flat-square&labelColor=0D0D11" alt="TypeScript"/> <img src="https://img.shields.io/badge/Tailwind_CSS-722F37?style=flat-square&labelColor=0D0D11" alt="Tailwind_CSS"/> <img src="https://img.shields.io/badge/Recharts-722F37?style=flat-square&labelColor=0D0D11" alt="Recharts"/> |


### 🔶 [Techfest 3D Interactive Website (UI/UX)](https://github.com/shreya25bce11282-cpu/Build-in-3D-techfest)
*A cinematic 3D site for Techfest, IIT Bombay.*

| | |
|---|---|
| **Problem** | Make a festival site feel like an experience, without dropping frames. |
| **Approach** | A procedural scene using InstancedMeshes for particle rings, with GSAP ScrollTrigger wired to the Three.js camera so scrolling flies you through the structures. Bloom post-processing and a glassmorphism UI. |
| **Stack** | <img src="https://img.shields.io/badge/React-722F37?style=flat-square&labelColor=0D0D11" alt="React"/> <img src="https://img.shields.io/badge/Three.js-722F37?style=flat-square&labelColor=0D0D11" alt="Three.js"/> <img src="https://img.shields.io/badge/React_Three_Fiber-722F37?style=flat-square&labelColor=0D0D11" alt="React_Three_Fiber"/> <img src="https://img.shields.io/badge/GSAP-722F37?style=flat-square&labelColor=0D0D11" alt="GSAP"/> <img src="https://img.shields.io/badge/Framer_Motion-722F37?style=flat-square&labelColor=0D0D11" alt="Framer_Motion"/> <img src="https://img.shields.io/badge/Vite-722F37?style=flat-square&labelColor=0D0D11" alt="Vite"/> |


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

## 🛠️ Tech Stack &amp; Languages

<div align="center">

<h4>🧠 AI & Machine Learning</h4>
<p>
<img src="https://img.shields.io/badge/Python-722F37?style=for-the-badge&logo=python&logoColor=E5C158&labelColor=0D0D11" alt="Python"/>
<img src="https://img.shields.io/badge/Scikit--learn-722F37?style=for-the-badge&logo=scikitlearn&logoColor=E5C158&labelColor=0D0D11" alt="Scikit--learn"/>
<img src="https://img.shields.io/badge/NLTK-722F37?style=for-the-badge&logo=python&logoColor=E5C158&labelColor=0D0D11" alt="NLTK"/>
<img src="https://img.shields.io/badge/OpenAI_API-722F37?style=for-the-badge&logo=openai&logoColor=E5C158&labelColor=0D0D11" alt="OpenAI_API"/>
<img src="https://img.shields.io/badge/YOLOv8-722F37?style=for-the-badge&logo=opencv&logoColor=E5C158&labelColor=0D0D11" alt="YOLOv8"/>
<img src="https://img.shields.io/badge/OpenCV-722F37?style=for-the-badge&logo=opencv&logoColor=E5C158&labelColor=0D0D11" alt="OpenCV"/>
<img src="https://img.shields.io/badge/Jupyter-722F37?style=for-the-badge&logo=jupyter&logoColor=E5C158&labelColor=0D0D11" alt="Jupyter"/>
</p>

<h4>🌐 Web Development</h4>
<p>
<img src="https://img.shields.io/badge/JavaScript-722F37?style=for-the-badge&logo=javascript&logoColor=E5C158&labelColor=0D0D11" alt="JavaScript"/>
<img src="https://img.shields.io/badge/TypeScript-722F37?style=for-the-badge&logo=typescript&logoColor=E5C158&labelColor=0D0D11" alt="TypeScript"/>
<img src="https://img.shields.io/badge/React-722F37?style=for-the-badge&logo=react&logoColor=E5C158&labelColor=0D0D11" alt="React"/>
<img src="https://img.shields.io/badge/Node.js-722F37?style=for-the-badge&logo=nodedotjs&logoColor=E5C158&labelColor=0D0D11" alt="Node.js"/>
<img src="https://img.shields.io/badge/Express-722F37?style=for-the-badge&logo=express&logoColor=E5C158&labelColor=0D0D11" alt="Express"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-722F37?style=for-the-badge&logo=tailwindcss&logoColor=E5C158&labelColor=0D0D11" alt="Tailwind_CSS"/>
<img src="https://img.shields.io/badge/HTML5-722F37?style=for-the-badge&logo=html5&logoColor=E5C158&labelColor=0D0D11" alt="HTML5"/>
<img src="https://img.shields.io/badge/CSS3-722F37?style=for-the-badge&logo=css3&logoColor=E5C158&labelColor=0D0D11" alt="CSS3"/>
<img src="https://img.shields.io/badge/Vite-722F37?style=for-the-badge&logo=vite&logoColor=E5C158&labelColor=0D0D11" alt="Vite"/>
</p>

<h4>🧊 3D & Creative Tech</h4>
<p>
<img src="https://img.shields.io/badge/Three.js-722F37?style=for-the-badge&logo=threedotjs&logoColor=E5C158&labelColor=0D0D11" alt="Three.js"/>
<img src="https://img.shields.io/badge/React_Three_Fiber-722F37?style=for-the-badge&logo=react&logoColor=E5C158&labelColor=0D0D11" alt="React_Three_Fiber"/>
<img src="https://img.shields.io/badge/GSAP-722F37?style=for-the-badge&logo=greensock&logoColor=E5C158&labelColor=0D0D11" alt="GSAP"/>
<img src="https://img.shields.io/badge/Framer_Motion-722F37?style=for-the-badge&logo=framer&logoColor=E5C158&labelColor=0D0D11" alt="Framer_Motion"/>
</p>

<h4>🔌 Backend, Data & Hardware</h4>
<p>
<img src="https://img.shields.io/badge/Flask-722F37?style=for-the-badge&logo=flask&logoColor=E5C158&labelColor=0D0D11" alt="Flask"/>
<img src="https://img.shields.io/badge/PostgreSQL-722F37?style=for-the-badge&logo=postgresql&logoColor=E5C158&labelColor=0D0D11" alt="PostgreSQL"/>
<img src="https://img.shields.io/badge/SQLite-722F37?style=for-the-badge&logo=sqlite&logoColor=E5C158&labelColor=0D0D11" alt="SQLite"/>
<img src="https://img.shields.io/badge/Streamlit-722F37?style=for-the-badge&logo=streamlit&logoColor=E5C158&labelColor=0D0D11" alt="Streamlit"/>
<img src="https://img.shields.io/badge/Raspberry_Pi-722F37?style=for-the-badge&logo=raspberrypi&logoColor=E5C158&labelColor=0D0D11" alt="Raspberry_Pi"/>
<img src="https://img.shields.io/badge/Verilog-722F37?style=for-the-badge&logo=v&logoColor=E5C158&labelColor=0D0D11" alt="Verilog"/>
</p>

<h4>🛠️ Tools</h4>
<p>
<img src="https://img.shields.io/badge/Git-722F37?style=for-the-badge&logo=git&logoColor=E5C158&labelColor=0D0D11" alt="Git"/>
<img src="https://img.shields.io/badge/GitHub-722F37?style=for-the-badge&logo=github&logoColor=E5C158&labelColor=0D0D11" alt="GitHub"/>
<img src="https://img.shields.io/badge/Canva-722F37?style=for-the-badge&logo=canva&logoColor=E5C158&labelColor=0D0D11" alt="Canva"/>
</p>

</div>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""/></div>

## 📊 GitHub Stats

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=shreya25bce11282-cpu&show_icons=true&include_all_commits=true&bg_color=0D0D11&title_color=E5C158&icon_color=E5C158&text_color=F5F5F7&border_color=722F37&ring_color=E5C158&hide_border=false" alt="GitHub stats"/>
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=shreya25bce11282-cpu&layout=compact&langs_count=8&bg_color=0D0D11&title_color=E5C158&icon_color=E5C158&text_color=F5F5F7&border_color=722F37" alt="Top languages"/>

<br/>

<img src="https://streak-stats.demolab.com?user=shreya25bce11282-cpu&background=0D0D11&ring=E5C158&fire=E5C158&currStreakNum=F5F5F7&sideNums=F5F5F7&currStreakLabel=E5C158&sideLabels=F5F5F7&dates=F5F5F7&stroke=722F37&border=722F37" alt="Contribution streak"/>

</div>

<div align="center"><img src="assets/divider.svg" width="100%" alt=""/></div>

<div align="center">

### 📬 Let's Connect

<a href="https://www.linkedin.com/in/YOUR-LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-722F37?style=for-the-badge&logo=linkedin&logoColor=E5C158&labelColor=0D0D11" alt="LinkedIn"/></a>
<a href="https://YOUR-PORTFOLIO.example"><img src="https://img.shields.io/badge/Portfolio-722F37?style=for-the-badge&logo=googlechrome&logoColor=E5C158&labelColor=0D0D11" alt="Portfolio"/></a>
<a href="mailto:YOUR-EMAIL@example.com"><img src="https://img.shields.io/badge/Email-722F37?style=for-the-badge&logo=gmail&logoColor=E5C158&labelColor=0D0D11" alt="Email"/></a>

<sub><i>Built with curiosity, caffeine and a lot of wine-red and gold.</i></sub>

</div>
