# ArgoCD 설치 가이드

## 1. ArgoCD Helm 설치

```bash
helm repo add argocd https://argoproj.github.io/argo-helm

helm upgrade --install argocd argocd/argo-cd -n argocd --create-namespace
```

## 2. `init.yaml` 실행

```bash
kubectl apply -f init.yaml
```

## 3. Port Forward

```bash
kubectl port-forward service/argocd-server -n argocd 8088:443 > /dev/null &

ssh -N -L 8088:10.43.61.90:80 aws
```

## 4. 초기 비밀번호 확인

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```