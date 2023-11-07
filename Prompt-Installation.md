# Prompt Installation

There's a automatic installation that will build the docker and run the Terraform task and orchestrate the Fargate Deployment using the bash script.

## Execute the install.sh

1) Go to script folder, ``cd script``
2) Run the installation script ``./install.sh``
3) Follow the instruction

> Note: Please be aware if you re-run this multiple times, it might failed at deleting the ECR, you can either delete this manually via CLI or Dashboard, both the images and ECR namespace