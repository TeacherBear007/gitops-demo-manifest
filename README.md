# Manifest repo – gitops-demo

Repo này chỉ chứa cấu hình triển khai Kubernetes. Argo CD theo dõi repo này; **không** theo dõi source repo.

## 1. Trước khi push

Thay `<github-username>` trong hai file sau bằng username GitHub viết thường:

- `deployment.yaml`: `image: ghcr.io/<github-username>/gitops-demo:v1`
- `argocd/application.yaml`: `repoURL: https://github.com/<github-username>/gitops-demo-manifest.git`

Repo source cần build/push image `v1` trước và package GHCR phải Public (hoặc bạn phải cấu hình imagePullSecret nếu để private).

Kiểm tra IngressClass:

```bash
kubectl get ingressclass
```

- K3s thường dùng `traefik`.
- Minikube với addon ingress thường dùng `nginx`.

Sửa `spec.ingressClassName` trong `ingress.yaml` cho đúng cluster đang dùng.

## 2. Đẩy manifest lên GitHub

Tạo repository rỗng `gitops-demo-manifest`, sau đó chạy tại thư mục này:

```bash
git init
git add .
git commit -m "add kubernetes manifests"
git branch -M main
git remote add origin https://github.com/<github-username>/gitops-demo-manifest.git
git push -u origin main
```

## 3. Bài 1 – Deployment và Service

Có thể triển khai trực tiếp để học YAML trước khi chuyển sang Argo CD:

```bash
kubectl apply -f namespace.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get deployment,pods,svc -n gitops-demo
kubectl describe deployment gitops-demo -n gitops-demo
kubectl describe svc gitops-demo -n gitops-demo
```

Sau khi đã chuyển sang Argo CD, nên thay đổi manifest trong Git rồi Sync; tránh dùng `kubectl apply` để quản lý lặp lại cùng tài nguyên.

## 4. Bài 2 – Ingress

```bash
kubectl apply -f ingress.yaml
kubectl get ingress -n gitops-demo
kubectl describe ingress gitops-demo -n gitops-demo
kubectl get ingressclass
```

Host mẫu là `gitops-demo.local`. Host này chưa tự có DNS công khai. Cách kiểm tra bằng Host header:

```bash
curl -H "Host: gitops-demo.local" http://<INGRESS-IP>/health
curl -H "Host: gitops-demo.local" http://<INGRESS-IP>/api/info
```

`<INGRESS-IP>` là địa chỉ có thể truy cập của Ingress Controller trong lab. Nếu chưa lấy được địa chỉ Ingress, có thể kiểm tra tạm Service bằng port-forward (cách này không kiểm tra Ingress):

```bash
kubectl port-forward -n gitops-demo svc/gitops-demo 8080:80
curl http://127.0.0.1:8080/health
```

## 5. Bài 3 – Tạo Argo CD Application

Cần cài Argo CD trong cluster và đảm bảo namespace `argocd` đã tồn tại. Từ máy có `kubectl`, chạy:

```bash
kubectl apply -f argocd/application.yaml
kubectl get applications -n argocd
```

Mở giao diện Argo CD, chọn Application `gitops-demo`, nhấn **Refresh** nếu cần rồi **Sync**. Application đọc repo manifest này, path `.` và branch `main`.

Kiểm tra:

```bash
kubectl get deployment,pods,svc,ingress -n gitops-demo
kubectl describe deployment gitops-demo -n gitops-demo
```

Khi repo công khai, Argo CD có thể đọc repo mà không cần khai báo credential. Với repo private, cần add repository credentials trong Argo CD.

## 6. Bài 4 – Scale và drift

**Scale bằng Git:** sửa `replicas: 1` thành `replicas: 2` trong `deployment.yaml`, commit/push. Refresh Application, quan sát `OutOfSync`, sau đó Sync. Cluster phải có 2 Pod.

```bash
kubectl get deployment,pods -n gitops-demo
```

**Tạo drift:** khi Git vẫn khai báo `replicas: 2`, sửa trực tiếp cluster:

```bash
kubectl scale deployment/gitops-demo --replicas=3 -n gitops-demo
```

Refresh Argo CD: trạng thái sẽ khác cấu hình trong Git (`OutOfSync`). Nhấn Sync để đưa cluster về 2 replicas. Application này cố ý **không bật automated sync/selfHeal**, nhờ vậy bạn quan sát và chủ động Sync trong bài lab.

## 7. Bài 5 – Cập nhật image v1 lên v2

1. Trong source repo, sửa `src/version.js` từ `v1` thành `v2`.
2. Commit source và push Git tag `v2`.
3. Chờ workflow GitHub Actions chạy thành công; kiểm tra GHCR có `gitops-demo:v2`.
4. Trong repo này, sửa image của Deployment thành `ghcr.io/<github-username>/gitops-demo:v2`.
5. Commit/push manifest repo.
6. Refresh và Sync Application trong Argo CD.
7. Kiểm tra `kubectl get pods`, `kubectl describe deployment`, `kubectl logs` và gọi `/api/info`. Kết quả mong đợi là `version: v2`.

## 8. Ghi chú kỹ thuật

- Deployment quản lý ReplicaSet/Pod; Service chọn Pod bằng label selector; Ingress route host/path vào Service.
- Service port là `80`, container port là `3000`.
- Readiness/liveness probe gọi `/health`.
- Đổi image tag v1/v2 riêng biệt giúp tránh việc dùng lại một tag có nội dung thay đổi.
- Với bài thực hành drift, không bật auto-sync hoặc self-heal để quan sát rõ `OutOfSync` và thao tác Sync thủ công.
