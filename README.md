## Hi, I'm Ghanashyam 👋

I build conversational AI systems at **Tata Consultancy Services** in Kochi, and I build AWS and GenAI projects on the side.

At work, I build and debug chatbot workflows for an enterprise client. I also write Python pipelines that turn large chatbot conversation exports into session-level datasets for analysis and reporting.

Outside work, I build on AWS with Terraform and Amazon Bedrock. My main project is a portfolio site with a RAG-based assistant that answers questions about my background.

🌐 **[ghanashyamr.com](https://ghanashyamr.com)** · 💼 [LinkedIn](https://www.linkedin.com/in/ghanashyam-r-) · ✉️ gshyamsr@gmail.com

---

### 🔨 What I've built

**AI Portfolio Assistant** · [frontend](https://github.com/ghanashyam-r/ghanashyamawsportfolio-frontend) · [infra + backend](https://github.com/ghanashyam-r/ghanashyamawsportfolio-infra)<br>
A serverless portfolio site with a chat assistant grounded in my own documents.
- Next.js + TypeScript static site on S3, served through CloudFront. CloudFront also routes `/api/*` to API Gateway.
- Python Lambda backend:
  - retrieves context from an Amazon Bedrock Knowledge Base;
  - generates answers with Amazon Nova Micro through the Converse API;
  - answers simple greetings directly, without calling the model.
- All infrastructure is defined in Terraform. CloudWatch handles logging, and billing alerts are set up.
- Debugging this taught me the most:
  - a cross-region SDK client (Lambda in `ap-south-1`, Knowledge Base in `us-east-1`);
  - documents uploaded to the wrong S3 bucket, so the Knowledge Base never saw them;
  - boto3 version pinning;
  - Lambda packaging;
  - prompt fixes for when the model got its own identity wrong.

**[Library Management System](https://github.com/ghanashyam-r/LibraryManagement)** · Flask, Vue.js, SQLAlchemy, Redis, Celery<br>
A multi-user e-library with role-based access, e-book management, search, and automated reminders that run as Celery background jobs.

**[CrimeCast](https://github.com/ghanashyam-r/Machine-Learning-Project-CrimeForecast)** · Python, scikit-learn, XGBoost<br>
A crime-forecasting model on the Los Angeles crime dataset. I compared XGBoost, Random Forest and Logistic Regression. Built for the IIT Madras Diploma in Data Science.

**AWS Cloud Resume Challenge** · S3, CloudFront, Lambda, API Gateway, DynamoDB<br>
A cloud-hosted resume site with a serverless backend.

Smaller projects: [Grocery Store (Flask)](https://github.com/ghanashyam-r/grocerystore_flask) · [Movie Recommendation System](https://github.com/ghanashyam-r/Movie-Recommendation-System)

---


### 🧰 Tech I work with

**Languages:** <br>
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-07405E?style=for-the-badge&logo=sqlite&logoColor=white)

**Cloud & GenAI:** <br>
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS%20Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)
![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-5835CC?style=for-the-badge&logo=terraform&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

**Web & Data:** <br>
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

---

### 📜 Certifications

**AWS:** Solutions Architect – Associate · AI Practitioner · Cloud Practitioner<br>
**Anthropic:** Claude Certified Architect, Developer and Associate (Foundations)<br>
**AWS Partner Network:** AWS FDE Validation (2026)

### 🎓 Education

- **Data Science and Applications** · IIT Madras (2025)
- **B.Tech, Electrical & Electronics Engineering** · Government Engineering College, Thrissur (Minor in Machine Learning)

---

🔭 **Open to:** Forward Deployed Engineer and AI Solutions Engineering roles <br>
♟️ Outside of code: chess and content writing
