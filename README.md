# Keith Walker | Applied AI Portfolio

**Houston City College | A.A.S. in Artificial Intelligence (In Progress)**

*Connecting Human-Centered Design with Artificial Intelligence*

## About Me

I'm a UI/UX designer and Artificial Intelligence student at Houston City College with a passion for developing practical, user-centered technology solutions.

My interests include machine learning, computer vision, AI-assisted applications, and the integration of intelligent systems into digital products.

This portfolio showcases my Applied AI coursework, technical projects, and ongoing development as I expand my expertise from product design into artificial intelligence.

## Explore My Projects

Explore my completed AI coursework, technical implementations, and project results.

**[View All Course Projects →](CourseProjects.md)**

**Featured Projects:**
- [SafeSight PPE — Computer Vision & AI](https://github.com/keithjwalkerjr1-UX/safesight-ppe)
- [AI DJ — Machine Learning Music Recommendation System](AI-DJ-ITAI1371/)

## Technical Skills

**Artificial Intelligence & Machine Learning**

- Machine learning fundamentals
- Supervised learning and classification
- Computer vision and object detection
- Transfer learning and model fine-tuning
- Model evaluation and performance analysis
- Feature analysis and data preprocessing
- AI-assisted application development

**Programming & Frameworks**

- Python
- PyTorch
- scikit-learn
- pandas and NumPy
- Ultralytics YOLO
- Jupyter Notebook
- Google Colab
- Matplotlib
- Roboflow

**Design & Software Development**

- UI/UX Design
- Figma
- React and TypeScript
- Git and GitHub
- Human-centered product development

## Featured Projects

### 1. SafeSight PPE — AI-Assisted Construction Safety Review

**Course:** ITAI 1378 — Computer Vision and Artificial Intelligence

SafeSight PPE is a computer vision proof of concept designed to identify potential personal protective equipment violations in construction-site images.

The system uses a fine-tuned YOLO11n object detection model combined with custom Python compliance-review logic.

**Key Features**

- Detects workers, hard hats, and safety vests
- Identifies potential missing PPE
- Produces annotated images and compliance reports
- Flags conflicting predictions for human review
- Uses conservative review rules when detection results are uncertain

**Performance**

- Dataset: 2,801 construction-site images
- Model: YOLO11n, fine-tuned for 25 epochs
- mAP@50: 0.692
- Precision: 0.797
- Recall: 0.636
- Average model inference time: 6.95 ms/image

**Key Takeaway**

SafeSight demonstrated a functional end-to-end computer vision workflow. Although the model narrowly missed its original mAP@50 target, it achieved fast inference and produced useful review reports.

False-positive detections highlighted the importance of human oversight when implementing AI-assisted safety systems.

**Project Links**

- [View SafeSight PPE GitHub Repository](https://github.com/keithjwalkerjr1-UX/safesight-ppe)
- [Watch SafeSight Demonstration](https://drive.google.com/file/d/1FVw5fzqNLVcIXlWGrMZSLGlT46nSFgE7/view?usp=drive_link)
- [Watch Full Project Presentation](https://drive.google.com/file/d/12uWScRnwpQeZHN6IHgHkvr2heVSmDRLT/view?usp=drive_link)

---

### 2. AI DJ — Vibe-Based Music Recommendation System

**Course:** ITAI 1371 — Introduction to Machine Learning

AI DJ is a machine learning prototype designed to recommend music based on audio characteristics such as danceability, energy, valence, and tempo.

The project explores how classification algorithms can identify patterns in simulated music preferences and support song recommendation.

**Key Features**

- Analyzes song audio characteristics
- Compares multiple machine learning classification algorithms
- Uses simulated preference labels for supervised learning
- Generates music recommendations using a custom vibe-ranking approach
- Includes model evaluation and data visualizations

**Performance**

- Dataset: 50,683 songs
- Models evaluated: 4
- Random Forest accuracy: 100%
- Decision Tree accuracy: 100%
- Logistic Regression accuracy: 87.58%
- K-Nearest Neighbors accuracy: 70.67%

**Key Takeaway**

The project demonstrated how supervised machine learning can support recommendation systems.

The reported classification accuracies were measured against simulated preference labels generated from audio-feature rules, rather than actual listener feedback. Therefore, the results demonstrate model performance on those simulated labels, not validated real-world recommendation accuracy.

Future improvements would include collecting real listening preferences and incorporating user feedback.

**Technologies**

Python, scikit-learn, pandas, NumPy, Matplotlib, and Jupyter Notebook.

**Project Links**

- [View AI DJ Project](AI-DJ-ITAI1371/)
- [View AI DJ Jupyter Notebook](AI-DJ-ITAI1371/KeithWalker_ITAI1371_FinalProject.ipynb)
- [View Model Evaluation Results](AI-DJ-ITAI1371/results/)

## Relevant Coursework

### Computer Vision & Artificial Intelligence — ITAI 1378

Studied image processing, object detection, computer vision models, and practical AI implementation.

Developed SafeSight PPE as a working computer vision application using transfer learning and custom compliance-review logic.

### Introduction to Machine Learning — ITAI 1371

Explored foundational machine learning concepts, supervised learning, data preparation, feature engineering, classification, and model evaluation.

Developed the AI DJ music recommendation prototype and explored machine learning applications for malicious network traffic classification.

### AI in Cybersecurity — ITAI 1372

Explored applications of artificial intelligence and machine learning within cybersecurity.

Studied how AI can support security analysis, threat detection, and the identification of potentially malicious activity.

### Computer Virtualization — ITNW 1313

Worked with virtual machines, hypervisors, virtual networking, storage, snapshots, and virtualization technologies supporting modern computing environments.

## Portfolio Organization

This repository serves as the central hub for my AI coursework and technical projects.

**[Browse the Complete Course Project Index](CourseProjects.md)**

Each documented project includes available source code, technical explanations, results, and instructions for understanding or reproducing the work.

Projects are organized using two approaches:

- **Individual project repositories:** Larger projects such as SafeSight PPE have their own GitHub repositories with notebooks, documentation, and evaluation results.
- **Portfolio project folders:** Additional projects, such as AI DJ, are organized directly within this portfolio repository.

Additional completed coursework and technical projects will be incorporated as the portfolio develops.

## Professional Links

- **GitHub:** [github.com/keithjwalkerjr1-UX](https://github.com/keithjwalkerjr1-UX)
- **Design Portfolio:** [kwjrdesign.com](https://kwjrdesign.com)
- **LinkedIn:** [linkedin.com/in/keithwalkerjr](https://linkedin.com/in/keithwalkerjr)
- **Email:** [keithjwalkerjr1@gmail.com](mailto:keithjwalkerjr1@gmail.com)

---

*This portfolio documents my continued development in artificial intelligence and my interest in combining AI capabilities with thoughtful, human-centered product design.*
