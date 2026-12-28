# Naveen Kalapala — Portfolio

<p align="center">
  <strong>Site Reliability Engineer · Observability Engineer</strong><br>
  Building reliable systems. Making production easier to understand.
</p>

<p align="center">
  <a href="https://naveenkalapala.github.io/"><img src="https://img.shields.io/badge/Live%20Portfolio-Visit-386b55?style=for-the-badge" alt="Visit portfolio"></a>
  <a href="https://www.linkedin.com/in/naveen-kalapala/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:naveenkalapala1252@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## About

This repository contains the source code for my personal engineering portfolio. It highlights my work across **AWS, Kubernetes, site reliability, observability, infrastructure automation, and AI-assisted incident investigation**.

I currently work at **Electronic Arts**, building and improving monitoring platforms, telemetry pipelines, alerting workflows, and tools that help engineering teams understand and operate production systems.

## Portfolio highlights

- **SRE & Observability:** Centralized Kubernetes observability across engineering teams using Prometheus, Grafana, Alertmanager, Loki, Tempo, and Grafana Mimir.
- **Metrics engineering:** Prometheus remote-write architecture, retention-aware tenant routing, metric filtering, and ingestion optimization.
- **Logging & incident response:** Centralized log discovery, alert workflows, and operational improvements.
- **Cloud automation:** Python / FastAPI integrations that bring AWS service metrics into Prometheus.
- **AI-assisted RCA:** Alert investigation workflows integrating Prometheus, Alertmanager, Kubernetes APIs, LangChain, LLMs, and Slack.
- **Grafana development:** A custom panel plugin built with React and TypeScript.

## Featured projects

| Project | What it does | Technologies |
|---|---|---|
| [AI Alert Insight Bot](https://github.com/naveenkalapala/monitoring-demo/tree/main/observability/alert-insight-bot) | Investigates alerts with read-only diagnostics, contextual findings, and Slack-based incident reports. | Python, LangChain, LLMs, Prometheus, Kubernetes, Slack |
| [Custom Grafana Metrics Visualization Plugin](https://github.com/naveenkalapala/grafana-custom-plugin) | Adds animated counter, metric card, and flip-counter visualizations for Prometheus metrics. | React, TypeScript, Grafana, Prometheus |
| [Terraform EKS](https://github.com/naveenkalapala/terraform-eks) | Infrastructure-as-code learning and implementation for AWS and EKS. | Terraform, AWS |

## Technology

<p>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white" alt="Grafana">
  <img src="https://img.shields.io/badge/Loki-F5A800?style=flat&logo=grafana&logoColor=black" alt="Loki">
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white" alt="Helm">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white" alt="Ansible">
  <img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat&logo=gitlab&logoColor=white" alt="GitLab CI">
</p>

**Observability:** Prometheus, Grafana, Grafana Mimir, Loki, Tempo, Grafana Alloy, Alertmanager, exporters  
**Cloud & containers:** AWS, Kubernetes, Amazon EKS, Docker, Helm  
**Infrastructure as Code:** Terraform, Ansible  
**Programming & automation:** Python, FastAPI, Bash, YAML  
**AI & incident investigation:** LangChain, LLM integration, AI-powered RCA, alert triage automation  
**CI/CD & version control:** Git, GitHub, GitLab, GitLab CI/CD

## About this website

The portfolio is intentionally lightweight: a responsive static website built with vanilla HTML, CSS, and JavaScript.

- Responsive layout for desktop, tablet, and mobile
- Light and dark themes
- Mobile navigation
- Scroll progress indicator and section-reveal effects
- Project category filtering
- Interactive sample incident-investigation walkthrough
- Reduced-motion support for accessibility
- No frontend framework or build step required

> The incident-investigation walkthrough is a front-end demonstration with sample output. It does not connect to live production telemetry or execute real diagnostics.

## Run locally

No package installation or build process is needed.

```bash
git clone https://github.com/naveenkalapala/naveenkalapala.github.io.git
cd naveenkalapala.github.io

# Start a local static server
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

## Project structure

```text
.
├── assets/
│   └── naveen-profile.jpg
├── index.html
└── README.md
```

## Deployment

This repository is configured as a GitHub Pages portfolio.

1. Push changes to the `main` branch.
2. In the repository, open **Settings → Pages**.
3. Confirm the publishing source is configured for the `main` branch.
4. GitHub Pages publishes the static site at:

   **https://naveenkalapala.github.io/**

A custom domain can also be connected through the GitHub Pages settings and the domain provider's DNS configuration. Domain registration is separate from GitHub Pages hosting.

## Contact

- **Portfolio:** [naveenkalapala.github.io](https://naveenkalapala.github.io/)
- **LinkedIn:** [Naveen Kalapala](https://www.linkedin.com/in/naveen-kalapala/)
- **GitHub:** [@naveenkalapala](https://github.com/naveenkalapala)
- **Email:** [naveenkalapala1252@gmail.com](mailto:naveenkalapala1252@gmail.com)

---

<p align="center">
  <sub>Designed and built by Naveen Kalapala · Always learning, building, and improving reliability.</sub>
</p>
