cat > update-readme.py <<'PY'
import base64
import json
import subprocess
import sys
from pathlib import Path

OWNER = "saichintamani"
REPO = "saichintamani"
PATH = "README.md"
ENDPOINT = f"repos/{OWNER}/{REPO}/contents/{PATH}"

def gh(*args):
    result = subprocess.run(
        ["gh", "api", *args],
        capture_output=True,
        text=True,
    )
    if result.returncode:
        print(result.stderr, file=sys.stderr)
        raise SystemExit(result.returncode)
    return result.stdout

def replace_once(text, old, new):
    if old not in text:
        raise RuntimeError(f"Expected text not found:\n{old[:160]}")
    return text.replace(old, new, 1)

payload = json.loads(gh(ENDPOINT, "--ref", "main"))
readme = base64.b64decode(payload["content"]).decode("utf-8")
sha = payload["sha"]

old_typing = "Built+Lumina+%E2%80%94+ISRO+Lunar+Digital+Twin;Architecting+Samvaad+AI,+PrepMind+AI,+and+MediReach+AI;Building+Agentic+IDEs+%26+MCP+Protocols;Multi-Agent+Orchestration+%7C+NLP+%7C+LLMs;10%2B+Certifications+%7C+Always+Shipping;AI+Engineering+Student+%40+GHRCE+Nagpur"
new_typing = "AI+Engineering+Student;Computer+Vision;Machine+Learning;Multi-Agent+Systems;LUMINA;AOS+and+AIDP;MCP+Development;SIH+2026;Bharatiya+Antariksh+Hackathon+2026;AI+Research+and+Engineering"
readme = replace_once(readme, old_typing, new_typing)

readme = readme.replace(
    "https://www.linkedin.com/in/sai-chintamani-a87b5b315",
    "https://www.linkedin.com/in/sai-chintamani",
)

readme = replace_once(
    readme,
    "education:   B.Tech AI Engineering, GHRCE Nagpur (2nd Year)",
    "education:   B.Tech in Artificial Intelligence Engineering, GHRCE Nagpur (Third Year)\n"
    "cgpa:        8.52/10\n"
    "graduation:  2028",
)

readme = replace_once(
    readme,
    "- 🎓 2nd-year **B.Tech in AI Engineering** @ G.H. Raisoni College of Engineering, Nagpur",
    "- 🎓 Third-year **B.Tech in Artificial Intelligence Engineering** @ "
    "G.H. Raisoni College of Engineering, Nagpur — CGPA: **8.52/10**, "
    "expected graduation: **2028**",
)

readme = readme.replace(
    "https://portfolio-delta-two-qf280bbhsg.vercel.app/",
    "https://sai-chintamani-portfolio.vercel.app/",
)

experience_marker = "- 🌍 Based in Nagpur — into solo travel & photography when not building\n"
experience_block = """- 🌍 Based in Nagpur — into solo travel & photography when not building

---

## 💼 Professional Experience & 2026 Milestones

| Organization | Role / Program | Duration | Focus |
|---|---|---|---|
| **Proteus Arc** | Machine Learning Head Intern | 6 October 2026 – 6 January 2027 | Machine learning and practical AI/ML engineering |
| **Intellipaat** | AI & Data Science Program | November 2025 – December 2026 | Academic association with **IIT Indore** |

### 🏆 2026 Hackathon Achievements

- **Smart India Hackathon 2026** — Selected at the internal college-level stage and nominated/selected for the national-level selection stage.
- **Bharatiya Antariksh Hackathon 2026** — Successfully cleared Round 1. [Verify credential](https://certificate.hack2skill.com/verify/2026H2S06BAH-P34727).
- **GSoC 2027 preparation** — Ongoing open-source preparation focused on **Computer Vision**, with Python as a secondary area. I am contributing to my understanding of established repositories and improving implementation skills; I have not been selected or accepted.
"""
readme = replace_once(readme, experience_marker, experience_block)

readme = replace_once(
    readme,
    "    AI & ML\n      LLM Orchestration",
    "    AI & ML\n      Machine Learning\n      Deep Learning\n"
    "      Computer Vision\n      Natural Language Processing\n"
    "      Generative AI\n      LLM Orchestration",
)

readme = replace_once(
    readme,
    "      Supabase\n    DevOps & Tools",
    "      Supabase\n      SQL\n      Data Analysis\n    DevOps & Tools",
)

readme = readme.replace(
    "<i>🔭 Currently exploring multi-agent orchestration & EdTech for engineering students in India</i>",
    "<i>🔭 Currently focused on computer vision, multi-agent systems, semantic search, and AI engineering</i>",
)

lumina_old = "https://antigravity-faxkdjo57-sai-chintamanis-projects.vercel.app/"
lumina_new = "https://lumina-zeta-sand.vercel.app/"
readme = readme.replace(lumina_old, lumina_new)

readme = readme.replace(
    "| **MediReach AI** | 🌐 [Live Demo Link in Repo](https://github.com/saichintamani/medireach) "
    "| Interact with the rural healthcare multi-agent system. |",
    "| **MediReach AI** | 🌐 [medireach-gamma.vercel.app](https://medireach-gamma.vercel.app/) "
    "| Interact with the rural and emergency healthcare platform. |",
)

