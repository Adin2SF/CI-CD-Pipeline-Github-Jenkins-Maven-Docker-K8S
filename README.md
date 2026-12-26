# CI/CD Pipeline using Jenkins, Maven, Docker & Amazon EKS

A Java web application packaged as a WAR file and deployed to Kubernetes on Amazon EKS using a Jenkins CI/CD Pipeline.

This project demonstrates automated application building, Docker image creation, image publishing and Kubernetes deployment using AWS cloud infrastructure.

## Architecture Diagram

![CI/CD Architecture](representationaldiagram.png)

## CI/CD Pipeline Workflow

The Jenkins pipeline automates the following five stages:

1. **Clone Repo** – Jenkins retrieves the application source code from GitHub.
2. **Maven Build** – Maven compiles the application and packages it as `application/target/maven-web-app.war`.
3. **Docker Image** – Docker builds a container image containing the application and Tomcat.
4. **Image Push** – Jenkins authenticates with Docker Hub using Jenkins Credentials and pushes the Docker image.
5. **Kubernetes Deployment** – Jenkins applies the Kubernetes Deployment and Service manifests to the Amazon EKS cluster.

## Technologies Used

- **Cloud:** AWS EC2, Amazon EKS, IAM
- **CI/CD:** Jenkins
- **Build Tool:** Maven
- **Version Control:** Git, GitHub
- **Containerization:** Docker, Docker Hub
- **Container Orchestration:** Kubernetes
- **Command-Line Tools:** AWS CLI, kubectl, eksctl
- **Application Server:** Apache Tomcat

---

## Infrastructure Setup and Configuration

This section describes the infrastructure and tool configuration required to implement the CI/CD pipeline.

### 1. Create EKS Management Host

Launch an Ubuntu EC2 instance (`t2.micro`) to manage the Amazon EKS cluster.

Install the required tools.

**Install kubectl**

Install a kubectl version compatible with your EKS cluster. The following is the version-pinned command from the original setup notes:

```bash
curl -o kubectl https://amazon-eks.s3.us-west-2.amazonaws.com/1.19.6/2021-01-05/bin/linux/amd64/kubectl
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin
kubectl version --client
```

**Install AWS CLI**

```bash
sudo apt update
sudo apt install unzip -y

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

aws --version
```

**Install eksctl**

```bash
curl --silent --location "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```

### 2. Configure IAM Role

Create an IAM role with the EC2 use case and attach it to:

- EKS Management Host
- Jenkins Server

The IAM role provides the AWS permissions required to manage EKS resources.

**Security consideration:** Use least-privilege IAM permissions instead of granting `AdministratorAccess`. Configure the required EKS cluster access permissions separately.

### 3. Create Amazon EKS Cluster

Create the Kubernetes cluster using `eksctl`.

```bash
eksctl create cluster \
  --name ashokit-cluster \
  --region ap-south-1 \
  --node-type t2.medium \
  --zones ap-south-1a,ap-south-1b
```

Verify the cluster nodes:

```bash
kubectl get nodes
```

Cluster creation may take several minutes.

### 4. Set Up Jenkins Server

Launch an Ubuntu EC2 instance (`t2.medium`) for Jenkins.

Allow access to Jenkins through port `8080` in the EC2 security group. Restrict access to trusted IP addresses.

**Install Java 17**

```bash
sudo apt update
sudo apt install fontconfig openjdk-17-jre -y
java -version
```

**Install Jenkins**

```bash
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt-get update
sudo apt-get install jenkins -y
```

**Start and enable Jenkins**

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

Retrieve the initial administrator password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Open Jenkins in a browser:

```text
http://<JENKINS-PUBLIC-IP>:8080
```

Complete the initial setup, create the administrator account and install the required plugins.

### 5. Configure Maven in Jenkins

Navigate to:

`Manage Jenkins → Tools → Maven Installations → Add Maven`

Configure the Maven installation with the name:

