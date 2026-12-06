# 👋 Elijah Raines

### 📊 Data & Operations Analyst | 🤖 Applied AI & Machine Learning Portfolio

📍 **Houston, TX 77083** &nbsp;|&nbsp; 💻 **GitHub:** [github.com/Eraines12](https://github.com/Eraines12)

> **Who I Am:** An operations and inventory leader with **8+ years of hands-on warehouse and staff training experience**, combining real-world supply chain accuracy with **SQL, Python, and machine learning evaluation**. Over two semesters as a **Technical Team Leader**, I led peers from messy raw data all the way to tested, documented AI prototypes.

---

## 🏆 Top 3 Featured Projects

### 1️⃣ MindDial AI — Clock-Drawing Feature Evaluation Prototype

🔗 **Repository:** [Meom\_Proxy\_Clock\_Project](https://github.com/Eraines12/Meom_Proxy_Clock_Project) &nbsp;|&nbsp; 👑 **Role:** Team Leader & Primary Engineer (`56` commits)

- 🎯 **What It Does (In Plain English):** Evaluates digitized handwritten clock drawings across **4 visual checkpoints** (*Closed Circle*, *All 12 Numbers*, *Correct Number Position*, and *Correct Hands*) to generate a `0–4` completeness score. *(Built as an academic technical prototype—not a medical diagnostic tool.)*
- 🧹 **Data Cleaning & Quality Audit:**
    - Started with `400` raw clock-drawing images (NHATS Round 14 dataset).
    - Removed **`25` records with conflicting labels** and **`12` duplicate images**, leaving **`363` verified records** (`1,452` binary labels).
    - Standardized every image (EXIF orientation fix, RGB conversion, `224×224` resizing/padding) and split cleanly into `254` Train / `54` Validation / `55` Test images (`seed=42`).
- 📈 **Model Results (`ResNet50` — Keras / TensorFlow):**
    - ✅ **Binary Feature Accuracy:** `79.55%` (`175 / 220` test predictions)
    - 🎯 **Within-1-Point Score Match:** `83.64%` (`46 / 55` test drawings)
    - 📏 **Exact Score Match (`0–4`):** `40.00%` (`22 / 55`) &nbsp;|&nbsp; **Mean Absolute Error:** `0.8182`
    - 🔍 **Honest Error Analysis:** Documented that the model over-predicts "pass" on open circles and has lower precision (`54.17%`) on number placement—showing why transparent reporting matters more than cherry-picking one high number.
- 🛠️ **What I Personally Built:**
    - Designed the accessible web test interface with 18+ gating.
    - Engineered the `FastAPI` + `Uvicorn` inference service, automated tests, and Netlify proxy routing.
    - Led repository organization, team coordination, and limitation documentation.

---

### 2️⃣ DataProxy — Applied AI & Image Generation Modeling

🔗 **Repository:** [DataProxy](https://github.com/Eraines12/DataProxy) &nbsp;|&nbsp; 👑 **Role:** Team Leader (`ITAI 2376` — 5 Team Deliverables)

- 🎯 **What It Does (In Plain English):** A multi-project applied AI portfolio where I led repository standards, pull-request reviews, and final deliverable assembly across five modules—highlighted by a **conditional diffusion model** that learns to generate clothing images from noise.
- 🧪 **Featured Technical Build (Fashion-MNIST Diffusion Model):**
    - **Dataset:** `60,000` grayscale clothing images (`28×28`, `10` categories), split `80/20` into `48,000` training and `12,000` validation images.
    - **Model:** Class-conditioned U-Net (`1.6M` trainable parameters) trained in **PyTorch** on a Tesla T4 GPU (`100` diffusion steps).
    - **Training Progress:** Validation error dropped steadily from `0.1529` (Epoch 1) to `0.1145` by Epoch 10 *(documented evidence ends at Epoch 11; full 30-epoch run and final CLIP scoring remain unexecuted)*.
- 🛠️ **What I Personally Built:**
    - **Data Pipeline & Bug Diagnosis:** Built the PyTorch `DataLoader` pipeline (`80/20` split) and reverse-denoising visual checks, catching a tensor-mask shape mismatch (`Expected size 10 but got size 1`) during evaluation.
    - **Technical Research & Writing:** Authored the **Hugging Face vs. OpenAI** comparison (`1,100 → 550` clear, decision-focused words), CNN layer-structure guide, interactive activation-function demo, and final team reflections.

---

### 3️⃣ Applied AI & Fraud Risk Case Studies *(100% Individual Work)*

🔗 **Repository:** [Elijah-Raines-AI-Applications-Portfolio](https://github.com/Eraines12/Elijah-Raines-AI-Applications-Portfolio) &nbsp;|&nbsp; ✍️ **Role:** Sole Researcher & Author (`58` commits)

- 🎯 **What It Does (In Plain English):** Four clear, business-focused case studies analyzing how AI succeeds—and where it fails—in high-stakes industries:
    - 💳 **AI in Finance (PayPal Fraud Detection):** How anomaly detection flags suspicious transactions while balancing false-positive customer lockouts, training bias, and explainability.
    - 🏥 **AI in Healthcare:** Safety rules, clinical validation hurdles, and human oversight in decision-support tools.
    - 🏛️ **AI in Government:** Data accuracy standards, transparency, and public accountability.
    - ⚖️ **Ethics of Generative AI:** Preventing AI hallucinations through human verification workflows.

---

## 🧰 Skills & Tools at a Glance

| Category | Tools & What I Actually Do With Them |
| :--- | :--- |
| 📦 **Operations & Data Quality** | **WMS / RF Scanners, Excel** — Cycle counting, physical-to-system inventory reconciliation, bin-location auditing, invoice/BOL checks, and root-cause error tracking |
| 🐍 **Python & Data Prep** | **`pandas`, NumPy, PyTorch** — Cleaning messy datasets, removing duplicate/conflicting records, standardizing images, and building reproducible `train/val/test` splits |
| 🗄️ **SQL & Databases** | **PostgreSQL / pgAdmin 4** — Designing relational tables (`PRIMARY`/`FOREIGN KEY`), `JOIN`s, `GROUP BY` summaries, and inventory variance queries |
| 🤖 **ML & Model Evaluation** | **Keras, TensorFlow, ResNet50** — Measuring Accuracy, Precision, Recall, F1, and MAE, and documenting model failure modes honestly |
| 🤝 **Leadership & Workflow** | **Git, GitHub, FastAPI** — Two semesters leading technical teams, managing pull requests, writing clear documentation, and training warehouse staff on SOPs |

---

## 💼 Experience & Education Snapshot

* 🏭 **Warehouse Lead & Floor Trainer** — *Riverstone Logistics* (`Aug 2024 – Present`)
    - Supervise daily receiving/fulfillment workflows, audit bills of lading and cycle counts, and train associates on WMS, RF scanners, and accuracy standards.
* 📦 **Prior Inventory & Training Leadership** — *ALDI*, *Home Depot / HD Supply*, and *FedEx* (`2018 – 2024`)
    - Led new-hire floor training, bin-location audits, shipment/invoice verification, and inventory reconciliation across high-volume distribution centers.
* 🎓 **Houston Community College** — *Associate of Arts (A.A.), Graphic Design* (`2020 – 2024`) + **Applied AI & Robotics Coursework** (Databases, Data Preparation, Computer Vision, and Machine Learning).
