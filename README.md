# Company Website – Automated Jenkins CI/CD Pipeline

## Overview
A responsive static company landing page built with HTML5 and CSS3, containerized with Nginx (`nginx:alpine`), and deployed automatically using a three-server Jenkins CI/CD architecture (Jenkins Controller, Build Server, and Deployment Server).

## Project File Structure
- `index.html` – Main landing page containing navigation, hero, about, services, why choose us, contact, and footer sections.
- `style.css` – Responsive stylesheet using CSS Grid, Flexbox, hover states, and media queries.
- `Dockerfile` – Packages the static site into an `nginx:alpine` image exposing container port `80`.
- `Jenkinsfile` – Declarative pipeline splitting build/push tasks onto `build-server` and pull/deploy tasks onto `deploy-server`.
- `README.md` – Project documentation.

## How Docker Is Used
The `build-server` builds the Docker image from the `Dockerfile`, tags it with both the Jenkins `$BUILD_NUMBER` and `latest`, and pushes it to Docker Hub. The `deploy-server` pulls `latest` from Docker Hub, removes the old container, and runs the new container with host port `9090` mapped to container port `80` (`-p 9090:80`).

## Jenkins Deployment Flow
1. **Build Server (`build-server`):** Checkout → Docker Image Build → Docker Hub Login → Docker Image Push.
2. **Deployment Server (`deploy-server`):** Check Server → Pull Latest Image → Stop Old Container → Run New Container → Verify Deployment (`curl http://localhost:9090`).
