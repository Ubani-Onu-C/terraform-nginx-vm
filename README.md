# Azure Terraform NGINX VM Project

## Overview
This project uses Terraform to deploy an Azure Linux VM with networking and NGINX web server.

## Architecture
- Resource Group
- Virtual Network
- Subnet
- Public IP
- Network Security Group (SSH + HTTP)
- Linux VM (Ubuntu 22.04)
- NGINX Web Server

## Access
- SSH: azureuser@<public-ip>
- Web: http://<public-ip>

## Status
Successfully deployed using Terraform on Azure.
