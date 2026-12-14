# Microservices Platform on AWS EKS

Six FastAPI services, containerized with Docker and deployed to Amazon EKS through a Jenkins pipeline. This is a personal project built to practise DevOps work: containers, CI/CD, Terraform, Kubernetes and persistent storage.

The focus is the deployment setup. The services do not call each other, and each one has its own SQLite database.

## Architecture

```mermaid
flowchart LR
    G[GitHub] --> J[Jenkins]
    J -->|Terraform| E[EC2 build server]
    J -->|SSH: copy code, run commands| E
    E -->|docker push| R[Amazon ECR]
    E -->|kubectl| K[Amazon EKS<br/>6 Deployments + 6 Services]
    R -->|image pull| K
    K --> V[(6 EBS gp3 volumes)]
```

## Services

| Service | Local port | Health endpoint |
|---|---|---|
| `authentication-service` | 8000 | `/api/v1/health` |
| `user-service` | 8001 | `/health` |
| `product-service` | 8002 | `/health` |
| `inventory-service` | 8003 | `/health` |
| `order-service` | 8004 | `/health` |
| `notification-service` | 8005 | `/health` |

On EKS, every service listens on port 8000 behind a ClusterIP Service, so it is reachable only inside the cluster.

## Tech stack

| Tool | Used for |
|---|---|
| Python, FastAPI | The six REST services |
| Docker, Docker Compose | One image per service, and running all six locally |
| Jenkins | Build, push, deploy and health checks |
| Terraform | Network and EC2 build server |
| Amazon ECR | Image registry |
| Amazon EKS | Running the containers |
| EBS CSI driver, gp3 | Keeping database files when pods restart |

## What is automated

**Terraform** creates a VPC, subnet, internet gateway, route table and association, security group, one EC2 instance and an Elastic IP.

**Jenkins** runs these 18 stages:

1. Check out the code.
2. Run Terraform `init`, `validate`, `plan` and `apply`.
3. Read the EC2 IP, check the tools on the server and connect it to EKS.
4. Copy the project to EC2.
5. Build six images, log in to ECR and push them, tagged with the Jenkins build number.
6. Apply the StorageClass, PVCs, Deployments (with the build tag) and Services.
7. Wait for each rollout to finish.
8. List the resources, run a health check on each service and remove unused images.

**Set up outside this repository:** the EKS cluster and node group, ECR repositories, IAM permissions, EBS CSI driver with EKS Pod Identity, AWS CLI and kubectl on the EC2 instance, and Jenkins itself.

## Run locally

You need Docker with the Compose plugin.

```bash
git clone https://github.com/kush1306/microservices-platform.git
cd microservices-platform

# create a .env file for each service
for s in *-service; do cp "$s/.env.example" "$s/.env"; done

docker compose up --build -d
curl http://localhost:8000/api/v1/health
curl http://localhost:8001/health
```

API docs for a service are at `http://localhost:<port>/docs`. Local data is lost when the containers are removed. Stop with `docker compose down`.

## Deploy to AWS

This creates paid AWS resources. The account ID, region (`us-east-1`), AMI, cluster name and allowed SSH IP are hardcoded, so change them for your setup.

**Before the first run**

- Create an EKS cluster named `microservices-eks` with a node group and the EBS CSI driver.
- Create six ECR repositories named after the service folders.
- Create an EC2 key pair named `mp_key`.
- Create a Kubernetes Secret named `auth-secret` with the key `SECRET_KEY`.
- Add three Jenkins credentials: `AWS_ACCESS_KEY`, `AWS_ACCESS_KEY_PRIVATE` and `SSH-KEY` (private key file).
- Make Terraform available on the Jenkins machine.

**Run**

1. Create a Jenkins pipeline job that uses `jenkins/Jenkinsfile`.
2. Run the job. Terraform installs Docker on the new EC2 instance.
3. On a new instance, install AWS CLI and kubectl and give it access to ECR and EKS. Then run the job again.

**Check the deployment** (from a machine with cluster access)

```bash
kubectl get deployments,pods,services,pvc
kubectl port-forward svc/user-service 8001:8000
curl http://localhost:8001/health   # run in a second terminal
```

When you finish, run `terraform destroy` with the same state file, and delete the EKS cluster, ECR repositories and any remaining EBS volumes separately.

## Design choices

- **One replica with the `Recreate` strategy:** each SQLite file sits on a `ReadWriteOnce` volume, so the old pod is stopped before the new one starts.
- **`WaitForFirstConsumer`:** the EBS volume is created in the same availability zone as the pod that uses it.
- **Readiness and liveness probes:** traffic goes only to ready pods, and unresponsive containers are restarted.

## Limitations and next steps

- Store Terraform state in a remote backend.
- Provision EKS, ECR and IAM with Terraform.
- Add unit tests and monitoring.
- Replace SQLite with a shared database server before running more than one replica.

## Author

Kush Arora ([@kush1306](https://github.com/kush1306))

## What I learned

- A pipeline can pass even when a middle step is wrong. Applying manifests with `latest` and fixing the tag afterwards was one such case.
- A volume that only one node can mount affects the rollout strategy, which is why the services use `Recreate`.
- Secrets should not rely on default values in public code, so `SECRET_KEY` now comes from a Kubernetes Secret.
- Services in Kubernetes can all listen on port 8000, because each pod has its own IP.
