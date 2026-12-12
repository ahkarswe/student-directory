# Deploy Student Directory to EKS with Helm

This chart deploys the frontend and backend images plus an internal Nginx gateway that routes `/api` and `/uploads` to the API. It also creates an internet-facing ALB Ingress that routes HTTP traffic to the gateway.

## Install from the chart repository

```bash
helm repo add student-directory https://ahkarswe.github.io/student-directory
helm repo update
helm upgrade --install student-directory student-directory/student-directory \
  --namespace student-directory --create-namespace
```

Before installing, create the `student-directory-runtime` Secret in the namespace with the required database and application credentials. See the setup steps below. Chart releases are published from the `main` branch to GitHub Pages; Artifact Hub can index the same repository URL.

## Prerequisites

- AWS profile `second-account` points to account `708495056044`.
- `kubectl` is configured for `student-directory-eks` in `ap-southeast-1` and both nodes show `Ready`.
- Helm 3 is installed.
- The one-time `student-directory` namespace and `student-directory-runtime` Kubernetes Secret exist.
- Amazon DocumentDB is available, and the runtime Secret contains its TLS-enabled connection URI plus the application admin credentials and JWT secret.
- The GitHub Actions workflow has the AWS deploy role configured in Terraform and the EKS API endpoint is enabled.

The EKS node role already has ECR read access. The application images are in the same AWS account as the cluster, so the nodes can pull them without cross-account repository policies.

## 1. Check the cluster

```bash
aws eks update-kubeconfig --name student-directory-eks --region ap-southeast-1 --profile second-account
kubectl get nodes -o wide
helm version --short
```

## 2. Create the namespace and runtime secret

Copy the example file, replace the MongoDB URI and credentials, and protect the local file:

```bash
cp .env.k8s.example .env.k8s
chmod 600 .env.k8s
```

Create the namespace, then create/update the Kubernetes Secret from the local file. The file is ignored by Git; do not put real credentials in Helm values or commit them.

```bash
kubectl create namespace student-directory --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret generic student-directory-runtime \
  --namespace student-directory \
  --from-env-file=.env.k8s \
  --dry-run=client -o yaml | kubectl apply -f -
```

The file must define `MONGO_URI`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`, and `JWT_SECRET`. For the current DocumentDB cluster, use a `mongodb://` URI with `tls=true`, `tlsCAFile=/etc/ssl/certs/global-bundle.pem`, `replicaSet=rs0`, and `retryWrites=false`. Encode special characters in the DocumentDB password before placing it in the URI. Use a unique strong application password and random JWT secret. Do not share or commit `.env.k8s`.

## 3. Review and install the chart manually

From the repository root, render the Kubernetes resources before installation:

```bash
helm template student-directory ./helm/student-directory \
  --namespace student-directory
```

Install the release:

```bash
helm upgrade --install student-directory ./helm/student-directory \
  --namespace student-directory \
  --wait --timeout 5m
```

The chart pins both images to the GitHub commit SHA currently in `values.yaml`. To deploy another successful CI build, pass that build's full commit SHA:

```bash
helm upgrade --install student-directory ./helm/student-directory \
  --namespace student-directory \
  --set-string image.tag=FULL_COMMIT_SHA \
  --wait --timeout 5m
```

## GitHub Actions deployment

After the namespace and runtime Secret have been created once, set the GitHub repository variable `EKS_DEPLOY_ENABLED` to `true`. Pushes to `main` then build and push both images to ECR. When both builds succeed, the workflow assumes `StudentDirectoryGitHubEKSDeploy`, temporarily adds that GitHub runner's IPv4 `/32` to the existing EKS public API allowlist, deploys the chart with the commit SHA, then removes the temporary CIDR. The Terraform-managed EKS access entry grants Helm administrator permissions only inside the `student-directory` namespace. If the job is cancelled or fails before cleanup, check `publicAccessCidrs` and remove any stale runner `/32`.

The workflow checks for the namespace and Secret and fails with a clear message if either is missing; it does not print Secret values. It does not expose the EKS endpoint to all IP addresses.

## 4. Check rollout and open the app

```bash
kubectl get pods,services -n student-directory
kubectl rollout status deployment/student-directory-frontend -n student-directory
kubectl rollout status deployment/student-directory-backend -n student-directory
kubectl rollout status deployment/student-directory-gateway -n student-directory
kubectl port-forward -n student-directory service/student-directory 8080:80
```

With port-forward running, open `http://localhost:8080`. The frontend and API share this origin, and Nginx routes API and uploaded-file requests to the backend.

## Data and public access notes

- `MONGO_URI` points to an existing database; install or provision MongoDB and migrate data before deploying if the app currently uses local Docker Compose MongoDB.
- Uploaded images use ephemeral pod storage by default. A backend pod restart can lose them. For durable uploads, install/configure the EBS CSI driver and enable `backend.uploads.persistence` with a suitable StorageClass. Keep one backend replica with the default ReadWriteOnce volume.
- The ALB currently serves plain HTTP on port 80 using its AWS DNS name. Add a domain and ACM certificate before using it for production HTTPS. The internet-facing ALB incurs hourly and LCU charges while it exists.

## Troubleshooting and cleanup

```bash
kubectl describe pods -n student-directory
kubectl logs -n student-directory deployment/student-directory-backend
kubectl logs -n student-directory deployment/student-directory-frontend
kubectl logs -n student-directory deployment/student-directory-gateway
helm history student-directory -n student-directory
helm rollback student-directory PREVIOUS_REVISION -n student-directory
helm uninstall student-directory -n student-directory
```

If pods show `ImagePullBackOff`, confirm the image tag exists in ECR and that the EKS node role has ECR pull permissions. If the backend restarts, verify the Kubernetes Secret keys and that MongoDB is reachable from the VPC.