`Maven-3.9.9`

This allows Jenkins pipelines to use the configured Maven installation.

### 6. Install and Configure Docker

Install Docker on the Jenkins server:

```bash
curl -fsSL https://get.docker.com | sudo sh
```

Allow the Jenkins service account to access Docker:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

Verify Docker:

```bash
sudo docker version
```

**Security note:** Membership in the Docker group provides highly privileged access to the host.

### 7. Install AWS CLI on Jenkins Server

Install AWS CLI so Jenkins can communicate with AWS services.

```bash
sudo apt install unzip -y

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

aws --version
```

Configure Jenkins with an appropriate IAM role for AWS access.

### 8. Install kubectl on Jenkins Server

Install a kubectl version compatible with the EKS cluster.

Verify the installation:

```bash
kubectl version --client
```

### 9. Configure Jenkins Access to EKS

Configure AWS credentials and EKS access for the Jenkins service account.

Generate the cluster configuration using AWS CLI:

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name <your-eks-cluster-name>
```

Ensure that the Jenkins service account has the required EKS cluster permissions.

Verify connectivity:

```bash
kubectl get nodes
```

**Note:** Prefer an IAM role and properly configured EKS access permissions. Avoid copying a personal user's kubeconfig file into Jenkins.

### 10. Configure Jenkins CI/CD Pipeline

Create a Jenkins Pipeline job and connect it to the GitHub repository.

Configure the pipeline to execute the following stages:

| Stage | Description |
|---|---|
| Clone Repo | Retrieve application source code from GitHub |
| Maven Build | Compile the application and generate the WAR artifact |
| Docker Image | Build a Docker image containing the application |
| Image Push | Push the Docker image to Docker Hub |
| Kubernetes Deployment | Deploy the application to Amazon EKS |

The Jenkins pipeline automates the application build, containerization, image publishing and Kubernetes deployment process.

### 11. Access the Deployed Application

Once the Kubernetes deployment and LoadBalancer service are available, retrieve the service endpoint:

```bash
kubectl get svc
```

Open the LoadBalancer endpoint in a browser:

```text
http://<LOADBALANCER-ENDPOINT>/<CONTEXT-PATH>
```

The application should now be accessible through the Kubernetes LoadBalancer service.

---

## Project Execution Screenshots

### 1. Jenkins Pipeline – Console Output

The Jenkins console output provides execution logs for the pipeline stages and helps track the build process.

![Jenkins Console Output](jenkinsbuild.png)

### 2. Jenkins Pipeline – Stage View

Add your successful Jenkins Stage View screenshot here to demonstrate the execution status of all five pipeline stages.

### 3. Docker Hub Image

Add a screenshot showing the Docker image and its published tags in Docker Hub.

### 4. Kubernetes Deployment

Add terminal output showing the EKS nodes, deployments and running pods.

### 5. Application Running

Add a browser screenshot showing the deployed application accessed through the LoadBalancer endpoint.

---

## Cleanup and AWS Cost Management

After completing the exercise, remove the Kubernetes application resources:

```bash
kubectl delete -f kubernetes/
```

Delete the EKS cluster:

```bash
eksctl delete cluster \
  --name ashokit-cluster \
  --region ap-south-1
```

Terminate the EC2 instances if they are no longer required.

Also check for remaining AWS resources such as:

- Load Balancers
- NAT Gateways
- EBS Volumes
- Network Interfaces
- Security Groups

This helps prevent unnecessary AWS charges.

## Important Implementation Notes

- The original kubectl installation command uses an older version. Select a version compatible with your EKS cluster.
- Use least-privilege IAM permissions rather than unrestricted administrator access.
- Configure Docker Hub credentials securely through Jenkins Credentials.
- Ensure Jenkins has the required AWS and Kubernetes permissions before running the deployment stage.
- Never commit AWS access keys, passwords, tokens or other sensitive credentials to GitHub.