projects_start = readme.index("## 📌 Projects Portal")
live_start = readme.index(
    "---\n\n## 🚀 Live Deployments & Demonstrations",
    projects_start,
)

projects_block = """## 📌 Projects Portal

<table align="center" width="100%">
<tr>
<td width="50%" valign="top">

### 🌕 [LUMINA — Lunar Mission Intelligence](https://github.com/saichintamani/Lumina-)
A production-ready AI-powered lunar mission intelligence platform.

🤖 `3D Lunar Environment` · 🚙 `Rover Swarm` · 🧭 `A* Path Planning` · 🧠 `Browser AI Assistant`

Includes a 3D lunar environment, rover swarm simulation, A* path planning, mission timeline, and browser-based AI assistant.

[![Live Demo](https://img.shields.io/badge/🌐_LIVE-Visit_Platform-00C7FF?style=flat-square)](https://lumina-zeta-sand.vercel.app/)

</td>
<td width="50%" valign="top">

### 🛰️ AOS — AI-Oriented System Project
An AI-oriented system project included in my major portfolio.

`AI-Oriented System` · `Portfolio Project`

Detailed implementation claims are intentionally limited to verified project documentation.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 [MCP Semantic Search Engine](https://github.com/saichintamani/sai-roadmap-mcp)
A Model Context Protocol server with a **from-scratch semantic search engine**.

🐍 `Python/NumPy` · 📊 `TF-IDF + SVD` · 🔤 `LSA + PMI Bigrams` · 🔌 `MCP Protocol`

Uses Latent Semantic Analysis, PMI-based bigram detection, and a baseline Word2Vec implementation. It does not depend on external search APIs.

</td>
<td width="50%" valign="top">

### 🏥 [MediReach AI](https://github.com/saichintamani/MediReach-AI)
An AI-powered rural and emergency healthcare platform.

🖥️ `Next.js` · ✨ `Gemini` · 📍 `Google Places` · 🛡️ `Prompt-Injection Defenses`

[![Live Demo](https://img.shields.io/badge/🌐_LIVE-Visit_Platform-00C7FF?style=flat-square)](https://medireach-gamma.vercel.app/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧪 [AIDP — AI Interpretability and Detection Platform](https://github.com/saichintamani/AIDP)
A temporal leakage detection and mechanistic interpretability engine for ML auditing.

🔍 `Temporal Leakage Detection` · 🧠 `Mechanistic Interpretability` · 🧪 `14 Mechanistic Tests`

[![Live Demo](https://img.shields.io/badge/🌐_LIVE-Explore_AIDP-00C7FF?style=flat-square)](https://aidp-platform.vercel.app)

</td>
<td width="50%" valign="top">

### 📖 [PrepMind AI](https://github.com/saichintamani/PrepMind-Ai)
An elite EdTech SaaS platform designed to supercharge Indian engineering students' placement preparation.

🖥️ `React/Vite` · 🎯 `DSA IDE` · 🧠 `GPT-4o`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🗣️ [Samvaad AI](https://github.com/saichintamani/SamvaadAI)
An advanced conversational intelligence platform providing seamless multi-lingual voice and text interactions.

🤖 `Real-time AI` · 🎙️ `Speech-to-Text` · 🧠 `LLM Orchestration`

</td>
<td width=\"50%\" valign=\"top\">

### 🍪 [OREO Landing Page](https://github.com/saichintamani/OREO-Landing-Page)
A premium, highly animated single-page brand site.

🎨 `Vanilla JS` · ✨ `Scroll Reveal` · 🖱️ `Custom Cursor`

</td>
</tr>
</table>

📄 [Browse all project repositories →](https://github.com/saichintamani?tab=repositories)
"""
readme = readme[:projects_start] + projects_block + readme[live_start:]

readme = readme.replace(
    "antigravity-faxkdjo57-sai-chintamanis-projects.vercel.app/",
    "lumina-zeta-sand.vercel.app/",
)

# Update the live deployment table entries.
readme = readme.replace(
    "| 🌕 **Lumina — ISRO Lunar Twin**",
    "| 🌕 **Lumina — Lunar Mission Intelligence**",
)
medline = "| **MediReach AI** | 🌐 [medireach-gamma.vercel.app](https://medireach-gamma.vercel.app/) | Interact with the rural and emergency healthcare platform. |"
if medline in readme:
    readme = readme.replace(
        medline,
        medline
        + "\n| **AIDP** | 🌐 [aidp-platform.vercel.app](https://aidp-platform.vercel.app) "
          "| Explore temporal leakage detection and mechanistic interpretability workflows. |",
        1,
    )

updated = base64.b64encode(readme.encode("utf-8")).decode("ascii")

request = {
    "message": "Update profile README for 2026",
    "content": updated,
    "sha": sha,
    "branch": "main",
}

tmp = Path("/tmp/saichintamani-readme-update.json")
tmp.write_text(json.dumps(request))

gh(
    "--method", "PUT",
    ENDPOINT,
    "--input", str(tmp),
)

print("README.md updated successfully.")
PY

python3 update-readme.py
