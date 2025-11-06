# Getting Started with Terraform

Terraform is an open-source tool for defining and provisioning infrastructure as code (IaC).

## Step 1: Install Terraform

Download the Terraform binary for your operating system from [Terraform.io](https://www.terraform.io/downloads).  
Follow the installation instructions for your platform.

## Step 2: Create a Project Directory

Create a directory for your Terraform configuration files.

```bash
$ mkdir terraform-demo
$ cd terraform-demo


## Step 3: Create a Configuration File

Create a file named main.tf.

bash
Copy code
$ touch main.tf
Paste the following configuration into the file:

hcl
Copy code
terraform {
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
## Step 4: Initialize Terraform
Run the following command to initialize the workspace and install the Docker provider.

bash
Copy code
$ terraform init
Check the output for errors. If successful, Terraform will download the required provider plugins.

## Step 5: Apply the Configuration
Run the configuration to create the container.

bash
Copy code
$ terraform apply
Terraform displays the planned changes. Type yes to confirm and create the resources.

## Step 6: Destroy the Infrastructure
To remove the container and clean up the resources:

bash
Copy code
$ terraform destroy
Type yes when prompted to confirm. Terraform removes all previously created resources.
