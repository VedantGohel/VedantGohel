<p><img src="assets/header.svg" width="100%" alt="Vedant Gohel, AI/ML engineer for RAG and computer vision"></p>

I build AI systems that show where their answers come from, and I measure whether each change really helps. I have a B.E. in Computer Science and Engineering (AI and ML) from the University of Mumbai, and I finished an ML engineering internship at WP InfoTech in July 2026.

**I'm looking for AI Engineer, ML Engineer and Data Science roles** in Mumbai or remote, and I can relocate.

[LinkedIn](https://www.linkedin.com/in/vedant-gohel) &nbsp;|&nbsp; [vedantgohel8@gmail.com](mailto:vedantgohel8@gmail.com)

## DocRAG: answers from company annual reports, with the source shown

Ask a question about a company's annual report, and [DocRAG](https://github.com/VedantGohel/docrag) answers it and outlines the exact table, chart or paragraph it used. If the AI names a source it was never shown, that source is crossed out.

<p><a href="https://github.com/VedantGohel/docrag"><img src="https://raw.githubusercontent.com/VedantGohel/docrag/main/results/demo/demo.gif" width="100%" alt="DocRAG demo: a question about Microsoft's annual report is typed, and the answer appears with its source table outlined in red"></a></p>

| Reports | Pages | Sources verified | Total API cost |
|:---:|:---:|:---:|:---:|
| **60** | **6,447** | **97.5%** | **about $5** |

<p><picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/docrag-accuracy-dark.svg">
<img src="assets/docrag-accuracy-light.svg" width="100%" alt="Bar chart of questions answered correctly: basic version 54.7%, pictures of the pages 58.0%, text and tables 66.7%, both together 76.0%">
</picture></p>

To find out what actually helps, I changed one thing at a time and ran the same 150 questions again.

<p><picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/docrag-experiments-dark.svg">
<img src="assets/docrag-experiments-light.svg" width="100%" alt="Dot plot of 24 experiments. The starting version scores 66.7%, and the best three versions score 76.0%">
</picture></p>

Built with Python, PyTorch, BGE-M3, BM25, Qdrant, DuckDB, FastAPI and Docker. [Full results and method](https://github.com/VedantGohel/docrag#readme)

## ClassEye: is the class paying attention?

[ClassEye](https://github.com/VedantGohel/ClassEye) scores student attention from classroom video, marks attendance by face and writes a PDF report. It was my final-year project, and I led the team and built the computer vision part.

<p><picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/classeye-score-dark.svg">
<img src="assets/classeye-score-light.svg" width="100%" alt="Bar chart of the attention score: head tilt 35%, facial expression 25%, head turn 20%, eye openness 20%">
</picture></p>

It recognized faces with **99%** accuracy (8 students, 25+ sessions) and told open from closed eyes with **95%** accuracy (120 of 126 faces in a classroom video).

Built with Python, OpenCV, MediaPipe, DeepFace, FaceNet and Django.

**Also here:** [Python Module Manager](https://github.com/VedantGohel/GUI-Based-Python-Module-Manager), a desktop app for installing, upgrading and removing Python packages.

## What I work with

| | Tools | Where I used them |
|---|---|---|
| **Generative AI** | RAG, embeddings, hybrid search, reranking, prompt engineering, LLM evaluation, Gemini and Mistral APIs | DocRAG |
| **Computer vision** | OpenCV, MediaPipe, DeepFace, FaceNet | ClassEye, WP InfoTech |
| **Machine learning** | PyTorch, scikit-learn, Pandas, NumPy | DocRAG, internships |
| **Data** | Python, SQL, DuckDB, Matplotlib, significance testing | DocRAG, Tech Cryptors |
| **Backend** | FastAPI, Django, REST APIs, Docker, Git | DocRAG, ClassEye, WP InfoTech |

Certified in Generative AI and Machine Learning by IIT Indore (Drishti CPS), and in Data Engineering, Cloud Foundations and Cloud Web Application Builder by AWS Academy.

## Where I have studied and worked

<p><picture>
<source media="(prefers-color-scheme: dark)" srcset="assets/timeline-dark.svg">
<img src="assets/timeline-light.svg" width="100%" alt="Timeline: diploma 2020 to 2023, B.E. 2023 to 2026, internships at Tech Cryptors in 2022, InternsElite in 2024 and WP InfoTech in 2026, and freelance work since August 2026">
</picture></p>
