# Python Cloud Run Example with Terraform

This repository contains a simple Python Flask application and Terraform configuration to deploy it to Google Cloud Run.

## Structure

- `app/` - Python application, requirements, and Dockerfile
- `terraform/` - Terraform configuration for GCP resources

## Prerequisites

- Google Cloud CLI installed and authenticated
- A GCP project with billing enabled
- Terraform installed
- Docker installed if you plan to build and push the container image locally

## Setup

1. Set your project and region in `terraform/terraform.tfvars`.
2. Enable required APIs:
   - Cloud Run
   - Artifact Registry
   - Cloud Build

## Deploy

1. Build the Docker image and push to Artifact Registry:
   ```bash
   cd app
   export PROJECT_ID=your-gcp-project-id
   export REGION=us-central1
   export REPO_NAME=cloud-run-repo
   export IMAGE=us-central1-docker.pkg.dev/$PROJECT_ID/$REPO_NAME/cloud-run-app:latest

   gcloud auth configure-docker us-central1-docker.pkg.dev
   docker build -t "$IMAGE" .
   docker push "$IMAGE"
   ```

2. Apply Terraform:
   ```bash
   cd terraform
   terraform init
   terraform apply
   ```

3. After apply, view the Cloud Run URL from Terraform output.

## Notes

- `terraform/main.tf` creates an Artifact Registry repository, Cloud Run service, and IAM policy for public access.
- Update the `image_uri` variable in `terraform/terraform.tfvars` to match the pushed image.
