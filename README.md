# DevOps tasks: Terraform, CI/CD and Kubernetes

Hands-on exercises covering AWS infrastructure, container delivery and Kubernetes operations.

| Folder | What it covers |
|---|---|
| `Task1` | Terraform: VPC, public subnet, security group and an Ubuntu EC2 web server with an encrypted volume |
| `Task2` | Terraform for a load balancer, ECR and IAM, plus a GitLab CI pipeline (lint, test, build, deploy to ECS) for a Flask app |
| `Task3` | Bash scripts for Kubernetes pod troubleshooting and scaling, with written guides |
| `Task4.pdf` | Guide to securing a Kubernetes cluster on AWS |

## Run Task 1

Needs Terraform 1.0+, AWS credentials, and an EC2 key pair named `task1` in `ap-southeast-1`.

```bash
cd Task1
terraform init
terraform plan
terraform apply
```

This creates billable AWS resources. Remove them with `terraform destroy`.

## Collect pod diagnostics (Task 3)

```bash
bash Task3/k8-script.sh
```

It asks for a namespace and pod, then saves the pod's details, logs, events and node information to a folder.

## Scale a deployment on usage (Task 3)

```bash
bash Task3/scaleup.sh
```

It compares live CPU and memory use with what the pods request, then adds or removes one replica at a time within your limits. It needs `metrics-server`, `bc`, and CPU and memory requests on the deployment. For production, use a Kubernetes HorizontalPodAutoscaler.

## Before using this in production

- Restrict SSH in `Task1/security.tf`. It is open to all addresses for the exercise.
- Use a remote, encrypted Terraform backend instead of local state.
- `Task2/python-app` is not included, so the pipeline needs your own Flask app.
- `Task2` does not define the ECS cluster, service or task definition. The pipeline expects them to exist.
