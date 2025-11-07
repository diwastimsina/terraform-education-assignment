# Getting stated with Terraform (Docker example)

## Introduction
In this short guide, you will learn how to:
- Install Terraform and confirm the installation.
- Create a minimal Terraform configuration using the Docker provider.
- Initialize Terraform, apply the configuration to start a container, and destroy it.

## Prerequisites
- Terraform 1.0.0 or later installed and in your PATH.
- Docker installed and running on your system.
- Basic terminal skills (macOS, Linux, or Windows WSL).

## Learning objectives
After completing this guide, you will be able to:
- Write and run a simple Terraform configuration.
- Use the Docker provider to deploy a container.
- Understand and fix a common provider mismatch.

## Step 1 — Create a working directory
```bash
mkdir terraform-demo
cd terraform-demo

## Step 2 - Create the Terraform Configuration File
- Create a new file called main.tf and open it in your preferred text editor.
```bash
touch main.tf

- Paste the following code into main.tf:


``` terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.latest
  name  = "training"

  ports {
    internal = 80
    external = 80
  }
}

## Step 3 - Initialize Terraform
- Initialize Terraform to download the Docker provider and prepare the working directory.
```bash
terraform init

- You should see output indicating successful initialization:

```Terraform has been successfully initialized!
- If you encounter errors, ensure Docker is running and Terraform is installed correctly.

## Step 4 — Apply the Configuration

```terraform apply

- Terraform will pull the NGINX Docker image
- State a new container named training on port 80
- You will be promoted to confirm - type yes and hit Enter

- Example output
```Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

- To verfiy your docker is running 
```docker ps

- You should see an NGINX container running.

## Step 5 — Destroy the Infrastructure
- When finished, clean up all created resources.
```bash
terraform destroy

- Confirm by typing yes and pressing Enter
- You ll see a message like:
```Destroy complete! Resources: 2 destroyed.

## Step 6 - Verify Cleanup
- Run the following commands to ensure everything was removed:
```docker ps -a
docker image

- No NGINX containers or images should remain.
