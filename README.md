
# GitOps Continuous Delivery Pipeline on AWS EKS

## Project Overview

This repository contains the Continuous Delivery part of my end-to-end DevSecOps CI/CD project.

The main purpose of this repository is to manage Kubernetes deployment configuration and automate application deployment on AWS EKS using Jenkins and Argo CD.

The application is built and tested in a separate CI repository.

After the CI pipeline successfully creates a Docker image, it triggers the CD pipeline and passes the new image version.

The CD pipeline updates the Kubernetes deployment file and pushes the updated configuration to this repository.

Argo CD detects the changes and automatically synchronizes the application with the EKS cluster.

## Related Repositories

| Repository | Purpose |
|---|---|
| [Application CI Repository](https://github.com/OM0126/Jenkins-test) | Application code, build, test and security scanning |
| [GitOps CD Repository](https://github.com/OM0126/gitops-Jenkins-test) | Kubernetes deployment configuration and CD pipeline |
| [Docker Hub](https://hub.docker.com/r/om0126/register-app-pipeline) | Application Docker images |

## Technologies Used

- AWS EC2
- AWS IAM
- AWS EKS
- AWS Load Balancer
- Jenkins
- Git and GitHub
- Docker Hub
- Kubernetes
- Argo CD
- AWS CLI
- eksctl
- kubectl

## Repository Structure

```
gitops-Jenkins-test/
|
|-- Jenkinsfile
|-- deployment.yaml
|-- service.yaml
|-- README.md
```

| File | Purpose |
|---|---|
| Jenkinsfile | Contains the CD pipeline configuration |
| deployment.yaml | Defines the application deployment |
| service.yaml | Exposes the application through a Kubernetes Service |
| README.md | Project documentation |

## GitOps Deployment Workflow

```
Jenkins CI Pipeline
        |
        v
Docker Image Published to Docker Hub
        |
        v
Trigger Jenkins CD Pipeline
        |
        v
Update Image Tag in deployment.yaml
        |
        v
Commit and Push Changes to GitHub
        |
        v
Argo CD Detects Changes
        |
        v
Synchronize Kubernetes Configuration
        |
        v
AWS EKS Rolling Update
        |
        v
Application Available to Users
```

## Implementation

### 1. EKS Bootstrap Server Setup

I created a separate Ubuntu EC2 instance as the EKS bootstrap server.

I installed the following tools on this server:

- AWS CLI
- kubectl
- eksctl

These tools allow the bootstrap server to create, access and manage AWS EKS infrastructure.

I configured an IAM role and attached it to the bootstrap server so it could communicate with the required AWS services.

### 2. Creating the EKS Cluster

I created the EKS cluster using eksctl in the AWS Mumbai region.

The cluster contains three EC2 worker nodes.

After creating the cluster, I verified the worker nodes using:

```bash
kubectl get nodes -o wide
```

The worker nodes provide the CPU and memory required to run application pods and supporting Kubernetes workloads.

### 3. Kubernetes Deployment

I created a Kubernetes Deployment to manage the application containers.

The Deployment is configured to maintain two application replicas.

The basic deployment configuration is:

| Configuration | Value |
|---|---|
| Deployment Name | register-app-deployment |
| Container Name | register-app |
| Replicas | 2 |
| Container Port | 8080 |
| CPU Limit | 500m |
| Memory Limit | 256Mi |
| Namespace | default |

The Deployment uses the Docker image published by the CI pipeline.

Example image:

```
om0126/register-app-pipeline:1.0.0-26
```

Whenever the image version changes, Kubernetes performs a rolling update.

The Deployment creates and manages ReplicaSets, and the ReplicaSets maintain the required number of application pods.

### 4. Kubernetes Service

I created a Kubernetes Service to expose the application.

The Service configuration is:

| Configuration | Value |
|---|---|
| Service Name | register-app-service |
| Service Type | LoadBalancer |
| Service Port | 8080 |
| Target Port | 8080 |

The LoadBalancer service provides an external endpoint through AWS.

Users can access the application using the load balancer DNS name.

The Service continues providing a stable endpoint even when application pods are replaced during a deployment.

### 5. Installing Argo CD

I installed Argo CD inside the EKS cluster in a separate namespace.

I created the namespace using:

```bash
kubectl create namespace argocd
```

After installing Argo CD, I verified its resources using:

```bash
kubectl get pods -n argocd
kubectl get svc -n argocd
```

I configured access to the Argo CD dashboard and connected it to the GitOps repository.

### 6. Configuring Argo CD Application

I created an application in Argo CD with the following configuration:

| Configuration | Value |
|---|---|
| Application Name | register-app |
| Project | default |
| Source Repository | gitops-Jenkins-test |
| Branch | main |
| Source Path | Repository root |
| Destination | AWS EKS |
| Namespace | default |
| Sync Policy | Automatic |

Argo CD monitors the GitOps repository and compares the configuration stored in GitHub with the configuration running inside Kubernetes.

When a new deployment configuration is committed, Argo CD detects the change and synchronizes it with the EKS cluster.

## Jenkins Continuous Delivery Pipeline

I created a separate Jenkins pipeline job named `gitops-register-app-cd`.

This pipeline is responsible for updating the application deployment configuration.

I configured a string parameter named `IMAGE_TAG`.

The CI pipeline passes the new application image version to this parameter.

Example:

```
IMAGE_TAG = 1.0.0-26
```

The CD pipeline uses this value to update the Docker image version inside deployment.yaml.

### CD Pipeline Stages

| Stage | Responsibility |
|---|---|
| Cleanup Workspace | Cleans the previous Jenkins workspace |
| Checkout from SCM | Pulls the GitOps repository |
| Update the Deployment Tags | Updates the application image version |
| Push the Changed Deployment File to Git | Commits and pushes the updated manifest |

### Updating the Docker Image

The CD pipeline uses the sed command to update the Docker image reference in deployment.yaml.

```groovy
sed -i 's|image:.*|image: om0126/${APP_NAME}:${IMAGE_TAG}|g' deployment.yaml
```

The `APP_NAME` variable contains the Docker image repository name, while `IMAGE_TAG` contains the version passed by the CI pipeline.

This command is used with the current single-container deployment file.

For example, the previous image may be:

```yaml
image: om0126/register-app-pipeline:1.0.0-25
```

After a new CI build, the updated image becomes:

```yaml
image: om0126/register-app-pipeline:1.0.0-26
```

Jenkins commits and pushes the updated deployment file to this repository.

### Connecting CI and CD

I configured the CD job to accept remote build requests from the CI pipeline.

I generated a Jenkins API token and stored it in Jenkins credentials.

After the CI pipeline completes its build, test and scan stages, it triggers the CD pipeline with the newly generated image version.

This connects both pipelines and automates the deployment process.

## How Argo CD Handles Deployment

After Jenkins pushes the updated Kubernetes manifest to GitHub, Argo CD detects the new Git commit.

Argo CD compares the desired application configuration in GitHub with the current configuration in Kubernetes.

If the configuration is different, Argo CD synchronizes the changes.

Kubernetes then creates a new ReplicaSet for the updated application image and performs a rolling update.

Once the new application pods are ready, the old application pods are gradually removed.

The previous ReplicaSets are retained as part of the deployment history.

## Why I Used GitOps

I used GitOps to separate application building from application deployment.

Jenkins is responsible for building and publishing the application image and updating the deployment configuration.

Argo CD is responsible for synchronizing the configuration from GitHub to Kubernetes.

This approach provides:

- A separate repository for deployment configuration.
- Version control for infrastructure and application manifests.
- Automatic deployment synchronization.
- Clear application deployment history.
- Easier version tracking and rollback.
- Reduced manual changes inside Kubernetes.

GitHub acts as the source of truth for the application deployment.

## Deployment Result

After completing and testing the pipeline, the application was successfully deployed on AWS EKS.

<img width="1910" height="838" alt="Screenshot from 2026-12-23 12-36-27" src="https://github.com/user-attachments/assets/4bb57e02-b710-4a87-8630-137a98c73be7" />


The Argo CD dashboard showed:

| Component | Status |
|---|---|
| Application Health | Healthy |
| Sync Status | Synced |
| Last Synchronization | Sync OK |
| Worker Nodes | 3 Ready |
| Application Pods | 2 Running |
| Automatic Synchronization | Enabled |

The two application pods were running on different EKS worker nodes.

## Kubernetes Verification Commands

I used the following commands to verify the deployed application.

### Check Worker Nodes

```bash
kubectl get nodes -o wide
```

### Check Application Pods

```bash
kubectl get pods -o wide
```

### Check Deployments

```bash
kubectl get deployments
```

### Check ReplicaSets

```bash
kubectl get rs
```

### Check Services

```bash
kubectl get svc
```

### Check Deployment History

```bash
kubectl rollout history deployment/register-app-deployment
```

### Check Rollout Status

```bash
kubectl rollout status deployment/register-app-deployment
```

### Check All Namespaces

```bash
kubectl get pods -A -o wide
```

## Troubleshooting and Challenges

### 1. Deployment Tag Update Failure

The CD pipeline initially failed because of an incorrect sed command.

The slash inside the Docker image name conflicted with the sed delimiter.

I corrected the command by using a different delimiter and updating the complete image reference.

### 2. GitHub Push Permission Issue

The pipeline successfully updated and committed the deployment file locally but failed while pushing it to GitHub.

The error was:

```
HTTP 403 - Permission denied
```

I checked the GitHub credentials configured in Jenkins and corrected the repository access issue.

### 3. ImagePullBackOff

During one of the deployments, Kubernetes created a new application pod, but the pod failed to start.

I checked the pod status using:

```bash
kubectl get pods
```

The pod was showing:

```
ImagePullBackOff
```

I investigated the issue using:

```bash
kubectl describe pod <pod-name>
```

I also checked the image configured in the Deployment:

```bash
kubectl get deployment register-app-deployment -o=jsonpath='{.spec.template.spec.containers[*].image}'
```

I found that the deployment contained only the image version:

```yaml
image: 1.0.0-23
```

Instead of the complete Docker image name:

```yaml
image: om0126/register-app-pipeline:1.0.0-23
```

I corrected the CD pipeline, updated the manifest through GitHub and allowed Argo CD to synchronize the changes.

After the correction, the application pods started successfully.

This issue helped me understand how to read Kubernetes events, identify deployment problems and resolve them without making unnecessary manual changes to the cluster.

## What I Learned

Through this project, I learned:

- How to create and manage AWS EKS infrastructure.
- How Kubernetes worker nodes and application pods work.
- How Deployments manage ReplicaSets and application updates.
- How Kubernetes Services expose applications.
- How to configure Argo CD.
- How GitOps manages the desired state of an application.
- How to connect Jenkins CI and CD pipelines.
- How to automate Docker image version updates.
- How to troubleshoot Kubernetes deployment failures.
- How to investigate ImagePullBackOff using terminal commands.

## Future Improvements

- Implement Horizontal Pod Autoscaling.
- Perform application load testing.
- Configure Slack deployment notifications.
- Implement centralized monitoring and alerting.
- Practice node failure recovery.
- Improve deployment rollback and security configurations.

## Conclusion

This project helped me understand how Continuous Delivery works using Jenkins, Kubernetes and Argo CD.

I successfully automated the process of updating the application image version, synchronizing the Kubernetes configuration and deploying the application on AWS EKS.

The project also gave me practical experience in troubleshooting deployment failures and understanding how GitOps-based infrastructure works.


