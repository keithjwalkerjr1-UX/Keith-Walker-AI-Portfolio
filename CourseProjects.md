# Applied AI — Course Projects

This page documents selected coursework and technical projects completed during my Artificial Intelligence studies at Houston City College.

My work explores machine learning, computer vision, cybersecurity applications, and the development of practical AI-powered systems. Each featured project demonstrates practical application of AI techniques, technical problem-solving, and model evaluation.

## Featured Projects

### 1. SafeSight PPE — Computer Vision & AI

**Course:** ITAI 1378 — Computer Vision and Artificial Intelligence

**Project Type:** Final Capstone

**Problem:** Identifying potential personal protective equipment (PPE) violations in construction-site images.

**Solution:** Fine-tuned a YOLO11n object detection model and developed custom Python compliance-review logic to identify possible missing safety equipment, generate annotated images, and flag uncertain detections for human review.

**Results:**
- 0.692 mAP@50 on 82 held-out test images
- 0.797 precision
- 0.636 recall
- Approximately 6.95 ms/image model inference time

**Key Findings:** The system successfully demonstrated an end-to-end computer vision workflow. Although the model narrowly missed its original mAP@50 target of 0.70, it achieved fast inference and generated useful compliance-review reports. False-positive detections reinforced the importance of human oversight.

**Technologies:** Python, PyTorch, Ultralytics YOLO11n, Google Colab, Roboflow

**Project Repository:** [View SafeSight PPE](https://github.com/keithjwalkerjr1-UX/safesight-ppe)

**Demonstration:** [Watch the SafeSight PPE Demo](https://drive.google.com/file/d/1FVw5fzqNLVcIXlWGrMZSLGlT46nSFgE7/view?usp=drive_link)

**Full Presentation:** [Watch the Final Project Presentation](https://drive.google.com/file/d/12uWScRnwpQeZHN6IHgHkvr2heVSmDRLT/view?usp=drive_link)

---

### 2. AI DJ — Vibe-Based Music Recommendation System

**Course:** ITAI 1371 — Introduction to Machine Learning

**Project Type:** Final Project

**Problem:** Helping users discover music based on audio characteristics and preferred listening experiences.

**Solution:** Developed a machine learning-based music recommendation prototype using song attributes such as danceability, energy, valence, and tempo. Compared four classification algorithms to identify patterns in simulated music preferences and generate recommendations.

**Results:**
- Analyzed 50,683 songs
- Compared four machine learning classification models
- Random Forest: 100% test accuracy
- Decision Tree: 100% test accuracy
- Logistic Regression: 87.58% test accuracy
- K-Nearest Neighbors: 70.67% test accuracy

**Key Findings:** Random Forest and Decision Tree reproduced the simulated preference labels with perfect test accuracy. However, these labels were generated from predefined audio-feature rules rather than real listener feedback. The reported scores therefore reflect performance on simulated preferences, not validated real-world recommendation quality.

**Technologies:** Python, pandas, NumPy, scikit-learn, Matplotlib, Jupyter Notebook

**Project Files:** [View AI DJ Project](AI-DJ-ITAI1371/)

**Jupyter Notebook:** [View AI DJ Final Project Notebook](AI-DJ-ITAI1371/KeithWalker_ITAI1371_FinalProject.ipynb)

**Dataset Note:** The project requires `Music Info.csv` to rerun the notebook. The dataset must be obtained separately and placed in the notebook's working directory.

## Additional Coursework

### Introduction to Machine Learning — ITAI 1371

Studied supervised machine learning, data preprocessing, feature analysis, model training, and performance evaluation.

Applied these concepts through the AI DJ music recommendation project and coursework involving malicious network traffic classification.

Additional notebooks and supporting materials may be incorporated into the portfolio as they are documented.

### AI in Cybersecurity — ITAI 1372

Explored how artificial intelligence and machine learning can support cybersecurity analysis and the identification of potentially malicious activity.

Topics included security-focused machine learning applications, threat detection concepts, and using AI to support cybersecurity decision-making.

### Computer Virtualization — ITNW 1313

Completed hands-on coursework involving virtual machines, hypervisors, virtual networking, virtual storage, snapshots, and infrastructure management.

Worked with virtualization platforms and concepts relevant to modern computing and AI development environments.

## Technical Focus Areas

- Computer vision and object detection
- Supervised machine learning and classification
- Model training, evaluation, and experimentation
- Feature engineering and data analysis
- AI applications in cybersecurity
- Python programming and Jupyter notebooks
- Transfer learning and model fine-tuning
- Human-centered AI product development

## Portfolio Development Goals

As I continue studying artificial intelligence, I plan to expand this portfolio with additional completed projects and technical demonstrations.

My areas of interest include integrating AI into digital products, developing intelligent automation systems, improving machine learning model reliability, and designing practical applications that combine technical capabilities with intuitive user experiences.

---

[Return to Portfolio Home](README.md)
