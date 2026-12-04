# GitOps deployment with Argo CD

This repository keeps the Student Directory Helm chart at `helm/student-directory`. Argo CD watches the `main` branch and reconciles that chart into the existing `student-directory` namespace. GitHub Actions continues to build and publish the frontend/backend images to ECR; after both builds succeed, it commits the new full commit SHA into `helm/student-directory/values.yaml`. That values-file-only commit does not start another image build.

Argo CD and its UI are private to the cluster. No additional ALB is created. The app's existing Ingress remains responsible for the public ALB. The runtime Kubernetes Secret `student-directory-runtime` stays outside Git.

## One-time bootstrap

Use a kubectl context with cluster administrator access. The current GitHub Actions deploy role is namespace-scoped and is not sufficient to install Argo CD's cluster-scoped CRDs/RBAC. Do not broaden that role just to bootstrap Argo CD.

From the repository root, install the pinned Argo CD Helm chart and apply the project/application declarations:

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm upgrade --install argocd argo/argo-cd \
  --version 10.20.4 \
  --namespace argocd \
  --create-namespace \
  --values gitops/argocd/values.yaml \
  --wait \
  --timeout 10m

kubectl apply -f gitops/argocd/project.yaml
kubectl apply -f gitops/argocd/application.yaml
```

The chart is pinned to version `10.20.4` (Argo CD `3.6.4`). Review current upstream release notes before upgrading it. This single-replica setup is for development, not high availability.

Argo CD is self-managed, so it does not add the separate EKS Capability charge. Its pods consume worker CPU and memory, however; check node capacity before installing. If the nodes are already full, the new pods can remain Pending or pressure the app. This configuration adds no public load balancer.

The Application auto-syncs and self-heals but leaves pruning disabled. This reduces the chance that a manifest removal unexpectedly deletes resources such as the public Ingress/ALB. Before bootstrap, review the chart and its image tag in Git; creating the Application can immediately reconcile that desired state and restart workloads. After bootstrap, monitor the Application health and app rollout. Do not run `helm upgrade` or `helm uninstall` for the application release after Argo CD takes ownership; use Git changes and Argo CD instead. The old Helm release record can remain in Helm history.

## Open the Argo CD UI privately

```bash
kubectl port-forward -n argocd service/argocd-server 8081:443
```

Browse to `https://localhost:8081` and accept the local certificate warning for this port-forwarded session. The initial admin password is stored in the `argocd-initial-admin-secret` Kubernetes Secret. Retrieve it locally, sign in as `admin`, and change it. Never put it in GitHub, this repository, or chat. Do not create a public LoadBalancer service for the Argo CD UI.

Check the application with:

```bash
kubectl get applications -n argocd
kubectl describe application student-directory -n argocd
```

## GitHub Actions flow

- The `publish` matrix builds and pushes both images under the source commit SHA.
- `update-image-tag` runs only after both image pushes succeed on `main` and commits that SHA to the Helm values file.
- Argo CD detects the Git commit and syncs the updated chart.
- The old GitHub Actions Helm deployment job is removed to prevent competing reconcilers.

The bot commit requires the workflow's `contents: write` permission. If repository rules prevent GitHub Actions from pushing directly to `main`, configure an allowed GitHub App or pull-request-based write-back flow instead of adding AWS access keys.

## Existing deployment and teardown

The live app was initially installed with Helm. Review the Argo CD diff before its first sync and preserve the existing runtime Secret. Once Argo CD manages the app, avoid manual Helm upgrades. To stop Argo CD from reconciling the app, remove the Application resource; deleting the Application does not delete app resources while pruning remains disabled. The ALB is removed only when its Ingress is deliberately deleted and the AWS Load Balancer Controller reconciles that deletion.
