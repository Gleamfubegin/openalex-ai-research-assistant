# OpenAlex AI Research Assistant

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,100:00C9FF&height=220&section=header&text=Openalex%20Ai%20Research%20Assistant&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Accelerate%20Your%20Scientific%20Discovery%20With%20Open%20Data&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.4.0-00C9FF?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-97.9K-0F2027?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-python%20%7C%20web%20%7C%20api-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

## 🔬 The End Of Literature Review Chaos

For researchers, keeping up with the latest scientific literature is a full-time job. Over 4 million papers are published every year. Finding the right paper, understanding its context, and identifying the key authors is a nightmare of endless browsing and manual citation tracking.

**OpenAlex AI Research Assistant** is the solution. This is a powerful, open-source platform that uses the **OpenAlex** database (a free, open catalog of 250 million scholarly works) combined with AI to supercharge your research workflow.

This repository provides a beautiful, intuitive interface to search and explore the academic universe. You can ask natural language questions like "What are the latest breakthroughs in mRNA vaccine delivery?" and the AI will search OpenAlex, retrieve the most relevant papers, and synthesize a comprehensive answer with citations. It is the ultimate tool for students, scientists, and curious minds.

---

## 🏗️ The Three Layers Of The Assistant

We have structured the platform to be accurate, fast, and free.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Search** | Queries the OpenAlex API for scholarly works | OpenAlex API, HTTP |
| **The AI** | Synthesizes answers with citations | LangChain, OpenAI |
| **The UI** | A beautiful, responsive research dashboard | React, Tailwind CSS |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Natural Language Search** | Ask questions in plain English, not Boolean queries |
| **250M+ Papers** | Access the entire OpenAlex database |
| **Citation Generation** | Automatic formatting in APA, MLA, or BibTeX |
| **Author Profiles** | Explore researchers and their impact metrics |
| **Trend Analysis** | Visualize the growth of a research field over time |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

<img width="1456" height="662" alt="bc3f0a32-dfa6-4c38-91a4-2c95bdd9e443_2048x931" src="https://github.com/user-attachments/assets/54474f7b-08e4-45f6-bc3d-16dff5eec03f" />

---

<div align="center">

### 🔗 Ready to accelerate your research?

[![Get Assistant](https://img.shields.io/badge/🔬_GET_ASSISTANT-0F2027?style=for-the-badge&logoColor=white)](https://share.google/OfxKOaLNfrkS1OLQs)

</div>

---

## ⚙️ Quick Setup

You will need Python 3.9+ and an OpenAI API key (optional, for the AI synthesis).

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/openalex-ai-research-assistant.git

# Step 2: Install dependencies
pip install -r requirements.txt

# Step 3: Configure your API key
cp .env.example .env
# Add your OPENAI_API_KEY

# Step 4: Start the application
python app.py
```

Once the server is running, open your browser and navigate to `http://localhost:5000`. Type your research question and the assistant will immediately start fetching and analyzing papers.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-00C9FF?style=for-the-badge&logoColor=black)](https://share.google/OfxKOaLNfrkS1OLQs)

</div>

---

## 🧠 Under The Hood: The OpenAlex API

How does the assistant access 250 million papers? It uses the **OpenAlex API**.

OpenAlex is a free, open-source replacement for Microsoft Academic Graph. It provides a RESTful API to search works, authors, institutions, and concepts. For example, you can query `https://api.openalex.org/works?search=mRNA+vaccine` to find relevant papers.

Our tool sends a request to the API, retrieves the JSON results, and ranks them by relevance and citation count. It then passes the top 10 abstracts to the LLM, which synthesizes a coherent answer with citations.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenAlex](https://img.shields.io/badge/OpenAlex-00C9FF?style=flat-square&logo=openalex&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that scientific knowledge should be open and accessible to everyone. If you have added a new feature, improved the ranking algorithm, or found a bug in the citation formatter, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-feature`).
3. **Commit** your changes (`git commit -m 'Add new feature'`).
4. **Push** to the branch (`git push origin feature/new-feature`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your research, ask for help with APIs, and discuss the latest trends in open science.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@openalex-assistant.dev.

---

<div align="center">

### ⭐ If this assistant accelerates your research, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/openalex-ai-research-assistant)

---

### 🚀 Start discovering today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/OfxKOaLNfrkS1OLQs)

<sub>Crafted with precision and ❤️ by the OpenAlex AI Research Assistant community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:0F2027&height=120&section=footer)

</div>