# CI/CD Pipeline using Jenkins, Maven, Docker & Amazon EKS

A small Java web application packaged as a WAR file and deployed to Kubernetes on Amazon EKS using a Jenkins Declarative Pipeline.

> **Project provenance:** This is a reconstructed portfolio version based on the implementation notes supplied by the author. The sample web application and repository files were recreated for documentation. The original lab was practised using the Ashok IT learning material referenced below. This reconstructed version has not been freshly deployed end-to-end.

## Project workflow

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[Jenkins Pipeline]
    C --> D[Maven Build]
    D --> E[Docker Image Build]
    E --> F[Docker Hub Push]
    F --> G[Amazon EKS]
    G --> H[Kubernetes Deployment]
    H --> I[Pods running Tomcat]
    I --> J[Kubernetes LoadBalancer Service]
    J --> K[Application Endpoint]
```

## CI/CD pipeline stages

1. **Clone Repo** – Jenkins checks out the source from GitHub.
2. **Maven Build** – Maven packages the application as `application/target/maven-web-app.war`.
3. **Docker Image** – Docker builds an image containing the WAR and Tomcat.
4. **Image Push** – Jenkins authenticates to Docker Hub using Jenkins Credentials and pushes the image.
5. **k8s deployment** – Jenkins applies the Kubernetes Deployment and Service manifests to the configured EKS cluster.

## Repository structure

```text
.
├── application/
│   ├── pom.xml
│   └── src/main/webapp/
│       ├── index.jsp
│       └── WEB-INF/web.xml
├── jenkins/
│   └── Jenkinsfile
├── docker/
│   └── Dockerfile
├── kubernetes/
│   ├── deployment.yaml
│   └── service.yaml
├── docs/
│   ├── architecture.md
│   ├── aws-eks-setup.md
│   ├── jenkins-setup.md
│   └── troubleshooting.md
├── .gitignore
└── README.md
```

## Technologies

Git, GitHub, Maven, Jenkins, Docker, Docker Hub, Kubernetes, Amazon EKS, AWS EC2, IAM, AWS CLI, `kubectl` and `eksctl`.

## Configure before running

### Jenkins Maven tool
Configure Maven under **Manage Jenkins → Tools** with the exact installation name `Maven-3.9.9`.

### Docker Hub
Edit `DOCKERHUB_REPOSITORY` in `jenkins/Jenkinsfile` to your Docker Hub repository, for example `your-id/mavenwebapp`.

Create a Jenkins **Username with password** credential:
- ID: `dockerhub-credentials`
- Username: your Docker Hub username
- Password: a Docker Hub access token

### Jenkins pipeline job
Create a Pipeline job connected to this GitHub repository. Set Script Path to `jenkins/Jenkinsfile`. The pipeline uses `checkout scm`, so Jenkins must be configured to check out this repository from source control.

### EKS access
The Jenkins host needs AWS CLI, compatible `kubectl`, an attached IAM role, and EKS/Kubernetes permissions to deploy to the cluster. Do not commit kubeconfig files, AWS keys, Docker tokens or other secrets. Avoid broad `AdministratorAccess`; use scoped permissions and EKS access/RBAC.

## Build locally

From the repository root:

```bash
mvn -f application/pom.xml clean package
docker build -f docker/Dockerfile -t maven-web-app:local .
docker run --rm -p 8080:8080 maven-web-app:local
```

Open `http://localhost:8080/`.

## Verify Kubernetes deployment

```bash
kubectl get nodes
kubectl get deployments
kubectl get pods
kubectl get services
kubectl rollout status deployment/maven-web-app
```

The Service uses `type: LoadBalancer`. Its external endpoint depends on the load-balancer integration and network configuration in the EKS cluster.

## Cleanup and AWS costs

Delete the application resources with `kubectl delete -f kubernetes/`, then delete the EKS cluster and any EC2/networking resources created for the exercise. Check for leftover load balancers, NAT gateways, EBS volumes and network interfaces. AWS resources can continue to incur charges.

## Learning reference

The implementation was practised using [Ashok IT – DevOps Documents](https://github.com/ashokitschool/DevOps-Documents). This repository is a separately organised reconstruction with a newly created sample application.
