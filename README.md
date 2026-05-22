# k8s-rbac-and-secrets-management

A repository dedicated to Kubernetes security configurations, demonstrating how to handle sensitive data without hardcoding it.

## Tech Stack
- Kubernetes RBAC
- AWS Secrets Manager
- External Secrets Operator

## Usage
Apply the manifests to your cluster:
```bash
kubectl apply -f rbac/
kubectl apply -f external-secrets/
kubectl apply -f app/
```
