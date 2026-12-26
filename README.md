# my-app: CI/CD pipeline (Build > Test > Scan > Docker > Deploy > Monitor)

Push to main: pytest, SonarQube scan, Docker build, push to ECR, rolling deploy to EKS.
Region: ap-south-1. Run all commands from the project folder (Linux, macOS or WSL).

**Cost warning:** EKS, the EC2 nodes, NAT gateway and load balancer are billed per hour.
Do step 9 when you finish.

## 1. Install tools
Git, Docker, Python 3.12, AWS CLI v2, kubectl, eksctl, Helm.

    git --version; docker --version; python3 --version
    aws --version; kubectl version --client; eksctl version; helm version

## 2. Run locally
    python3 -m venv .venv && source .venv/bin/activate
    pip install -r requirements-dev.txt
    pytest
    ./scripts/docker-build.sh
    docker run -d --name my-app -p 5000:5000 my-app:local
    curl http://localhost:5000/health
    docker rm -f my-app

## 3. Connect to AWS
Create an IAM user with an access key (learning setup; it needs rights for EKS, ECR,
EC2, CloudFormation and IAM). Use the SAME user here and in GitHub secrets, because
the cluster creator gets cluster admin access.

    aws configure          # region: ap-south-1
    aws sts get-caller-identity

## 4. Create ECR and EKS (about 15-20 minutes)
    aws ecr create-repository --repository-name my-app --region ap-south-1 \
      --image-scanning-configuration scanOnPush=true
    eksctl create cluster -f infra/cluster.yaml
    kubectl get nodes

## 5. SonarCloud (optional)
Create a project at sonarcloud.io, turn off Automatic Analysis, copy the project key and
organization into `sonar-project.properties`, and create a token.

## 6. Push to GitHub
Create an empty repo named `my-app`. In Settings > Secrets and variables > Actions add:
`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and optionally `SONAR_TOKEN`.

    git init -b main
    git add .
    git update-index --chmod=+x scripts/docker-build.sh scripts/deploy.sh
    git commit -m "Initial CI/CD project"
    git remote add origin https://github.com/YOUR_USERNAME/my-app.git
    git push -u origin main

## 7. Verify (after the Actions run is green)
    kubectl get pods
    kubectl get svc my-app-svc        # copy EXTERNAL-IP
    curl http://EXTERNAL-IP/          # DNS can take a few minutes
    kubectl logs deployment/my-app

Rollback:

    kubectl rollout history deployment/my-app
    kubectl rollout undo deployment/my-app

## 8. Monitoring
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
    helm repo update
    helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
    kubectl apply -f monitoring/
    kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
    kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80

Open http://localhost:3000 (user `admin`). In Explore, query `flask_http_request_total`.
Alerts appear under Alerting. Notifications need an Alertmanager receiver.

## 9. Delete everything
    kubectl delete svc my-app-svc
    eksctl delete cluster -f infra/cluster.yaml
    aws ecr delete-repository --repository-name my-app --region ap-south-1 --force

Then check the AWS console for leftover load balancers or volumes, and delete the access key.

## Common errors
| Error | Fix |
|---|---|
| `ImagePullBackOff` | `kubectl describe pod <name>`; check the image exists in ECR |
| `You must be logged in to the server` | GitHub uses a different IAM user; add an EKS access entry for it |
| `Pending` pods | `kubectl describe pod <name>`; not enough node capacity |
| Sonar step fails | Check project key, organization, token; Automatic Analysis must be off |
