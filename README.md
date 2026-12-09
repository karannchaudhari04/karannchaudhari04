<!-- ==================== HEADER ==================== -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=230&section=header&text=KARAN%20CHAUDHARI&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Cloud%20%7C%20DevOps%20%7C%20Python%20%7C%20Kubernetes&descAlignY=60&descSize=17&animation=fadeIn" width="100%" alt="Karan Chaudhari - Cloud and DevOps"/>


<a href="https://readme-typing-svg.demolab.com">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&width=850&height=50&lines=Building+with+Python+%26+AWS;Exploring+AWS+Cloud+Infrastructure;Python+Automation+%26+Scripting;AWS+%7C+EC2+%7C+S3+%7C+IAM+%7C+VPC;Containerizing+Applications+with+Docker;Exploring+Kubernetes+%26+Cloud+Deployment;Learning+to+Build+Scalable+Cloud+Solutions" alt="Python and Cloud Engineering"/>
</a>


<br/>

<img src="https://img.shields.io/badge/STATUS-LEARNING%20%26%20BUILDING-38BDF8?style=for-the-badge" alt="Status"/>
<img src="https://img.shields.io/badge/OPEN%20TO-CLOUD%20%2F%20DEVOPS%20INTERNSHIPS-10B981?style=for-the-badge" alt="Open to internships"/>
<img src="https://img.shields.io/github/followers/karannchaudhari04?style=for-the-badge&color=F59E0B&label=FOLLOWERS" alt="GitHub followers"/>

</div>

---

## 👋 About Me

```python
class Karan:
    role      = "IT Engineering Student"
    location  = "Pune, Maharashtra, India"
    focus     = ["Cloud Computing", "DevOps", "Containers", "Backend Development"]
    building  = "TechPulse AI, a technology updates platform"
    learning  = ["AWS (EC2, VPC, IAM, S3)", "Docker", "Kubernetes"]
    mindset   = "Build it. Break it. Fix it. Automate it."
```

I'm an Information Technology engineering student who enjoys turning ideas into working applications and then learning how to run them reliably. I build full-stack projects with **Python**, and I'm growing my **cloud and DevOps** skills with **AWS, Docker, and Kubernetes**.

<div align="center">

**CODE → CONTAINERIZE → DEPLOY → LEARN → REPEAT**

</div>

---

## 🧰 Tech Stack

<div align="center">

### ☁️ CLOUD & CONTAINERS

<img src="https://img.shields.io/badge/AWS%20EC2-Compute-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20VPC-Networking-232F3E?style=for-the-badge&logo=amazonaws&logoColor=FF9900"/>
<img src="https://img.shields.io/badge/AWS%20IAM-Security-DD344C?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20S3-Storage-569A31?style=for-the-badge&logo=amazons3&logoColor=white"/>
<img src="https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>

### ⚙️ DEVOPS & AUTOMATION

<img src="https://skillicons.dev/icons?i=git,github,linux,docker&theme=dark" alt="DevOps tools"/>

### 💻 PROGRAMMING

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/SQL-Databases-4479A1?style=for-the-badge&logo=databricks&logoColor=white"/>

</div>

---

## 🚀 Featured Project

### ⚡ TechPulse AI

**A Technology Updates Platform, all the latest in tech, in one place.**

TechPulse AI brings technology updates from multiple sources together into a single, easy-to-use mobile and web experience.

| | |
|---|---|
| 🖥️ **Backend** | Python, Django |
| 📱 **Frontend** | React Native |
| 🗄️ **Database** | TiDB |
| ☁️ **Hosting** | Render |
| 🔗 **Repository** | [TechPulse AI on GitHub](https://github.com/karannchaudhari04/TechPulse-AI) |

**What I worked on:**
- Building the backend with Python and Django.
- Creating the mobile frontend with React Native.
- Designing the data layer on TiDB, a distributed SQL database.
- Integrating external technology data sources through APIs.
- Deploying and hosting the application on Render.

---

## 🏗️ Cloud Architecture Lab

> 🧪 **Honest note:** these are architecture designs I'm *learning and planning to build*, not production systems. Each one is a hands-on goal, and I'll link the working implementation here as I complete it.

### 01. Secure Network on AWS (VPC + EC2)

**Goal:** Understand how to isolate public and private resources inside a custom VPC.

```mermaid
flowchart LR
    U["Internet User"] --> IGW["Internet Gateway"]
    IGW --> PUB["Public Subnet: EC2 Web Server"]
    PUB --> PRIV["Private Subnet: EC2 App Server"]
    IAM["IAM Role: Least Privilege"] -.-> PUB
    IAM -.-> PRIV
```

- Custom VPC with public and private subnets.
- Route tables and an Internet Gateway for traffic control.
- Security groups acting as instance-level firewalls.
- IAM roles attached to EC2 instead of hardcoded credentials.

**Status:** 🟡 Planned

### 02. Secure File Storage with S3 + IAM

**Goal:** Learn object storage and access control the right way.

```mermaid
flowchart LR
    APP["EC2 Application"] -->|"IAM Role"| S3["S3 Bucket (private)"]
    S3 --> OBJ["Uploads / Static Files"]
```

- Private S3 bucket with public access blocked.
- IAM policy granting only the permissions the app needs.
- EC2 accessing S3 through an instance role.

**Status:** 🟡 Planned

### 03. Containerized App on Kubernetes

**Goal:** Package an app with Docker and run it on a Kubernetes cluster.

```mermaid
flowchart LR
    DEV["Developer: Git Push"] --> IMG["Docker Image"]
    IMG --> K8S["Kubernetes Cluster"]
    K8S --> POD1["Pod 1"]
    K8S --> POD2["Pod 2"]
    SVC["Service"] --> POD1
    SVC --> POD2
```

- Dockerized application image.
- Kubernetes Deployment with multiple replicas.
- Service to expose and load-balance the pods.
- Practice with scaling and rolling updates.

**Status:** 🟡 Planned

---

## 🎯 Learning Roadmap

| Skill | Focus | Progress |
|---|---|---|
| Linux & Git | Command line, version control, GitHub workflow | 🟢 Comfortable |
| Docker | Images, containers, Dockerfiles | 🟡 Learning |
| AWS Core | EC2, VPC, IAM, S3 | 🟡 Learning |
| Kubernetes | Pods, Deployments, Services | 🟡 Learning |
| Python & SQL | Backend logic and databases | 🟢 Building daily |

---


## 🤝 Let's Connect

<div align="center">

<a href="https://www.linkedin.com/in/karannchaudhari/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="https://github.com/karannchaudhari04">
<img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>

<br/><br/>

📍 Pune, Maharashtra, India

**Always learning. Always building. Always shipping.**

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=120&section=footer" width="100%" alt="Footer"/>
