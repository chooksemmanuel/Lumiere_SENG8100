# Lumière — SENG 8100 Assignment 3

**AI-Powered Inclusive Foundation & Makeup Coaching App**

---

## Team

| Name | Role |
|------|------|
| Emmanuel Ihejiamaizu | Scrum Master · Full-Stack Dev |
| Liggia Elena Taboada Cruz | Product Owner · Full-Stack Dev |
| Chao-Chung Liu | AI & Computer Vision |
| Zhuoran Zhang | Data & Recommendation Logic |

---

## Submission Contents

| File | Description |
|------|-------------|
| `Lumiere_Final_Presentation_v4.pptx` | 16-slide deck documenting the Week 1–12 journey — research, problem statement, personas, use cases, story mapping, Azure Boards, sprint ceremonies, ML pipeline, prototype demo, and Phase 2 roadmap |
| `Lumiere_ML_Notebook_v2.ipynb` | Live end-to-end ML pipeline — MediaPipe face landmark detection + Claude claude-opus-4-5 Vision skin analysis + foundation shade recommendation engine |

---

## About Lumière

Lumière is an AI-powered inclusive foundation matching and makeup coaching app. It addresses a critical gap: existing beauty apps do not recognize or accommodate visible skin conditions like vitiligo, Port-Wine Stains, or sensitive skin — affecting hundreds of millions of people globally.

**Core ML Pipeline:**
1. Photo uploaded via React frontend
2. MediaPipe Face Mesh detects 468 facial landmarks → 5 regions extracted
3. Claude claude-opus-4-5 Vision analyses each region → Fitzpatrick scale, undertone, imperfections
4. Colour aggregation → dominant skin type + inter-region delta
5. Foundation recommendation engine → matched shades from Fenty Beauty, MAC, Maybelline

---

## Running the Notebook

**Requirements:**
```bash
pip install mediapipe anthropic Pillow numpy opencv-python-headless ipython
```

**Steps:**
1. Open `Lumiere_ML_Notebook_v2.ipynb` in Jupyter or VS Code
2. In **Section 2**, paste your Anthropic API key:
   ```python
   ANTHROPIC_API_KEY = "sk-ant-your-key-here"
   ```
3. Click **Run All**
4. The notebook will download the MediaPipe model (~30MB, one time only), analyse the embedded test photo, and display full skin analysis results + foundation recommendations

> **Note:** The test photo is embedded directly in the notebook as base64 — no external files required.

---

## GitHub Repositories

| Repo | Description |
|------|-------------|
| [Front_Lumiere](https://github.com/liggiaelena/Front_Lumiere) | React + Vite frontend |
| [Back_Lumiere](https://github.com/liggiaelena/Back_Lumiere) | FastAPI Python backend |

---

*SENG 8100 — Agile Software Prototyping · Week 14 Final Submission*
