<p align="center">
  <img src="AWS-Vaibhav.png" width="999" alt="Vaibhav Sudhakar Ingle - AWS DevOps Engineer" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=F97316&center=true&vCenter=true&width=760&lines=%24+kubectl+get+engineer+vaibhav;AWS+DevOps+Engineer+(Fresher)+%7C+Immediate+joiner;12+services+on+Kubernetes+with+autoscaling+and+alerts;10-stage+Jenkins+pipeline+%2B+Argo+CD+GitOps;Hyderabad+%7C+open+to+Pune+and+Bengaluru" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-Open%20to%20work-22c55e?style=for-the-badge" alt="Open to work" />
  <img src="https://img.shields.io/badge/JOINING-Within%2015%20days-f97316?style=for-the-badge" alt="Joining within 15 days" />
  <img src="https://img.shields.io/badge/LOCATION-Hyderabad%20%7C%20Pune%20%7C%20Bengaluru-0f172a?style=for-the-badge" alt="Locations" />
  <img src="https://komarev.com/ghpvc/?username=vaibhavingle2002&label=Profile%20Views&color=f97316&style=for-the-badge" alt="Profile views" />
</p>

---

## `$ kubectl get engineer vaibhav -o yaml`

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
  education: MCA, final semester (Saraswati College, Shegaon)
  experience: AWS Cloud Engineer Intern, 6 months
  primaryCloud: AWS
  workingKnowledge: [Azure, GCP]
  dailyTools: [Kubernetes, Docker, Terraform, Jenkins, Argo CD, Prometheus, Grafana]
  lookingFor: [DevOps Engineer, Cloud Engineer]
