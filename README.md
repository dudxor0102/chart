## 1. Helm

- Helm 저장소 불러오기

```bash
helm repo add <alias> <url>  # 저장소 주소를 별칭으로 등록

helm repo update  # 저장소에서 차트 목록을 받아옴
```

> `<alias>/<chart-name>` 형식으로 사용
> ```
> helm repo add argo https://argoproj.github.io/argo-helm
> 
> helm upgrade --install argocd argocd/argo-cd -n argocd --create-namespace
> ```

- Helm 삭제

```bash
helm repo remove <alias>
```

- Helm 목록 확인

```bash
helm search repo argocd  # 저장소 내 차트 목록 확인

helm search repo argocd/argo-cd  # 저장소 내 특정 차트 버전 확인 
```

- Helm 차트 설치 및 릴리즈

```bash
helm upgrade --install <release> <alias>/<chart-name> --version <version> -n <namespace> --create-namespace -f <path:values.yaml>  # 차트를 렌더링하여 실제로 리소스를 생성
```

- Helm `values` 확인

```bash
helm show values <alias>/<chart-name>

helm get values argocd -n argocd -o yaml  # 사용한 values 값을 yaml 형식으로 출력
```

- Helm 차트 로컬 설치

```bash
docker pull <alias>/<chart-name> --untar
```

## 2. Kubernetes Synchronize

- kube native

```bash
APP=minio   # 대상 앱 이름

# 1) 캐시를 무시하고 Git과 Helm 차트를 다시 읽게 함 (hard refresh)
kubectl annotate application $APP -n argocd argocd.argoproj.io/refresh=hard --overwrite

# 2) sync 실행
kubectl patch application $APP -n argocd --type merge \
  -p '{"operation":{"initiatedBy":{"username":"admin"},"sync":{}}}'

# 3) 결과 확인
kubectl get application $APP -n argocd \
  -o jsonpath='{.status.sync.status}{" / "}{.status.health.status}{"\n"}{.status.operationState.message}{"\n"}'
```

- argocd cli

```bash
APP=minio

argocd app get $APP --hard-refresh

argocd app sync $APP
```

## 3. Node 설정

```bash
# 추가
kubectl label node <node> node-role.kubernetes.io/gpu=

# 삭제
kubectl label node <node> node-role.kubernetes.io/gpu-

kubectl get nodes
```

