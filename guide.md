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