# End-to-End YouTube Sentiment Analysis  

An end-to-end **MLOps pipeline** that performs **real-time sentiment analysis** on YouTube comments using **Machine Learning, DVC, Docker, AWS, and GitHub Actions**. The project integrates **data engineering, model training, CI/CD, and cloud deployment** to deliver a scalable solution for text sentiment classification.  

---

## Project Overview  

This project analyzes YouTube comments to classify sentiments (e.g., *Positive, Negative, Neutral*). It demonstrates how to take a machine learning project from local experimentation to **production-ready deployment** on AWS with **automated CI/CD pipelines**.  

Key features:  
- ✅ Fetch YouTube comments using **YouTube Data API**  
- ✅ Preprocess and analyze sentiment using **NLP models**  
- ✅ Track experiments and datasets with **DVC**  
- ✅ Containerize with **Docker**  
- ✅ Deploy on **AWS EC2** with **ECR (Elastic Container Registry)**  
- ✅ Automate deployment using **GitHub Actions**  
- ✅ Chrome Extension for real-time sentiment visualization  

---

## Tech Stack  

- **Languages**: Python 3.11  
- **ML Tools**: Scikit-learn, NLP preprocessing  
- **Pipeline Orchestration**: DVC  
- **Deployment**: Docker, AWS (EC2, ECR)  
- **CI/CD**: GitHub Actions  
- **Frontend**: Chrome Extension (for sentiment insights)  
- **API**: Flask/FastAPI backend  

---

## Project Structure  

```
.
├── data/                   # Datasets (tracked with DVC)
├── src/                    # Source code for model, preprocessing
│   ├── preprocessing/
│   ├── model/
│   └── utils/
├── app.py                  # Flask API for inference
├── requirements.txt        # Python dependencies
├── dvc.yaml                # DVC pipeline stages
├── Dockerfile              # Docker configuration
├── .github/workflows/      # CI/CD pipeline scripts
└── README.md               # Project documentation
```

---

## ⚙️ Installation  

```bash
# Create and activate conda environment
conda create -n youtube python=3.11 -y
conda activate youtube

# Install dependencies
pip install -r requirements.txt
```

---

## 📊 Data & DVC Workflow

```bash
# Initialize DVC
dvc init

# Reproduce pipeline
dvc repro

# Visualize DAG
dvc dag
```

---

## API Usage

Run locally:

```bash
python app.py
```

Test using **Postman**:
`http://localhost:5000/predict`

**Sample Input JSON**:

```json
{
    "comments": [
        "This video is awesome! I loved it a lot",
        "Very bad explanation. Poor video"
    ]
}
```

---

## YouTube API Key Setup

1. Go to **Google Cloud Platform (GCP)**
2. Enable **YouTube Data API v3**
3. Create a new API key under **Credentials**
4. Use this API key in your code to fetch comments

---

## AWS CI/CD Deployment

### 1. Login to AWS Console

### 2. Create IAM User for Deployment

* Permissions:
  * **AmazonEC2ContainerRegistryFullAccess**
  * **AmazonEC2FullAccess**

### 3. Create ECR Repository

* Example URI:
  ```
  315865595366.dkr.ecr.us-east-1.amazonaws.com/youtube
  ```

### 4. Launch EC2 (Ubuntu) & Install Docker

```bash
sudo apt-get update -y
sudo apt-get upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu
newgrp docker
```

### 5. Configure EC2 as Self-Hosted Runner

* GitHub → Settings → Actions → Runners → Add Runner

### 6. Setup GitHub Secrets

```
AWS_ACCESS_KEY_ID=xxxx
AWS_SECRET_ACCESS_KEY=xxxx
AWS_REGION=us-east-1
AWS_ECR_LOGIN_URI=566373416292.dkr.ecr.ap-south-1.amazonaws.com
ECR_REPOSITORY_NAME=youtube
```

---

## Deployment Workflow

1. **Build Docker image** from source code
2. **Push image to AWS ECR**
3. **Launch EC2 instance**
4. **Pull image from ECR on EC2**
5. **Run containerized application** on EC2

---

## Chrome Extension

This project includes a **Chrome extension** that connects with the backend API to display real-time sentiment analysis of YouTube comments directly while browsing.

Enable in browser:

```
chrome://extensions
```

<div align="center">
<img width="315" height="364" alt="Screenshot 2025-09-03 001241" src="https://github.com/user-attachments/assets/ea2574e6-6d1e-4bfc-ab8f-df9f1f5c9101" />
</div>

<div align="center">
<img width="305" height="360" alt="Screenshot 2025-09-03 001306" src="https://github.com/user-attachments/assets/a37b3a03-7823-4b6e-8cb3-5381681e809e" />
</div>

<div align="center">
<img width="314" height="402" alt="Screenshot 2025-09-03 001331" src="https://github.com/user-attachments/assets/e358b18b-fdbd-4b47-b98e-2cb2021bc8df" />
</div>

<div align="center">
<img width="308" height="423" alt="Screenshot 2025-09-03 001348" src="https://github.com/user-attachments/assets/e13918e3-daee-42db-89e7-af2b5504152d" />
</div>

## Architecture

<img width="860" height="442" alt="image" src="https://github.com/user-attachments/assets/9715f8da-9909-488f-9db7-3cc61595072c" />


---

## Future Enhancements

* Integrate with **Streamlit dashboard** for interactive monitoring
* Use **AWS Sagemaker** for model training & deployment
* Implement **advanced NLP models** like BERT/DistilBERT
* Add **real-time logging & monitoring** with Prometheus + Grafana

---

## THANK YOU
