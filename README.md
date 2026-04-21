🚀 End-to-End CI/CD Pipeline (Jenkins + SonarQube + ArgoCD + Kubernetes)
📌 Project Overview
<img width="1672" height="941" alt="ChatGPT Image Apr 21, 2026, 11_10_14 PM" src="https://github.com/user-attachments/assets/f3bdffbc-f0f3-4c66-bc0b-e6f0f713f04d" />

This project demonstrates a complete end-to-end CI/CD pipeline for a Spring Boot Java application, implemented by following and learning from the excellent DevOps content by Abhishek Veeramalla.

The goal of this project was to simulate a real-world production-like DevOps workflow, where:

Code is continuously integrated using Jenkins
Quality is verified using SonarQube
Application is containerized using Docker
Deployment is handled via GitOps (ArgoCD + Kubernetes)
🎯 Objective

To automate the entire lifecycle:

Code → Build → Test → Quality Check → Package → Deploy → Monitor
🛠️ Tech Stack
GitHub → Source Code & Manifests
Jenkins → CI Pipeline
Maven → Build Tool
SonarQube → Code Quality
Docker → Containerization
Kubernetes (Minikube) → Orchestration
ArgoCD → GitOps CD
Helm → Packaging (conceptual / optional)
🧠 Architecture
Developer → GitHub → Jenkins → SonarQube → Docker Image
→ GitHub (K8s Manifests) → ArgoCD → Kubernetes (Minikube)
🔄 CI/CD Workflow
🔹 Continuous Integration (CI)
Code pushed to GitHub
Jenkins pipeline triggered
Build using Maven
Unit testing
SonarQube analysis
Docker image build
🔹 Continuous Deployment (CD - GitOps)
Kubernetes manifests updated in GitHub
ArgoCD watches repo
Detects changes
Automatically deploys to Kubernetes
⚙️ Implementation Steps
🔹 1. Clone Repository
```
git clone https://github.com/iam-veeramalla/Jenkins-Zero-To-Hero
cd java-maven-sonar-argocd-helm-k8s/spring-boot-app
```
🔹 2. Build Application
```
mvn clean package
```
Output:

target/spring-boot-web.jar
🔹 3. Run Locally
java -jar target/spring-boot-web.jar

Access:

http://localhost:8080
🔹 4. Docker Setup
```
docker build -t ultimate-cicd-pipeline:v1 .
docker run -d -p 8010:8080 ultimate-cicd-pipeline:v1
```
Access:

http://<your-ip>:8010
<img width="1600" height="801" alt="docker" src="https://github.com/user-attachments/assets/80152a72-c1e4-4a06-aee7-02949546d5a8" />


🔹 5. Setup SonarQube
```
sudo apt update && sudo apt install unzip -y
sudo adduser sonarqube
```
```
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-10.4.1.88267.zip
unzip sonarqube-*.zip

cd sonarqube-*/bin/linux-x86-64
./sonar.sh start
```
Access:

http://localhost:9000
<img width="1600" height="812" alt="sonarqube" src="https://github.com/user-attachments/assets/b755d3b4-dd64-4d11-8061-aeb8c0d48ef3" />


🔹 6. Jenkins Setup

Start Jenkins:
```
sudo systemctl start jenkins
```
Configure:

GitHub repository
Maven
SonarQube token
Jenkinsfile pipeline
<img width="1600" height="795" alt="jenkins1" src="https://github.com/user-attachments/assets/bbef7c38-b622-4f26-9c20-62d269779b1b" />
<img width="1600" height="804" alt="jenkins2" src="https://github.com/user-attachments/assets/b47c70fa-0f59-4c77-a119-212b2b7405ef" />
<img width="1600" height="801" alt="docker-hub" src="https://github.com/user-attachments/assets/972a76d1-2771-4b38-9547-0a4a0a0df216" />


🔹 7. Start Kubernetes (Minikube)
```
minikube start --driver=docker --memory=3072
```
Verify:

kubectl get nodes

🔹 8. Install ArgoCD
```
kubectl create namespace argocd
```
```
kubectl apply -n argocd \
```
```
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
🔹 9. Access ArgoCD UI
```
kubectl port-forward svc/argocd-server -n argocd 8090:443
```
Open:

http://localhost:8090
<img width="1600" height="800" alt="argocd-1" src="https://github.com/user-attachments/assets/5a5250f0-29d1-4e7e-9ef1-3b7181cae4ef" />

🔹 10. Get ArgoCD Password
```kubectl get secret argocd-initial-admin-secret \
-n argocd -o jsonpath="{.data.password}" | base64 -d
```
Login:

Username: admin
Password: <decoded-password>


🔹 11. Create Application in ArgoCD
Application Name: test
Repo URL: your GitHub repo
Path:
java-maven-sonar-argocd-helm-k8s/spring-boot-app-manifests
Cluster URL:
https://kubernetes.default.svc
Sync Policy: Automatic
<img width="1600" height="804" alt="argocd-2" src="https://github.com/user-attachments/assets/96280172-4426-429a-8a85-92e3d5d58684" />

🔹 12. Deploy Application
<img width="1600" height="807" alt="argocd-3" src="https://github.com/user-attachments/assets/325228c5-6b9e-4141-be08-110764b07f70" />


Click:

SYNC

Verify:

kubectl get pods
✅ Final Output
Application deployed successfully
ArgoCD shows Healthy & Synced
Fully automated CI/CD pipeline working
💡 Real-World Production Insight

This architecture follows modern DevOps practices:

CI handles build + quality
CD handled separately using GitOps
No manual deployments
Everything controlled via Git
📚 Key Learnings
End-to-end CI/CD pipeline
GitOps with ArgoCD
Kubernetes deployment
Debugging real DevOps issues
Resource management in local setup
🙏 Acknowledgment

Special thanks to @Abhishek Veeramalla for providing such practical DevOps content that helped in building this project hands-on.

🚀 Future Enhancements
Deploy on AWS (EKS)
Add monitoring (Prometheus + Grafana)
Use Helm charts fully
Add webhook automation
⭐ Conclusion

This project provided real-world DevOps experience by building and troubleshooting a complete CI/CD pipeline from scratch.
