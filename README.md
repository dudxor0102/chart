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
