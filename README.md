
# Infrastructure as Code Using Terraform and Docker

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker to provision, configure, and manage containerized infrastructure.

Using the Terraform Docker provider, I deployed an Nginx web server connected to a custom Docker network within GitHub Codespaces. The implementation includes configurable infrastructure, deployment verification, infrastructure modifications, and automated resource cleanup.

The project demonstrates practical experience with Terraform workflows, Docker networking, infrastructure lifecycle management, troubleshooting, and technical documentation.

## Key Accomplishments

- Provisioned an Nginx container and custom Docker network using Terraform.
- Configured reusable variables and outputs for infrastructure management.
- Validated infrastructure using Terraform CLI commands and Docker inspection.
- Verified HTTP 200 responses and successful Nginx deployment.
- Modified the external web server port from 8080 to 8081 using Terraform.
- Destroyed managed resources and verified successful cleanup.
- Documented deployment and testing with 23 evidence screenshots.

## Project Objectives

- Learn how Terraform manages infrastructure through code.
- Configure a Docker provider and define infrastructure resources.
- Use Terraform commands to deploy and manage resources.
- Verify Docker networking and web server functionality.
- Document the deployment and testing process.

## Tools and Technologies

- Terraform
- Docker
- Nginx
- GitHub Codespaces
- Visual Studio Code
- Git and GitHub

## Project File Structure

```text
terraform-docker-project/
├── main.tf
├── versions.tf
├── variables.tf
├── outputs.tf
├── .terraform.lock.hcl
├── .gitignore
├── README.md
└── docs/
```

### File Descriptions

- `main.tf` — Defines the Docker image, network, and web server container.
- `versions.tf` — Configures Terraform and the Docker provider.
- `variables.tf` — Defines configurable values such as the container name and external port.
- `outputs.tf` — Displays useful deployment information.
- `.terraform.lock.hcl` — Records provider dependency selections.
- `.gitignore` — Excludes temporary and sensitive Terraform files.
- `docs/` — Stores project documentation and screenshots.

## Prerequisites

Before running this project, make sure you have:

1. Terraform installed.
2. Docker installed and running.
3. Git installed if cloning the repository.
4. A terminal or development environment such as GitHub Codespaces.

This project was tested using Docker in GitHub Codespaces. Docker Desktop is not required when using a Codespace with a working Docker engine.

## Deployment Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/yassinahmed323/terraform-docker-project.git
cd terraform-docker-project
```

### 2. Initialize Terraform

```bash
terraform init
```

This downloads the required Terraform provider and initializes the project.

### 3. Format and Validate

```bash
terraform fmt
terraform validate
```

These commands format the Terraform configuration and check for errors.

### 4. Review the Infrastructure Plan

```bash
terraform plan
```

This previews the changes Terraform intends to make.

### 5. Deploy the Infrastructure

```bash
terraform apply
```

Review the proposed changes, type `yes`, and press Enter to approve the deployment.

Terraform creates and manages the Docker resources defined in the configuration.

## Verify the Deployment

Check that the Nginx container is running:

```bash
docker ps
```

Check that the Docker network exists:

```bash
docker network ls
```

Inspect the network:

```bash
docker network inspect terraform-web-network
```

Confirm the container is connected to the network:

```bash
docker inspect terraform-nginx-web --format '{{json .NetworkSettings.Networks}}'
```

## Access the Web Server

The Nginx web server uses port `8080` by default.

From inside the development environment, test the server:

```bash
curl -I http://localhost:8080
```

A successful response includes:

```text
HTTP/1.1 200 OK
```

For a local Docker installation, open:

http://localhost:8080

When using GitHub Codespaces, open the **Ports** tab in VS Code and select the forwarded address for port `8080`.

The browser should display the default Nginx welcome page.

## Terraform Outputs

After deployment, Terraform displays useful information, including:

- Container name: `terraform-nginx-web`
- Docker network: `terraform-web-network`
- External port: `8080`
- Web server URL: `http://localhost:8080`

You can view the outputs again using:

```bash
terraform output
```

## Making Infrastructure Changes

Terraform allows infrastructure changes to be managed through configuration files.

For example, the external port can be changed by updating the relevant variable.

After changing the configuration, run:

```bash
terraform plan
terraform apply
```

Terraform compares the desired configuration with the current infrastructure and determines the required changes.

## Remove the Infrastructure

To remove the resources managed by Terraform, run:

```bash
terraform destroy
```

Review the destruction plan and type `yes` to confirm.

**Warning:** This removes the Terraform-managed Docker resources. Run this command only when you are ready to clean up the deployment.

## Project Results

I successfully initialized, formatted, validated, planned, and applied my Terraform configuration.

I verified that:

- The Nginx Docker container was running.
- The Docker network was created.
- The container was connected to the correct network.
- The web server returned an HTTP 200 OK response.
- The Nginx welcome page loaded successfully in my browser.

## Conclusion

This project helped me understand how Terraform can be used to manage infrastructure through code instead of manually creating resources. I gained hands-on experience with Terraform commands, Docker containers, networking, and troubleshooting.

These skills are relevant to my goal of working in Cloud Engineering and DevOps.

## Terraform Infrastructure Change

For SCRUM-51, I updated the external port of my Nginx Docker container from 8080 to 8081 using Terraform.

I modified the `external_port` variable in `variables.tf`, reviewed the changes using `terraform plan`, and deployed the update using `terraform apply`.

Terraform replaced the existing container to apply the new port configuration. I verified the updated container using `docker ps`, confirmed that the web server returned HTTP 200 OK using `curl -I http://localhost:8081`, and checked the updated values using `terraform output`.

The infrastructure change was successful, and the Nginx web server is now accessible on port 8081.

Evidence:
- `docs/evidence/17-terraform-port-change-plan.png`
- `docs/evidence/18-terraform-port-change-apply.png`
- `docs/evidence/19-terraform-port-change-verification.png`

## Terraform Destroy and Resource Cleanup

For SCRUM-52, I verified that Terraform could successfully remove the Docker infrastructure created during my quarter project.

I first ran `terraform plan -destroy` to review the resources scheduled for removal. The plan showed 2 resources to destroy.

I then ran `terraform destroy` and confirmed the operation. Terraform reported:

`Destroy complete! Resources: 2 destroyed.`

After the cleanup, I ran the following commands:

- `docker ps -a` — Confirmed no Docker containers remained.
- `docker network ls` — Confirmed the custom `terraform-web-network` was removed.
- `terraform state list` — Confirmed no Terraform-managed resources remained.

The cleanup was successful, and my Terraform configuration, documentation, and project evidence were preserved.

### Evidence

- `docs/evidence/20-terraform-destroy-plan.jpeg`
- `docs/evidence/21-terraform-destroy-complete.jpeg`
- `docs/evidence/22-terraform-cleanup-verification.jpeg`

After successfully deploying, testing, and modifying my Terraform infrastructure, I completed the cleanup process using Terraform destroy. I verified that the managed resources were removed while preserving the configuration files, documentation, and screenshots in my GitHub repository. The infrastructure can be redeployed using Terraform apply

