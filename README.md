<!-- ═══════════════════════════════  HEADER  ═══════════════════════════════ -->
<div align="center">

<img src="./assets/header.svg" width="100%" alt="Yash Joshi — AI/ML Engineer · Agentic AI · Applied Deep Learning"/>

<a href="https://github.com/joshiyash710">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=7DF9FF&center=true&vCenter=true&width=760&lines=Building+Agentic+AI+that+reasons%2C+retrieves+%26+acts;LangGraph+%C2%B7+RAG+(CRAG+%2F+Self-RAG)+%C2%B7+MCP+%C2%B7+FastAPI;First-author+researcher+%C2%B7+CNN-Transformer+%40+ICOSAAS+2026;Incoming+AI%2FML+Engineer+%40+TCS+%C2%B7+Open+to+AI+internships" alt="Typing SVG"/>
</a>

<p>
  <a href="https://linkedin.com/in/yashjoshi710"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://joshiyash710.github.io"><img src="https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:joshiyash710@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://instagram.com/joshiyash710"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Open_to_AI%2FML_Internships_(Jan–Jun_2027)-22C55E?style=flat-square&logo=rocket&logoColor=white" alt="Open to internships"/>
  <img src="https://img.shields.io/badge/Based_in-Gujarat%2C_India-0EA5E9?style=flat-square&logo=googlemaps&logoColor=white" alt="Location"/>
  <a href="https://visitcount.itsvg.in"><img src="https://visitcount.itsvg.in/api?id=joshiyash710&icon=6&color=6" alt="Profile views"/></a>
</p>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 🧠 `whoami`

```python
from dataclasses import dataclass, field

@dataclass
class YashJoshi:
    role:       str  = "AI/ML Engineer · Agentic Systems Builder"
    education:  str  = "B.Tech IT @ DEPSTAR, CHARUSAT · CGPA 9.13 · Class of 2027"
    next_stop:  str  = "Incoming AI/ML Engineer @ TCS (Prime)"
    leadership: str  = "Student Placement Coordinator · Batch 2027"
    research:   str  = "First author · CNN–Transformer leukemia detection · ICOSAAS 2026"
    stack:      list = field(default_factory=lambda: [
        "LangGraph", "LangChain", "MCP", "FastAPI", "PyTorch", "React"])
    open_to:    list = field(default_factory=lambda: [
        "AI/ML & Agentic AI internships (Jan–Jun 2027)", "Research collaborations"])

    def build(self, idea: str):
        return deploy(evaluate(agent(retrieve(idea))))   # notebook → production 🚀
```

<div align="center">

### 🛰️ Live agent trace

<img src="./assets/agent-terminal.svg" width="88%" alt="An animated ReAct agent trace answering 'Who is Yash Joshi?'"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 🔭 Right Now

- ⚖️ **ContractSentinel is live**: an AI legal-contract analyst built on LangGraph with CRAG, Self-RAG and MCP. Currently pitching it at the **Homingo Hackathon**
- 🧭 **Building PlacementOS**: an AI career-intelligence OS for students (Career Digital Twin, Skill Evidence Graph, Career GPS, Next-Best-Action), for web and mobile
- 📄 **Published research**: first-author paper on CNN–Transformer fusion for leukemia cell detection, presented at **ICOSAAS 2026, Bali**
- 🎓 **Placement Coordinator** for Batch 2027 at CHARUSAT, connecting my batch with recruiters
- 💬 **Ask me about**: Agentic AI · LangGraph · RAG evaluation · MCP · PyTorch · FastAPI · MERN

<img src="./assets/divider.svg" width="100%" alt=""/>

## ⚡ Flagship: ContractSentinel

<table>
<tr>
<td width="58%" valign="top">

**AI-powered legal contract analysis**, from upload to risk insight.

A multi-step **LangGraph** pipeline that grades its own retrieval (**CRAG**), checks its answers against the source (**Self-RAG**) and calls external tools via the **Model Context Protocol**. I designed the AI pipeline and backend and wrote the security and privacy architecture. It's deployed on Vercel with a Turso (libSQL) database.

<p>
  <a href="https://contract-sentinel-eta.vercel.app"><img src="https://img.shields.io/badge/▶_Live_Demo-7C3AED?style=for-the-badge" alt="Live demo"/></a>
  <a href="https://github.com/joshiyash710/Contract_Sentinel"><img src="https://img.shields.io/badge/Source-181717?style=for-the-badge&logo=github" alt="Source"/></a>
</p>

`LangGraph` `CRAG` `Self-RAG` `MCP` `FastAPI` `Turso` `Vercel`

</td>
<td width="42%" valign="top">

