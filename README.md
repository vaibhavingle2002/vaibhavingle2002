<p align="center">
  <img src="assets/header.svg" width="100%" alt="Vaibhav Sudhakar Ingle - AWS DevOps Engineer" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1200&color=7AA2F7&center=true&vCenter=true&width=760&lines=AWS+DevOps+Engineer+(Fresher)+%7C+Immediate+joiner;AWS+primary+%7C+Azure+and+GCP+working+knowledge;12+services+on+Kubernetes+with+autoscaling+and+alerts;10-stage+Jenkins+pipeline+%2B+Argo+CD+GitOps;Hyderabad+%7C+open+to+Pune+and+Bengaluru" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-Open%20to%20work-9ece6a?style=for-the-badge&labelColor=1a1b27" alt="Open to work" />
  <img src="https://img.shields.io/badge/JOINING-Within%2015%20days-7aa2f7?style=for-the-badge&labelColor=1a1b27" alt="Joining within 15 days" />
  <img src="https://img.shields.io/badge/LOCATION-Hyderabad%20%7C%20Pune%20%7C%20Bengaluru-bb9af7?style=for-the-badge&labelColor=1a1b27" alt="Locations" />
  <img src="https://komarev.com/ghpvc/?username=vaibhavingle2002&label=PROFILE%20VIEWS&color=2ac3de&style=for-the-badge" alt="Profile views" />
</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `$ kubectl get engineer vaibhav -o yaml`

<p align="center">
  <img src="assets/engineer.svg" width="860" alt="Profile shown as a Kubernetes manifest: AWS DevOps Engineer, fresher, open to work, Hyderabad, joining within 15 days, AWS primary with Azure and GCP working knowledge" />
</p>

<details>
<summary>Plain-text version</summary>

```yaml
apiVersion: devops/v1
kind: Engineer
metadata:
  name: vaibhav-sudhakar-ingle
  labels:
    role: aws-devops-engineer
    level: fresher
    status: open-to-work
spec:
  location: Hyderabad, India
  relocate: [Pune, Bengaluru]
  joining: within 15 days
  education: MCA, final semester
  experience: AWS Cloud Engineer Intern (6 months)
  clouds:
    primary: AWS
    workingKnowledge:
      azure: [Azure VMs, AKS, ACR, App Service, Azure DevOps]
      gcp: [Compute Engine, GKE, Cloud Run, Cloud SQL]
  stack:
    containers: [Docker, Kubernetes, Helm]
    cicd: [Jenkins, Argo CD, GitHub Actions]
    iac: [Terraform, Ansible]
    monitoring: [Prometheus, Grafana]
  lookingFor: [DevOps Engineer, Cloud Engineer]
status:
  phase: Running
  ready: 1/1
```

</details>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `$ pipeline describe`

GitHub draws this diagram from text. It is the flow of my DevSecOps pipeline project.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"lineColor": "#7aa2f7", "fontSize": "14px"}}}%%
flowchart LR
    A[Git push] --> B[Jenkins<br/>10 stages]
    B --> C[SonarQube<br/>quality gate]
    C --> D[Trivy<br/>file scan]
    D --> E[Docker build]
    E --> F[Trivy<br/>image scan]
    F --> G[Docker Hub]
    G --> H[Manifest repo<br/>image tag update]
    H --> I[Argo CD<br/>auto sync]
    I --> J[Amazon EKS]
    T[Terraform<br/>6-stage Jenkins job] -. creates .-> J
    classDef step fill:#1a1b27,stroke:#7aa2f7,stroke-width:2px,color:#c0caf5
    classDef target fill:#1a1b27,stroke:#9ece6a,stroke-width:2px,color:#c0caf5
    classDef infra fill:#1a1b27,stroke:#bb9af7,stroke-width:2px,color:#c0caf5
    class A,B,C,D,E,F,G,H,I step
    class J target
    class T infra
