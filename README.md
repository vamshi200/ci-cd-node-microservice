# CI/CD Microservice | Node.js, Docker, GitHub Actions & AWS

[![CI/CD Pipeline](https://github.com/vamshi200/ci-cd-node-microservice/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/vamshi200/ci-cd-node-microservice/actions/workflows/ci-cd.yml)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?logo=terraform&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

A hands-on DevOps and cloud engineering project that demonstrates how to package a Node.js HTTP microservice into a Docker image, publish it to Docker Hub, and automate deployment to an AWS EC2 instance using GitHub Actions. Terraform provides a starting point for infrastructure provisioning, while NGINX provides a reverse proxy configuration for routing incoming HTTP traffic to the running application.

| Project at a glance | Details |
| --- | --- |
| Domain | DevOps, cloud engineering, software deployment |
| Application | Node.js and Express HTTP microservice |
| Container | Docker |
| CI/CD | GitHub Actions |
| Container registry | Docker Hub |
| Deployment target | AWS EC2 |
| Infrastructure as Code | Terraform |
| HTTP reverse proxy | NGINX |
| License | MIT |

## Table of contents

- [Project overview](#project-overview)
- [Problem statement and use case](#problem-statement-and-use-case)
- [System architecture](#system-architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Application and API](#application-and-api)
- [Run locally](#run-locally)
- [CI/CD pipeline](#cicd-pipeline)
- [Provision infrastructure with Terraform](#provision-infrastructure-with-terraform)
- [Configure AWS EC2 and NGINX](#configure-aws-ec2-and-nginx)
- [Configure GitHub Actions](#configure-github-actions)
- [Validation and troubleshooting](#validation-and-troubleshooting)
- [Engineering decisions and production roadmap](#engineering-decisions-and-production-roadmap)
- [Security and cost considerations](#security-and-cost-considerations)
- [License and author](#license-and-author)

## Project overview

Modern software development requires more than writing application code. Engineering teams need a repeatable process that turns a source-code change into a deployable application, delivers it to an environment, and makes it accessible to users.

This project demonstrates that delivery lifecycle with a compact Express service. A push to the repository's `main` branch triggers a GitHub Actions workflow that checks out the code, builds a Docker image, pushes the image to Docker Hub, and connects to an EC2 host over SSH to replace the running application container. The included Terraform configuration can provision a basic EC2 instance, and the NGINX configuration can forward requests on port 80 to the application on port 3000.

The application itself is intentionally small so the focus remains on the infrastructure and software delivery workflow rather than complex business logic.

**Implementation scope:** This repository contains one demonstration microservice, not a complete multi-service e-commerce application. The deployment workflow is implemented, but requires separately configured infrastructure, registry credentials, networking, and SSH access. No live deployment or passing end-to-end test is asserted by this documentation.

## Problem statement and use case

### E-commerce service delivery

Imagine an e-commerce engineering team responsible for deploying independent backend services for orders, payments, inventory, and notifications. Manually packaging and deploying each change can lead to inconsistent environments, configuration errors, delayed releases, and difficult recovery when a deployment fails.

A CI/CD pipeline provides a consistent way to move source changes through the delivery process:

- Build an application using a controlled environment.
- Package the application and its runtime dependencies together.
- Store the resulting image in a shared registry.
- Deploy a chosen image to an application host.
- Route incoming traffic to the deployed service.
- Make the same process repeatable for subsequent releases.

This repository implements the delivery pattern using a simple Express service that can serve as a starting template for one component of such a system.

An expanded e-commerce architecture could add independent order, payment, inventory, and notification APIs, each with its own tests, image, configuration, and release pipeline. Those business services, databases, and integrations are not present in this repository.

## System architecture

### Build and deployment architecture

```mermaid
flowchart TD
    A["Developer<br/>Code changes"] -->|"Push to main"| B["GitHub repository"]
    B --> C["GitHub Actions<br/>Ubuntu runner"]
    C --> D["Docker build<br/>Package Node.js service"]
    D -->|"Publish image"| E[("Docker Hub<br/>ci-cd-node-app:latest")]
    C -->|"SSH deployment script"| F["AWS EC2 host"]
    E -->|"Pull image"| F
    F --> G["Docker container<br/>node-app · Port 3000"]
    H["Terraform<br/>Basic EC2 provisioning"] -.-> F
```

### Application request flow

```mermaid
flowchart LR
    A["Client or browser"] -->|"HTTP :80"| B["NGINX<br/>Host reverse proxy"]
    B -->|"HTTP :3000"| C["Docker port mapping<br/>Host 3000 → Container 3000"]
    C --> D["Node.js / Express<br/>GET /"]
    D -->|"Plain-text response"| C
    C --> B
    B --> A
```

The first diagram shows the delivery workflow. The second shows the intended runtime request path when NGINX is installed on the EC2 host and configured with the provided proxy file. The application can also be reached directly on port 3000 from the host.

Terraform provisioning and NGINX installation are independent setup steps; the current GitHub Actions workflow does not run Terraform or install the proxy.

## Technology stack

| Technology | Purpose |
| --- | --- |
| JavaScript / Node.js | Application runtime |
| Express | HTTP server and route handling |
| Docker | Consistent packaging of application and dependencies |
| Docker Hub | Hosting and distributing container images |
| Git and GitHub | Version control and source-code collaboration |
| GitHub Actions | Automating the build, publish, and deployment steps |
| SSH | Remote execution of deployment commands on the EC2 host |
| AWS EC2 | Virtual-machine hosting for the Docker container |
| Terraform | Declarative definition of a basic EC2 instance |
| NGINX | Forwarding HTTP requests from port 80 to the application |

## Repository structure

```text
ci-cd-node-microservice/
├── app/
│   └── index.js                 # Express application and GET / route
├── Dockerfile                   # Container image definition
├── .github/
│   └── workflows/
│       └── ci-cd.yml            # Build, registry push and SSH deployment workflow
├── nginx/
│   └── default.conf             # NGINX reverse proxy configuration
├── terraform/
│   ├── main.tf                  # AWS provider and EC2 resource
│   ├── variables.tf             # EC2 key-pair name input
│   └── outputs.tf               # Provisioned EC2 instance ID
├── LICENSE                      # MIT License
└── README.md                    # Project documentation
```

## Application and API

The service in [`app/index.js`](./app/index.js) creates an Express application listening on port 3000 and exposes a single HTTP route.

| Method | Route | Expected behavior |
| --- | --- | --- |
| GET | `/` | Returns a greeting identifying the Node.js microservice |

Relevant implementation:

```javascript
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('Hello from Node.js microservice running via CI/CD 🚀');
});

app.listen(port, () => {
  console.log(`App listening on port ${port}`);
});
```

### Example request

```bash
curl -i http://localhost:3000/
```

Expected response body:

```text
Hello from Node.js microservice running via CI/CD 🚀
```

The expected HTTP status is 200 when the application is running. This route can be used as a basic smoke-test target. The repository does not currently include a dedicated health endpoint, a database, authentication, or automated unit and integration tests.

## Run locally

### Prerequisites

- Git
- Docker Desktop or Docker Engine, running locally
- A terminal

AWS, Terraform, NGINX, and a Docker Hub account are not required for this local Docker demonstration.

### 1. Clone the repository

```bash
git clone https://github.com/vamshi200/ci-cd-node-microservice.git
cd ci-cd-node-microservice
```

### 2. Build the Docker image

```bash
docker build -t ci-cd-node-app:local .
```

The [`Dockerfile`](./Dockerfile) defines how the application is packaged:

```dockerfile
FROM node:20
WORKDIR /usr/src/app
COPY app/index.js ./index.js
RUN npm install express
EXPOSE 3000
CMD ["node", "index.js"]
```

| Instruction | Purpose |
| --- | --- |
| `FROM node:20` | Uses the Node.js 20 base image |
| `WORKDIR` | Sets the application working directory inside the container |
| `COPY` | Copies the Express source into the image |
| `RUN npm install express` | Installs the runtime dependency during the build |
| `EXPOSE 3000` | Documents the container's application port |
| `CMD` | Starts the Node.js application when the container runs |

The current image uses Node.js 20, which has reached end of life. Before using this image in production, migrate to a supported Node.js LTS release, declare dependencies in a package manifest and lockfile, and retest the application.

### 3. Start the container

```bash
docker run -d --name node-app -p 127.0.0.1:3000:3000 ci-cd-node-app:local
```

This binds the service to the local loopback interface. Open [http://localhost:3000](http://localhost:3000) or run:

```bash
curl -i http://localhost:3000/
```

### 4. Inspect and stop the container

```bash
docker ps
docker logs node-app
docker stop node-app
docker rm node-app
```

The removal command targets only the demonstration container named `node-app`. There is no Docker Compose configuration in the current repository.

## CI/CD pipeline

The workflow is defined in [`.github/workflows/ci-cd.yml`](./.github/workflows/ci-cd.yml). Its current trigger is:

```yaml
on:
  push:
    branches: [ main ]
```

This means normal pushes to `main` initiate the workflow. Pull requests are not separately configured as a trigger.

### What is CI/CD?

**Continuous Integration (CI)** combines source changes through a repeatable build and verification process. In a complete CI system, automated tests and other checks guard against regressions.

**Continuous Delivery / Deployment (CD)** makes validated artifacts deployable and, in an automated deployment workflow, releases them to the target environment.

In this repository, the workflow implements automated image building, registry publication, and deployment. Despite the job name `build-test-deploy`, there is no dedicated test or lint step yet.

### Workflow stages

| Stage | Actual implementation | Output |
| --- | --- | --- |
| Checkout | `actions/checkout@v2` | Source code on the hosted runner |
| Docker setup | `docker/setup-buildx-action@v2` | Docker build environment |
| Registry authentication | Docker login via `--password-stdin` and GitHub secrets | Authenticated Docker Hub session |
| Build | `docker build` from the root Dockerfile | Container image tagged `latest` |
| Publish | `docker push` to Docker Hub | Registry-hosted image |
| Remote deployment | `appleboy/ssh-action@master` | SSH execution on the configured EC2 host |
| Replace container | Pull image, stop/remove the named container, start a new one | Running application on port 3000 |

### Image publication

The workflow tags and pushes the built image using this convention:

```text
DOCKER_USERNAME/ci-cd-node-app:latest
```

Here, `DOCKER_USERNAME` is replaced by the configured Docker Hub account name. The image bundles the application code and runtime dependencies, separating packaging from execution on the remote host.

### Remote deployment

The workflow's SSH step executes the following sequence on EC2, shown with an example image namespace:

```bash
docker pull YOUR_DOCKER_USERNAME/ci-cd-node-app:latest
docker stop node-app || true
docker rm node-app || true
docker run -d -p 3000:3000 --name node-app YOUR_DOCKER_USERNAME/ci-cd-node-app:latest
```

The first command fetches the published image, the next two remove the previous named container if present, and the final command starts the replacement container.

This is a simple in-place deployment strategy. It does not provide rolling updates, health-gated releases, automated rollback, or zero-downtime guarantees. Stopping the previous container can interrupt service.

## Provision infrastructure with Terraform

Terraform is used to describe a basic AWS EC2 resource declaratively instead of creating the instance entirely through manual console steps.

### Included configuration

| File | Role |
| --- | --- |
| [`terraform/main.tf`](./terraform/main.tf) | Selects the AWS provider in `us-east-1` and declares the EC2 instance |
| [`terraform/variables.tf`](./terraform/variables.tf) | Defines the required `key_name` variable |
| [`terraform/outputs.tf`](./terraform/outputs.tf) | Outputs the EC2 instance ID |

The instance resource uses the original example AMI ID, a `t2.micro` instance type, the supplied EC2 key-pair name, and the tag `Name=NodeAppServer`.

### Before applying the configuration

- Authenticate the Terraform AWS provider using approved AWS credentials.
- Make sure the specified region and EC2 instance type are appropriate for your account.
- Verify the hardcoded AMI is available, supported, and compatible with the intended SSH username and Docker installation instructions. It may need replacement with a current AMI.
- Create or select an existing EC2 key pair in the same region.
- Plan networking configuration explicitly: the repository does not declare a VPC, subnet, security group, or public IP configuration.
- Review the expected AWS costs before provisioning.

### Terraform commands

From the root of the repository:

```bash
cd terraform
terraform init
terraform fmt -check
terraform validate
terraform plan -var="key_name=YOUR_KEY_PAIR"
```

Replace `YOUR_KEY_PAIR` with your actual EC2 key-pair name. Inspect the plan before creating anything. If the reviewed configuration and cost are acceptable:

```bash
terraform apply -var="key_name=YOUR_KEY_PAIR"
terraform output instance_id
```

Terraform creates the EC2 instance only; it does not install Docker, configure NGINX, publish an image, or start the application. Obtain the host address from the EC2 console and configure the host before enabling deployment.

## Configure AWS EC2 and NGINX

### 1. Prepare the EC2 deployment host

The deployment server needs:

- A supported Linux AMI and a reachable host address.
- An SSH key pair and the appropriate operating-system login user.
- Docker Engine installed, running, and usable by the deployment user.
- Outbound connectivity to Docker Hub.
- A network path allowing the GitHub Actions runner to reach SSH.
- A security group and host firewall configured according to your environment's access policy.

The workflow currently uses the SSH username `ec2-user`. If the chosen AMI requires another username, update the workflow accordingly. When the registry repository is private, ensure that the EC2 host can authenticate to Docker Hub with appropriate read access; the hosted runner's registry login does not automatically authenticate the remote host.

Avoid broadly exposing SSH or the application port. If NGINX is the public entry point, restrict direct access to port 3000.

### 2. Configure NGINX as a reverse proxy

The file [`nginx/default.conf`](./nginx/default.conf) defines a server listening on port 80 and proxies requests to:

```nginx
proxy_pass http://localhost:3000;
```

That upstream address assumes NGINX runs directly on the same host as the container's published application port. If NGINX is deployed in a separate container, its own `localhost` is not the application container; use an appropriate Docker network and upstream service address instead.

After installing NGINX on the host using the selected operating system's supported method, place the supplied configuration in the appropriate NGINX configuration directory, avoiding conflicts with existing default sites. Validate the configuration and reload NGINX if you manage it through systemd:

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -i http://127.0.0.1/
```

The included configuration provides a single HTTP reverse proxy. It does not implement multi-instance load balancing or HTTPS termination.

A production-facing service should use HTTPS, suitable proxy headers, request limits, and an appropriate access policy before exposure to external traffic.

## Configure GitHub Actions

### Required secrets

In GitHub, navigate to the repository's **Settings → Secrets and variables → Actions** and add the following repository secrets.

| Secret | Expected value |
| --- | --- |
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub credential or a suitable access token with image-push permission |
| `EC2_HOST` | Reachable EC2 hostname or IP address |
| `EC2_KEY` | Private SSH key corresponding to the EC2 deployment user's authorized public key |

Keep credentials in the approved secret store. Do not put actual secret values in the workflow, source code, terminal history, or documentation.

### Run the delivery pipeline

Once the EC2 host is prepared and registry credentials are configured, a normal push to `main` triggers the workflow:

```bash
git add app/index.js
git commit -m "Deploy application update"
git push origin main
```

Only run these commands when you intend to deploy the changes. The example assumes you have changed the application file; stage other intended files as appropriate. Watch progress in the [Actions tab](https://github.com/vamshi200/ci-cd-node-microservice/actions).

For documentation-only commits, a commit message containing `[skip ci]` can prevent this push-triggered workflow from unnecessarily replacing the running container. This is useful until documentation-only path filters are added.

## Validation and troubleshooting

### Local and deployed smoke tests

After starting the container, check the expected response:

```bash
curl --fail --silent --show-error http://localhost:3000/
```

On the EC2 host, verify the container and logs:

```bash
docker ps --filter name=node-app
docker logs --tail 50 node-app
curl --fail http://127.0.0.1:3000/
```

If NGINX is enabled, also request `http://127.0.0.1/` on the host and verify that it returns the same application response.

### End-to-end checklist

- [ ] Docker builds the image locally.
- [ ] A local container starts and responds to `GET /` successfully.
- [ ] Terraform validates and its reviewed plan matches the intended infrastructure.
- [ ] The EC2 host is ready for deployment and the correct deployment user can use Docker.
- [ ] GitHub Actions can authenticate and publish the image to Docker Hub.
- [ ] The EC2 host can pull and run the published image.
- [ ] The deployed service returns the expected HTTP response.
- [ ] NGINX proxies HTTP requests successfully if configured.

These are validation steps, not a record of completed tests.

| Symptom | What to check |
| --- | --- |
| Docker build fails | Confirm Docker is running and the base image and npm dependency are available. |
| Port 3000 already in use | Stop the conflicting local process/container or change the host-side port for local testing. |
| Docker Hub authentication or push fails | Verify registry credentials, permissions, and image namespace. |
| SSH connection fails | Check host address, username, private key, networking, and security-group rules. |
| Docker pull fails on EC2 | Verify the image exists and the host has registry access, DNS, and network connectivity. |
| Container starts and exits | Inspect `docker ps -a` and `docker logs node-app`. |
| NGINX returns 502 | Confirm the application is running and the proxy upstream is reachable. |
| Terraform rejects the AMI or instance configuration | Verify region-specific AMI availability, instance compatibility, networking, and permissions. |

## Engineering decisions and production roadmap

This project favors a compact delivery example over the operational complexity of a production platform. The application is deliberately stateless, the artifact is a Docker image, and the deployment target is a single EC2 host.

| Current design | Recommended production enhancement |
| --- | --- |
| Single Express greeting endpoint | Add real domain APIs, request validation, health/readiness endpoints and error handling |
| No dedicated automated tests | Add unit tests, HTTP integration tests, linting, dependency and container scanning |
| Node.js 20 base image and unpinned Express installation | Use a supported LTS image, versioned dependency manifest, reproducible lockfile and non-root runtime |
| `latest` image tag | Publish immutable version or commit-SHA tags; deploy a verified image digest |
| Push to main immediately runs deployment | Add pull-request CI, protected branches, environment approvals and separation of build and release |
| In-place stop/remove/run | Add health checks, automatic rollback, rolling or blue-green deployments, restart policy and safer release orchestration |
| GitHub Actions version references and SSH action tracking `master` | Upgrade actions and pin reviewed versions using immutable commit SHAs |
| Basic Terraform EC2 configuration | Define VPC, subnet, security groups, provider constraints, remote state and host bootstrap |
| One EC2 instance and one proxy upstream | Add a load balancer, multiple replicas or a managed container service when warranted |
| Basic container logs | Add structured logging, latency/error metrics, monitoring and actionable alerts |

### Possible e-commerce expansion

An extension of this prototype could model an order service, inventory service, payment service and notification service. Each component could have its own Docker image, API contract and automated tests. Separate service boundaries would also introduce challenges around distributed tracing, retries, idempotency, data ownership, and consistent handling of partial failures.

AWS ECS, Kubernetes, messaging systems, and managed databases are possible next steps, not technologies currently implemented in the repository.

## Security and cost considerations

- Keep SSH credentials and Docker Hub tokens private, restrict their privileges, and rotate them according to your security policy.
- Prefer reviewed, immutable GitHub Action references and verify SSH host identity.
- Restrict network ingress and configure TLS before exposing the service publicly.
- Keep Terraform state and associated credentials protected; do not commit sensitive state data.
- EC2 instances, storage, public IP addresses, traffic, and other resources may generate AWS charges even for a small demonstration. Stop or remove resources no longer needed after checking the impact.
- Review Docker Hub usage and GitHub Actions usage according to your account plan.

## What this project demonstrates

- Designing a repeatable software delivery workflow from source code to a containerized service.
- Building HTTP applications with Node.js and Express.
- Packaging applications with Docker and publishing artifacts to a registry.
- Automating deployment through GitHub Actions and SSH.
- Introducing cloud infrastructure provisioning with Terraform.
- Understanding the relationship between reverse proxies, application ports, container networking, and cloud hosts.
- Identifying the operational safeguards required when moving from a demonstration to a production system.

## Reference documentation

- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [GitHub Actions — Skipping workflow runs](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs)
- [Docker documentation](https://docs.docker.com/)
- [Docker registry authentication](https://docs.docker.com/reference/cli/docker/login/)
- [Node.js release status](https://nodejs.org/en/about/previous-releases)
- [AWS EC2 documentation](https://docs.aws.amazon.com/ec2/)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [NGINX reverse proxy documentation](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)

## License and author

Released under the [MIT License](./LICENSE).

**Author:** Vamshi Kardhanoori  
**GitHub:** [vamshi200](https://github.com/vamshi200)

Contributions and suggestions are welcome.
