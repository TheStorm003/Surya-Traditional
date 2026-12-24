# Surya Traditional
![CI](https://github.com/TheStorm003/Surya-Traditional/actions/workflows/ci.yml/badge.svg)

A multi-page website for online pooja services, built with HTML, CSS and JavaScript, using Supabase as the database. This repo also shows the DevOps work around it: containerisation, CI/CD and infrastructure as code.

## Architecture
```mermaid
flowchart LR
  Dev[Developer push] --> GH[GitHub repo]
  GH --> CI[GitHub Actions: build and smoke test]
  CI --> GHCR[(GitHub Container Registry)]
  TF[Terraform] --> EC2[AWS EC2: Nginx container]
  GHCR --> EC2
  User((Browser)) --> EC2
```

## Tech stack
HTML, CSS, JavaScript, Supabase, Docker, Nginx, GitHub Actions, GitHub Container Registry, Terraform, AWS EC2

## Run locally with Docker
```bash
docker build -t surya-traditional:local .
docker run -d -p 8080:80 --name surya surya-traditional:local
```
Open http://localhost:8080

## CI/CD pipeline
On every push to `main`, GitHub Actions builds the image, starts it and checks that `index.html` responds, then publishes it to GitHub Container Registry (tagged `latest` and with the commit SHA).

![Pipeline run](docs/git2.JPG)

## Deploy to AWS with Terraform
```bash
cd terraform
terraform init
terraform plan
terraform apply
# open the site_url output in a browser
terraform destroy   # remove everything when done
```
This creates a security group allowing HTTP and an EC2 instance that installs Docker and runs the published image.

## Notes and limitations
- The OTP login is a front-end demo; the OTP is generated in the browser and is not real authentication.
- The Supabase key in the front-end code is the public "anon" key; access is protected with Row Level Security.
- The Terraform setup is for learning: a single instance, HTTP only, no load balancer.

## What I learned
Through the Surya Traditional project, I gained practical experience in both web development and DevOps practices.
- Frontend Development: Learned to build a multi-page, responsive website using HTML, CSS and JavaScript.
- Database Integration: Gained experience integrating Supabase with the frontend to store and retrieve user data.
- Authentication and Security: Understood login workflows, OTP verification concepts, public API keys and Row Level Security (RLS).
- Containerisation: Learned how to create Docker images and run web applications inside containers.
- CI/CD Automation: Learned to configure GitHub Actions to automatically build, test and publish Docker images whenever code is pushed to GitHub.
- Infrastructure as Code: Learned to use Terraform to provision AWS resources, configure security groups and launch EC2 instances.
- Cloud Deployment: Understood how to deploy a containerised application on AWS EC2 and access it over the internet.
- DevOps Workflow: Gained an understanding of the complete software delivery lifecycle, from writing code and version control to automated testing, image publishing and cloud deployment.
- Overall Learning: This project helped me understand how frontend development, database integration, Docker, CI/CD pipelines, cloud infrastructure and automation work together to take a web application from local development to cloud deployment.
