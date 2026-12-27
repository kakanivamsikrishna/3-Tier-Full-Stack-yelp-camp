# Yelp Camp Web Application

This web application allows users to add, view, access, and rate campgrounds by location. It is based on "The Web Developer Bootcamp" by Colt Steele, but includes several modifications and bug fixes. The application leverages a variety of technologies and packages, such as:

- **Node.js with Express**: Used for the web server.
- **Bootstrap**: For front-end design.
- **Mapbox**: Provides a fancy cluster map.
- **MongoDB Atlas**: Serves as the database.
- **Passport package with local strategy**: For authentication and authorization.
- **Cloudinary**: Used for cloud-based image storage.
- **Helmet**: Enhances application security.
- ...

**Repository:** https://github.com/kakanivamsikrishna/3-Tier-Full-Stack-yelp-camp.git

---

## 1. Prerequisites

- Git and Node.js (tested locally with Node 26; the Docker image uses Node 22)
- Accounts on [Mapbox](https://console.mapbox.com/), [MongoDB Atlas](https://cloud.mongodb.com/) and [Cloudinary](https://cloudinary.com/)

## 2. Set Up the Accounts

1. **Mapbox:** copy the access token from your account dashboard.
2. **MongoDB Atlas:** create a free cluster, add a database user under **Database Access**, and allow your IP under **Network Access**.
3. **Cloudinary:** note the cloud name, API key and API secret. Cloudinary stores the uploaded images.

## 3. Configure the `.env` File

Create a `.env` file in the same folder as `app.js`:

```sh
CLOUDINARY_CLOUD_NAME=[Your Cloudinary Cloud Name]
CLOUDINARY_KEY=[Your Cloudinary Key]
CLOUDINARY_SECRET=[Your Cloudinary Secret]
MAPBOX_TOKEN=[Your Mapbox Token]
DB_URL=[Your MongoDB Atlas Connection URL]
SECRET=[Your Chosen Secret Key]
```

- Do not wrap values in quotes.
- Special characters in the database password must be URL-encoded (`@` becomes `%40`).
- **Never commit `.env` to Git.** Add `.env` and `node_modules/` to `.gitignore`, and also to `.dockerignore`.

## 4. Run Locally

```sh
git clone https://github.com/kakanivamsikrishna/3-Tier-Full-Stack-yelp-camp.git
cd 3-Tier-Full-Stack-yelp-camp
npm install
npm start
```

Open http://localhost:3000.

### Common Errors

| Error | Fix |
|---|---|
| `Cannot create a client without an access token` | Set `MAPBOX_TOKEN` in `.env` |
| `connect ECONNREFUSED` | Set `DB_URL` in `.env` |
| `MongoParseError: URI malformed` | Check the connection string. On new Node versions, use `mongoose@6` and `connect-mongo@4` |
| `Cannot populate path popupText` | Remove `.populate('popupText')` in `controllers/campgrounds.js` |

## 5. Run with Docker Compose

`docker-compose.yml` needs `env_file` so that the container receives your values:

```yaml
services:
  nodejs:
    build: .
    ports:
      - "3000:3000"
    env_file: .env
```

```sh
docker compose up -d --build
```

## 6. CI/CD with Jenkins

### Servers

| Server | Purpose | Inbound ports |
|---|---|---|
| Jenkins (`m7i-flex.large`) | Jenkins controller | 22, 8080 |
| Dev-server (agent label `dev`) | Builds and runs the app, hosts SonarQube | 22, 3000, 9000 |

Limit the source IPs where possible. SonarQube must be able to reach Jenkins on port 8080.

### Setup

1. Install Java 21 and Jenkins on the Jenkins server.
2. Add Dev-server as an agent with the label `dev`. It needs Java 21 and Git.
3. On Dev-server, install Docker, the Compose and Buildx plugins, and `libatomic` (needed by Node). Add the agent user to the `docker` group.
4. Start SonarQube on Dev-server: `docker run -d --name sonar -p 9000:9000 sonarqube:latest`
5. Install the Jenkins plugins **NodeJS**, **SonarQube Scanner** and **Docker Pipeline**.
6. Under **Tools**, add NodeJS as `mynode` and SonarQube Scanner as `SonarScanner`.
7. Create a SonarQube token, save it in Jenkins as secret text `sonar-token`, and add the server under **System** with the name `mysonar`.
8. In SonarQube, add a webhook: `http://<jenkins-ip>:8080/sonarqube-webhook/`. Without it, the quality gate stage waits indefinitely.
9. Add these secret text credentials: `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_KEY`, `CLOUDINARY_SECRET`, `MAPBOX_TOKEN`, `DB_URL`, `SECRET`.
10. In Atlas, allow the public IP of Dev-server.

### Pipeline

The job must be named `Camp-Project`, because Compose uses the folder name to name the image `camp-project-nodejs`.

```groovy
pipeline {
    agent {
        node {
            label "dev"
        }
    }
    tools {
        nodejs "mynode"
    }
    stages {
        stage('CheckOut') {
            steps {
                git branch: 'main', url: 'https://github.com/kakanivamsikrishna/3-Tier-Full-Stack-yelp-camp.git'
            }
        }
        stage("Build") {
            steps {
                sh "npm install"
            }
        }
        stage("CQA") {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv("mysonar") {
                        sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=TestProject"
                    }
                }
            }
        }
        stage("Quality-Check") {
            steps {
                waitForQualityGate abortPipeline: true, credentialsId: 'sonar-token'
            }
        }
        stage("Image-Build") {
            steps {
                sh "docker compose build"
            }
        }
        stage("Deploy") {
            steps {
                withCredentials([
                    string(credentialsId: 'CLOUDINARY_CLOUD_NAME', variable: 'CLOUDINARY_CLOUD_NAME'),
                    string(credentialsId: 'CLOUDINARY_KEY', variable: 'CLOUDINARY_KEY'),
                    string(credentialsId: 'CLOUDINARY_SECRET', variable: 'CLOUDINARY_SECRET'),
                    string(credentialsId: 'MAPBOX_TOKEN', variable: 'MAPBOX_TOKEN'),
                    string(credentialsId: 'DB_URL', variable: 'DB_URL'),
                    string(credentialsId: 'SECRET', variable: 'SECRET')
                ]) {
                    sh "docker rm -f app || true"
                    sh "docker run -d --name app --restart unless-stopped -p 3000:3000 -e CLOUDINARY_CLOUD_NAME -e CLOUDINARY_KEY -e CLOUDINARY_SECRET -e MAPBOX_TOKEN -e DB_URL -e SECRET camp-project-nodejs"
                }
            }
        }
    }
}
```

Open `http://<dev-server-public-ip>:3000`.

## 7. Deploy to EKS with Argo CD

### Create the cluster

Install the AWS CLI, Terraform and kubectl, then run these from your Terraform folder:

```powershell
aws configure
terraform init
terraform plan
terraform apply
aws eks update-kubeconfig --region <region> --name <cluster-name>
kubectl get nodes
```

### Push the image to a registry

EKS cannot use an image that exists only on Dev-server. Push it to Docker Hub or Amazon ECR:

```sh
docker login
docker tag camp-project-nodejs <dockerhub-user>/yelpcamp:v1
docker push <dockerhub-user>/yelpcamp:v1
```

Use this image name in your Deployment manifest.

### Install Argo CD

```powershell
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl patch svc argocd-server -n argocd -p '{\"spec\": {\"type\": \"LoadBalancer\"}}'
kubectl get svc argocd-server -n argocd
```

The escaped quotes are for Windows PowerShell 5.1. In PowerShell 7.3 or later, remove the backslashes.

Get the `admin` password:

```powershell
$encoded = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
$env:ARGO_PWD = [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($encoded))
echo $env:ARGO_PWD
```

Change the password after your first login.

### Deploy the application

1. Keep the Kubernetes manifests in the repository. They define these resources:
   - Secret (`yelp-camp-secrets`), Deployment and Service
   - HorizontalPodAutoscaler and PodDisruptionBudget
   - LimitRange and ResourceQuota
2. **Do not commit real secret values.** Keep only placeholders in Git, or use a tool such as Sealed Secrets or External Secrets Operator.
3. In Argo CD, create an application pointing to the repository and manifest folder.
4. In Atlas, allow the public IP that the cluster uses for outbound traffic (usually the NAT gateway).
5. Wait until the app shows **Healthy** and **Synced**, then open the Service's external address.

![Argo CD showing the application Healthy and Synced](./images/argocd.jpg)

### Clean up

To avoid AWS charges, delete the Argo CD application and any LoadBalancer services, then run `terraform destroy`.

## Application Screenshots
![](./images/home.jpg)
![](./images/campgrounds.jpg)
![](./images/register.jpg)
![](./images/argocd.jpg)