```

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `$ kubectl get projects`

| Project | What it proves | Stack |
| :--- | :--- | :--- |
| **[CloudCart: 12 services on Kubernetes](https://github.com/vaibhavingle2002/CloudCart-12-Service-E-Commerce-Platform-on-Kubernetes-AWS--Project)** | React frontend and 11 Node.js services on a 3-node kOps cluster. MySQL as a StatefulSet, autoscaling from 2 to 5 pods at 60% CPU, 6 Prometheus alerts, a 9-panel Grafana dashboard | `Kubernetes` `kOps` `Docker` `Helm` `NGINX Ingress` `Prometheus` `Grafana` |
| **[DevSecOps CI/CD pipeline on Amazon EKS](https://github.com/vaibhavingle2002/devsecops-2048-Project)** | EKS created with Terraform through a 6-stage Jenkins job. A 10-stage pipeline with SonarQube, a quality gate and 2 Trivy scans. The 2048 game deploys from Jenkins with kubectl; the Tetris version deploys through Argo CD from a [manifest repository](https://github.com/vaibhavingle2002/devsecops-Tetris-manifest) | `Jenkins` `Terraform` `Amazon EKS` `SonarQube` `Trivy` `Argo CD` |
| **[RAG app on ECS Fargate with cost reporting](https://github.com/vaibhavingle2002/RAG-Application-AWS-ECS-Fargate-FinOps)** | Streamlit document retrieval app on ECS Fargate behind a load balancer, keys in Secrets Manager, and a daily Lambda that emails a 7-day AWS cost dashboard | `Docker` `ECR` `ECS Fargate` `ALB` `Lambda` `EventBridge` `SES` |
| **[AI Kubernetes deployment assistant](https://github.com/vaibhavingle2002/K8s-Assistiant-AIOPSProejct)** | Python and Streamlit app that builds a GitHub repository and deploys it to Kubernetes, using a local Llama 3.1 model and 4 MCP servers | `Python` `Streamlit` `Ollama` `MCP` `Docker` `Kubernetes` |
| **[Three-tier application on AWS](https://github.com/vaibhavingle2002/terraform-3tier-project-new)** | Built by hand across 2 Availability Zones with 6 subnets, 5 chained security groups, two load balancers and Auto Scaling. A smaller version in 4 Terraform modules | `VPC` `EC2` `ALB` `Auto Scaling` `RDS` `Terraform` |
| **[ECS CI/CD with AWS CodeBuild](https://github.com/vaibhavingle2002/AWS-ECS-CI-CD-AWS-DevOps-Project-with-GitHub)** | Containerized website built by CodeBuild and deployed to Amazon ECS | `CodeBuild` `ECR` `ECS` `Docker` |

> **Credit where it is due:** the application code in CloudCart, the pipeline demo apps and the Terraform modules comes from my trainer's projects. The DevOps work is mine: clusters, images, pipelines, deployment, autoscaling and monitoring.

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `$ ls ~/toolbox`

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,linux,ubuntu,docker,kubernetes,terraform,ansible,jenkins,githubactions,git&perline=10" alt="Core tools" />
</p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=prometheus,grafana,nginx,mysql,redis,python,bash,github,azure,gcp&perline=10" alt="More tools" />
</p>

| Area | Tools |
| :--- | :--- |
| **AWS** | EC2, S3, VPC, IAM, ALB, Auto Scaling, RDS, Route 53, Lambda, ECS Fargate, EKS, ECR, Secrets Manager, EventBridge, SES, CloudWatch |
| **Azure** (working knowledge) | Azure VMs, App Service, Blob Storage, VNet, AKS, ACR, Azure DevOps, Azure Monitor |
| **GCP** (working knowledge) | Compute Engine, GKE, Cloud Run, Cloud SQL |
| **Containers and Kubernetes** | Docker, Kubernetes, Amazon EKS, kOps, Helm, Ingress, StatefulSets, HPA |
| **CI/CD and GitOps** | Jenkins, GitHub Actions, AWS CodePipeline, CodeBuild, Argo CD |
| **Infrastructure as Code** | Terraform, Ansible |
| **Monitoring and DevSecOps** | Prometheus, Grafana, SonarQube, Trivy |
| **Scripting** | Python (Boto3), Bash, YAML |

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `$ git log --oneline -5`

This list updates itself through a GitHub Action.

<!--START_SECTION:activity-->
<!--END_SECTION:activity-->

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `$ cat certificates.txt`

- AWS Cloud Solutions Architect, Amazon Web Services on Coursera
- DevOps on AWS Specialization, Amazon Web Services on Coursera
- AWS Fundamentals Specialization, Amazon Web Services on Coursera
- DevOps with AWS Training (AWS, Azure, GCP), Naresh i Technologies

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

<details>
<summary><b>GitHub stats</b></summary>
<br/>
<p align="center">
  <img height="170em" src="https://github-readme-stats.vercel.app/api?username=vaibhavingle2002&show_icons=true&theme=tokyonight&include_all_commits=true&hide_border=true" alt="GitHub stats" />
  <img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vaibhavingle2002&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=vaibhavingle2002&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>
</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vaibhavingle2002/vaibhavingle2002/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vaibhavingle2002/vaibhavingle2002/output/github-contribution-grid-snake.svg" />
    <img width="100%" alt="Contribution snake" src="https://raw.githubusercontent.com/vaibhavingle2002/vaibhavingle2002/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

<p align="center"><img src="assets/divider.svg" width="100%" alt="" /></p>

## `$ ping vaibhav`

<p align="center">
  <a href="mailto:devopsguyvaibhav888@gmail.com">
    <img src="https://img.shields.io/badge/Email-devopsguyvaibhav888%40gmail.com-7aa2f7?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1a1b27" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/vaibhav-ingle-82518a274">
    <img src="https://img.shields.io/badge/LinkedIn-Vaibhav%20Ingle-bb9af7?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=1a1b27" alt="LinkedIn" />
  </a>
</p>
