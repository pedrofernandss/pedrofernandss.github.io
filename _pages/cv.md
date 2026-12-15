---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **B.S. in Computer Science**, University of Brasília (UnB), *in progress*

Work experience
======
* **Data Scientist**, Petrobras — *Feb 2026 – Present*
  * Data-intensive systems, machine learning, and statistical analysis applied to predictive maintenance and flow assurance.
  * Researched and evaluated data architecture approaches, analyzing technical trade-offs to support predictive maintenance strategies and operational intervention criteria.
  * Designed and deployed a data service based on the Medallion Architecture (Docker, AWS/MinIO, Apache Iceberg) that centralizes data from four different systems, streamlining analytical workflows and improving data governance.
  * Developed data processing and analytical workflows for large-scale industrial datasets with Python, Pandas, PySpark, SQL, and SciPy.

* **Data Scientist Researcher**, LAMFO – Machine Learning Laboratory in Finance and Organizations, UnB — *Jan 2025 – Present*
  * Research on fairness in microcredit decisions, Explainable AI, and statistical analysis.
  * Analyzing disparities in credit approval and amount granted across demographic and socioeconomic groups (gender, race, age, socioeconomic and business characteristics).
  * Applying fairness criteria such as Demographic Parity and Equalized Odds, and investigating sources of bias in datasets and model outputs, as well as mitigation strategies.
  * Developed a data system for open access to Brazilian rainfall sensor data, with automated ingestion and processing workflows (Streamlit, Apache Airflow, GitHub Actions).

* **Software Engineer**, Brazilian Federal Court of Accounts (TCU) — *Jun 2025 – Jul 2026*
  * Developed automated data-integrity monitoring across 100+ enterprise SQL databases, generating daily alerts on inconsistencies.
  * Implemented NLP and Named Entity Recognition (NER) solutions for real-time document auditing, improving information retrieval and search precision.
  * Modernized legacy Java microservices by migrating them to Kubernetes and modularizing components.

* **AI Engineer**, SnowfoxAI (Halifax, Canada) — *Feb 2024 – Jun 2025*
  * Built an internal Generative AI platform integrating knowledge bases, AI agents, prompt and token management, and interaction auditing to support company-wide AI adoption.
  * Developed an AI-powered commercial proposal generation system with AWS Bedrock and AI agents, reducing preparation time from about 2 hours to 20 minutes.
  * Designed knowledge retrieval workflows integrating LLM-based systems with enterprise data and services.
  * Led technical training sessions on data visualization, information retrieval algorithms, and infrastructure as code.

* **Undergraduate Researcher – Mobile Development**, Journalism Laboratory, UnB — *Mar 2024 – Aug 2025*
  * Developed a cross-platform mobile app (React Native, TypeScript) for the university's journalism ecosystem of 50,000+ students, with a serverless backend on GCP and Firebase.
  * Integrated YouTube, Instagram, and TikTok APIs; implemented role-based access control and canary deployments.
  * Launched to 3,000+ users after a beta with 40 journalists, reaching a 5-star rating on Google Play in the first month.

* **Software Engineer**, CJR – Junior Enterprise of Computer Science, UnB — *Jun 2023 – Apr 2025*
  * Developed the company's enterprise management software, adopted by 250+ employees.
  * Implemented Docker and CI/CD pipelines, reducing developer onboarding time by 75% (from 2 months to 2 weeks), and cut monthly cloud costs by 15% with multi-stage builds.
  * Led a refactoring effort toward SOLID principles, enabling automated unit tests, and mentored 10+ project managers.

* **Undergraduate Researcher – Data Science**, Bioenergetics and Metabolism Laboratory, UnB — *Feb 2023 – Jan 2024*
  * Analyzed behavioral, metabolic, and histological datasets and built Python/R scripts and dashboards for researchers.
  * Conducted statistical analyses of controlled preclinical experiments with animal models, comparing treatment and control groups through hypothesis testing (t-tests, ANOVA, Mann-Whitney) to evaluate the effects of drugs and compounds for the treatment of obesity and diabetes on behavioral and metabolic outcomes.
  * Maintained a Python/OpenCV automated data extraction system, reducing the need for continuous human supervision.
  * Built dashboards to monitor demand, supply, and waiting lists in Brazil's public healthcare system using SIM and SINASC data.

Honors and awards
======
* **2nd Place**, BCG Platinion Hackathon 2026 – Fighting World Hunger
* **IEEE Best Technical Event Prize** for *Sinapses Abertas* (Open Synapses)

Skills
======
* **Languages:** Python, SQL, R, Java, Kotlin, TypeScript
* **Data & ML:** Pandas, NumPy, SciPy, Scikit-learn, PySpark, PyTorch, Keras, MLflow, NLP, Generative AI, LLMs, AI Fairness, Explainable AI
* **Data engineering & infrastructure:** Docker, Kubernetes, Kafka, Apache Airflow, Apache Iceberg, AWS, GCP, MinIO, Grafana, CI/CD

Certifications
======
* Google Cloud Computing Foundations Certificate

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>

Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Service and leadership
======
* **Chapter Leader**, IEEE Computational Intelligence Society Student Chapter, UnB — *Jun 2023 – May 2026*
  * Created and led *Sinapses Abertas*, a talk series bringing professionals from Banco do Brasil, Uber, Oracle, and Google DeepMind to discuss real-world AI applications and career paths, awarded the IEEE Best Technical Event Prize.
  * Organized technical events on AI and emerging technologies, connecting students, researchers, and industry.
* **Advisor**, CJR – Junior Enterprise of Computer Science, UnB — *Jan 2025 – May 2025*
  * Advised the leadership team on strategic planning and organizational goals, and mentored members.