```mermaid
flowchart TD
    A["📄 Contract"] --> B["Chunk + Embed"]
    B --> C{{"LangGraph<br/>Orchestrator"}}
    C --> D["CRAG<br/>grade · correct"]
    C --> E["MCP Tools"]
    D --> F["Self-RAG<br/>verify grounding"]
    E --> F
    F --> G["⚖️ Risk Report"]
    classDef n fill:#1E1B4B,stroke:#A78BFA,color:#E0E7FF
    classDef h fill:#4C1D95,stroke:#7DF9FF,color:#FFFFFF
    class A,B,D,E,F,G n
    class C h
```

</td>
</tr>
</table>

## 🚀 Featured Projects

### 🤖 Agentic AI & GenAI

| Project | What it does | Stack |
|:--|:--|:--|
| **[AgenticAI-LangGraph](https://github.com/joshiyash710/AgenticAI-LangGraph)** | Multi-tool ReAct agent: web search, calculator, stock prices and RAG tools, with **MCP integration**, SQLite persistent memory, LangSmith tracing and a FastAPI backend | `LangGraph` `MCP` `FastAPI` `SQLite` `LangSmith` |
| **[VidMind AI](https://github.com/joshiyash710/VidMind-AI)** 🏆 *48-hr hackathon* | RAG learning companion for YouTube with hybrid RAG routing, Exam Mode, a Confusion Detector and cross-video playlist intelligence. Built at **OceanLab × CHARUSAT Hacks 2026** | `LangChain` `FAISS` `FastAPI` `OpenAI` `React` |
| **PlacementOS** 🚧 *in progress* | AI career and placement OS: a Career Digital Twin, Skill Evidence Graph, JD Memory and a Career GPS that recommends the next best action | `LLMs` `RAG` `React` `FastAPI` |
| **n8n Meeting Automation** | End-to-end AI meeting workflow: Calendar → Docs/Sheets → HTML Gmail summaries → Jira tasks through an approval webhook | `n8n` `GPT-4o-mini` `Google Workspace` `Jira` |
| **[GenAI-Using-LangChain](https://github.com/joshiyash710/GenAI-Using-LangChain)** | Experiments with chains, agents, memory, tools and prompt engineering | `Python` `LangChain` `OpenAI` |
| **[Conversational-Currency-Converter](https://github.com/joshiyash710/Conversational-Currency-Converter)** | LLM-powered conversational interface for natural-language currency conversion | `Python` `LangChain` |

### 🔬 Research & Deep Learning

| Project | What it does | Stack |
|:--|:--|:--|
| **Leukemia CNN–Transformer** 📄 *ICOSAAS 2026* | *"Fusion of Local Convolutional Features and Global Attention for Automated Leukemia Cell Detection."* ResNet-50 + Transformer encoder with feature-level MIM pretraining, Optuna HPO and Grad-CAM + attention explainability. **~85.8% accuracy** (stratified 3-fold CV, C-NMC) | `PyTorch` `ResNet-50` `Optuna` `Grad-CAM` |
| **[Face-Mask-Detector](https://github.com/joshiyash710/Face-Mask-Detector)** | Real-time face-mask detection with deep learning and computer vision | `TensorFlow` `OpenCV` |
| **[Email-Spam-Classifier](https://github.com/joshiyash710/Email-Spam-Classifier)** | NLP spam classifier with TF-IDF features and ensemble models | `NLTK` `Scikit-learn` |
| **[Duplicate-Question-Pairs-NLP](https://github.com/joshiyash710/Duplicate-Question-Pairs-NLP)** | Detects Quora-style duplicate questions by semantic similarity | `NLP` `Python` |
| **[Laptop-Price-Predictor](https://github.com/joshiyash710/Laptop-Price-Predictor)** | Regression pipeline that predicts laptop prices from hardware specs | `Scikit-learn` `Pandas` |

<details>
<summary><b>🌐 Full-Stack & Mobile (click to expand)</b></summary>
<br/>

| Project | What it does | Stack |
|:--|:--|:--|
| **JobHunt Portal** | Job portal with Student and Recruiter roles, JWT auth, Redux Toolkit and REST APIs | `MERN` `Redux` `JWT` |
| **Farmer Resource Rental** | Multi-role platform for renting farm equipment (Admin, Zilla and Village staff) | `MERN` `RBAC` |
| **Real-time Chat App** | Live messaging with Socket.io rooms and online-presence indicators | `React` `Node.js` `Socket.io` |
| **DocLense** | Flutter OCR document scanner with Hive persistence and a glassmorphism UI | `Flutter` `ML Kit` `Hive` |

</details>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 🧬 Experience & Milestones

| | Role / Milestone | Highlights |
|:--:|:--|:--|
| 💼 | **AI/ML Engineer (incoming)**, TCS Prime | Cleared TCS NQT → Prime interviews → offer in AI/ML Engineering |
| 📄 | **First Author**, ICOSAAS 2026 (Bali) | CNN–Transformer leukemia detection, with B. Kanani, M. Patel and V. Soni, supervised by Dr. Dweepna Garg |
| 🏆 | **Hackathon Builder**, OceanLab × CHARUSAT Hacks 2026 | Shipped VidMind AI end to end in 48 hours as Team ReACTors |
| 🤖 | **Generative AI Intern**, Prodigy InfoTech | GPT-2 fine-tuning and image-generation pipelines |
| 📊 | **Data Science Intern**, Oasis Infobyte | Five end-to-end ML projects: classification, regression and EDA |
| 🎓 | **Student Placement Coordinator**, CHARUSAT | Runs placement coordination for Batch 2027 |

<img src="./assets/divider.svg" width="100%" alt=""/>

## 🛠️ Tech Stack

<div align="center">

| Domain | Tools |
|:--:|:--|
| **🦜 LLM & Agents** | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-4C1D95?style=flat-square&logo=langchain&logoColor=white) ![LangSmith](https://img.shields.io/badge/LangSmith-0F172A?style=flat-square&logo=langchain&logoColor=7DF9FF) ![MCP](https://img.shields.io/badge/MCP-111827?style=flat-square) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) |
| **🧠 ML / DL** | <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow,sklearn,opencv,anaconda&theme=dark" alt="ML"/> |
| **⚙️ Backend & APIs** | <img src="https://skillicons.dev/icons?i=fastapi,nodejs,express,postman&theme=dark" alt="Backend"/> |
| **🌐 Frontend & Mobile** | <img src="https://skillicons.dev/icons?i=react,nextjs,redux,tailwind,flutter,dart&theme=dark" alt="Frontend"/> |
| **🗄️ Data & Cloud** | <img src="https://skillicons.dev/icons?i=mongodb,mysql,sqlite,aws,gcp,docker,kubernetes,vercel&theme=dark" alt="Cloud"/> |
| **🧰 Languages & Tools** | <img src="https://skillicons.dev/icons?i=cpp,js,git,github,githubactions,linux,vscode&theme=dark" alt="Tools"/> |

</div>

## 🏅 Certifications

<div align="center">

| | Issuer | Certification |
|:--:|:--|:--|
| 🧠 | **DeepLearning.AI** | Deep Learning Specialization |
| 🏢 | **IBM** | AI / ML Certification |
| ☁️ | **AWS Academy** | Cloud Developing |
| 🪟 | **Microsoft** | Azure / AI Fundamentals |
| 📚 | **NPTEL** | Computer Science Courses |
| 🎓 | **Edureka** | ML & Web Development |

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## 📊 Training Metrics *(a.k.a. GitHub stats)*

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=joshiyash710&show_icons=true&include_all_commits=true&hide_border=true&bg_color=0D1117&title_color=7DF9FF&icon_color=A78BFA&text_color=C9D1D9&ring_color=F472B6&custom_title=Model%20Performance" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=joshiyash710&layout=compact&hide_border=true&bg_color=0D1117&title_color=7DF9FF&text_color=C9D1D9&custom_title=Token%20Distribution" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=joshiyash710&hide_border=true&background=0D1117&ring=A78BFA&fire=F472B6&currStrkLabel=7DF9FF&sideLabels=C9D1D9&dates=8B949E&sideNums=FFFFFF&currStrkNum=FFFFFF" alt="GitHub streak"/>

<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=joshiyash710&bg_color=0D1117&color=7DF9FF&line=A78BFA&point=F472B6&area=true&area_color=7C3AED&hide_border=true&custom_title=Loss%20goes%20down%2C%20commits%20go%20up" alt="Contribution graph"/>

</div>

## 🐍 Neural Snake: Eating My Contribution Graph

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/joshiyash710/joshiyash710/output/neural-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/joshiyash710/joshiyash710/output/neural-snake.svg"/>
  <img alt="Snake animation eating the contribution graph" src="https://raw.githubusercontent.com/joshiyash710/joshiyash710/output/neural-snake-dark.svg"/>
</picture>
</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

<div align="center">

```python
while alive:
    learn(); build(); ship()   # repeat until AGI 🤖
```

**⭐ If something here sparks an idea, let's build it together.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:05070F,50:4C1D95,100:0E7490&height=120&section=footer" width="100%" alt=""/>

</div>
