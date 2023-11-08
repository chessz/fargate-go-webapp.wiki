# Installation

This is a demo of deploying a Go Web Application onto AWS Account using Containerised docker within Elastic Container Registry (ECR) and Fargate implementation.

## Introduction

This will orchestrate a Terraform deployment onto any region of your choice in AWS account.

## Pre-requisite

Command line interfaces (CLIs) that's required to deploy this Patchwork's Web Application to AWS.

** Note: ** This is my current version (using Windows choco), and likely other version slightly older/newer would work too. 

* Terraform CLI (``e.g Terraform v.1.6.3``)
* AWS CLI (``e.g aws-cli/2.13.32 Python/3.11.6 Windows/10 exe/AMD64 prompt/off``)
  * Programmatically Access Key/Secrets
  * Configured
* Docker ``e.g Docker version 24.0.7, build afdd53b``
* GIT CLI ``e.g git version 2.42.0.windows.1``
  * Git configuration setup to clone the repo

## Step-by-step instruction (Manual)

1. Clone this repository ``git clone git@github.com:chessz/<name of the repo>.git``

2. Configure your AWS region e.g eu-west-2
```
aws configure
```

3. Go to the terraform folder and create the terraform.tfvars file as follows
```
aws_access_key = youraccesskey
aws_secret_key = yoursecretkey
aws_region = yourawsregion
```

4. Now we will create and authenticate to AWS ECR (Docker registry) and push the image
> Note: Please change the ECR URI as per the output of the terraform above
 - e.g: $AWS_ECR_URI = 256111890451.dkr.ecr.us-east-1.amazonaws.com
 - e.g: $DOCKER_IMAGE = pw_ecr_dsop_webapp:latest
```
export AWS_ECR_URI="<your ecr uri>"
export AWS_REGION="<your region>"
export DOCKER_IMAGE="<your docker artifact:version>"
aws ecr create-repository --repository-name pw_ecr_dsop_webap --region $AWS_REGION
aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${AWS_ECR_URI}
docker build -t pw_ecr_dsop_webapp .
docker tag pw_ecr_dsop_webapp:latest ${AWS_ECR_URI}/${DOCKER_IMAGE}
docker push ${AWS_ECR_URI}/${DOCKER_IMAGE}
```

4. Now setup the initial ECR namespace to use your Docker image (We will push this image using docker CLI)
```
cd terraform
terraform init -backend-config=backend.tfvars
terraform apply -auto-approve
```
> Note: If you see ECR error, delete the ECR registry via CLI / Dashboard


6. Run terraform command and start create your infrastructure
```
cd terraform
terraform apply
```
7. The terraform should produce an ALB URL and just append it with port 8080