```

---

## How my pipeline ships code

GitHub draws this diagram live from the text below it. It is the flow of my DevSecOps pipeline project.

```mermaid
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
```

---

## `$ kubectl get projects`

| Project | What it proves | Stack | Activity |
| :--- | :--- | :--- | :--- |
| **[CloudCart: 12 services on Kubernetes](https://github.com/vaibhavingle2002/CloudCart-12-Service-E-Commerce-Platform-on-Kubernetes-AWS--Project)** | React frontend and 11 Node.js services on a 3-node kOps cluster. MySQL as a StatefulSet, autoscaling from 2 to 5 pods at 60% CPU, 6 Prometheus alerts, a 9-panel Grafana dashboard | `Kubernetes` `kOps` `Docker` `Helm` `NGINX Ingress` `Prometheus` `Grafana` | ![last commit](https://img.shields.io/github/last-commit/vaibhavingle2002/CloudCart-12-Service-E-Commerce-Platform-on-Kubernetes-AWS--Project?style=flat-square&color=f97316&label=updated) |
| **[DevSecOps CI/CD pipeline on Amazon EKS](https://github.com/vaibhavingle2002/devsecops-2048-Project)** | EKS created with Terraform through a 6-stage Jenkins job. A 10-stage pipeline with SonarQube, a quality gate and 2 Trivy scans. The 2048 game deploys from Jenkins with kubectl; the Tetris version deploys through Argo CD from a [manifest repository](https://github.com/vaibhavingle2002/devsecops-Tetris-manifest) | `Jenkins` `Terraform` `Amazon EKS` `SonarQube` `Trivy` `Argo CD` | ![last commit](https://img.shields.io/github/last-commit/vaibhavingle2002/devsecops-2048-Project?style=flat-square&color=f97316&label=updated) |
| **[RAG app on ECS Fargate with cost reporting](https://github.com/vaibhavingle2002/RAG-Application-AWS-ECS-Fargate-FinOps)** | Streamlit document retrieval app on ECS Fargate behind a load balancer, keys in Secrets Manager, and a daily Lambda that emails a 7-day AWS cost dashboard | `Docker` `ECR` `ECS Fargate` `ALB` `Lambda` `EventBridge` `SES` | ![last commit](https://img.shields.io/github/last-commit/vaibhavingle2002/RAG-Application-AWS-ECS-Fargate-FinOps?style=flat-square&color=f97316&label=updated) |
| **[AI Kubernetes deployment assistant](https://github.com/vaibhavingle2002/K8s-Assistiant-AIOPSProejct)** | Python and Streamlit app that builds a GitHub repository and deploys it to Kubernetes, using a local Llama 3.1 model and 4 MCP servers | `Python` `Streamlit` `Ollama` `MCP` `Docker` `Kubernetes` | ![last commit](https://img.shields.io/github/last-commit/vaibhavingle2002/K8s-Assistiant-AIOPSProejct?style=flat-square&color=f97316&label=updated) |
| **[Three-tier application on AWS](https://github.com/vaibhavingle2002/terraform-3tier-project-new)** | Built by hand across 2 Availability Zones with 6 subnets, 5 chained security groups, two load balancers and Auto Scaling. A smaller version in 4 Terraform modules | `VPC` `EC2` `ALB` `Auto Scaling` `RDS` `Terraform` | ![last commit](https://img.shields.io/github/last-commit/vaibhavingle2002/terraform-3tier-project-new?style=flat-square&color=f97316&label=updated) |
| **[ECS CI/CD with AWS CodeBuild](https://github.com/vaibhavingle2002/AWS-ECS-CI-CD-AWS-DevOps-Project-with-GitHub)** | Containerized website built by CodeBuild and deployed to Amazon ECS | `CodeBuild` `ECR` `ECS` `Docker` | ![last commit](https://img.shields.io/github/last-commit/vaibhavingle2002/AWS-ECS-CI-CD-AWS-DevOps-Project-with-GitHub?style=flat-square&color=f97316&label=updated) |

> **Credit where it is due:** the application code in CloudCart, the pipeline demo apps and the Terraform modules comes from my trainer's projects. The DevOps work is mine: clusters, images, pipelines, deployment, autoscaling and monitoring.

---

## Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,linux,ubuntu,docker,kubernetes,terraform,ansible,jenkins,githubactions,git&perline=10" alt="Core tools" />
</p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=prometheus,grafana,nginx,mysql,redis,python,bash,github,azure,gcp&perline=10" alt="More tools" />
</p>

| Area | Tools |
| :--- | :--- |
| **AWS** | EC2, S3, VPC, IAM, ALB, Auto Scaling, RDS, Route 53, Lambda, ECS Fargate, EKS, ECR, Secrets Manager, EventBridge, SES, CloudWatch |
| **Containers and Kubernetes** | Docker, Kubernetes, Amazon EKS, kOps, Helm, Ingress, StatefulSets, HPA |
| **CI/CD and GitOps** | Jenkins, GitHub Actions, AWS CodePipeline, CodeBuild, Argo CD |
| **Infrastructure as Code** | Terraform, Ansible |
| **Monitoring and DevSecOps** | Prometheus, Grafana, SonarQube, Trivy |
| **Scripting** | Python (Boto3), Bash, YAML |
| **Working knowledge** | Azure, GCP |

---

## Recent activity

This list updates itself through a GitHub Action.

<!--START_SECTION:activity-->
<!--END_SECTION:activity-->

---

## Certificates

- AWS Cloud Solutions Architect, Amazon Web Services on Coursera
- DevOps on AWS Specialization, Amazon Web Services on Coursera
- AWS Fundamentals Specialization, Amazon Web Services on Coursera
- DevOps with AWS Training (AWS, Azure, GCP), Naresh i Technologies

---

<details>
<summary><b>GitHub stats</b></summary>
<br/>
<p align="center">
  <img height="170em" src="https://github-readme-stats.vercel.app/api?username=vaibhavingle2002&show_icons=true&theme=buefy&include_all_commits=true&border_color=f97316&title_color=0f172a&icon_color=f97316" alt="GitHub stats" />
  <img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vaibhavingle2002&layout=compact&langs_count=8&theme=buefy&border_color=f97316&title_color=0f172a" alt="Top languages" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=vaibhavingle2002&theme=default&border=f97316&ring=f97316&fire=f97316&currStreakLabel=0f172a" alt="GitHub streak" />
</p>
</details>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vaibhavingle2002/vaibhavingle2002/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vaibhavingle2002/vaibhavingle2002/output/github-contribution-grid-snake.svg" />
    <img width="100%" alt="Contribution snake" src="https://raw.githubusercontent.com/vaibhavingle2002/vaibhavingle2002/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

---

## Contact

<p align="center">
  <a href="mailto:devopsguyvaibhav888@gmail.com">
    <img src="https://img.shields.io/badge/Email-devopsguyvaibhav888%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/vaibhav-ingle-82518a274">
    <img src="https://img.shields.io/badge/LinkedIn-Vaibhav%20Ingle-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>
