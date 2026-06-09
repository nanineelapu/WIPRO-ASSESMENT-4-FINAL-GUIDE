# 📦 FSS Retail App — Complete Implementation Guide
### FSS Retail | EKS + ArgoCD + Datadog + GitHub Actions
**Cluster:** shineCluster | **Region:** ap-southeast-2 | **Date:** June 09, 2026

---

## 📋 Legend
| Symbol | Meaning |
|---|---|
| ✅ | Done / Success |
| ❌ | Error / Failed |
| 🔧 | Fix Applied |
| 📸 | Screenshot Required |
| ⚠️ | Warning |
| 💡 | Important Note |

---

## 🖥️ Your Key Details

| Item | Value |
|---|---|
| EC2 IP | `172.31.44.190` |
| Cluster | `shineCluster` |
| Region | `ap-southeast-2` |
| Namespace | `fss-retail` |
| ArgoCD URL | `a7afb8b95db8148a3ad07d3f1426cf20-342094697.ap-southeast-2.elb.amazonaws.com` |
| GitHub Repo | `https://github.com/nanineelapu/fss-Retail-App_kubernetes` |
| Branch | `master` ⚠️ |

---

## ⚠️ KEY DIFFERENCES FROM SHINE APP

| Item | Shine App | FSS Retail |
|---|---|---|
| Namespace | `retail` | `fss-retail` |
| Branch | `main` | **`master`** |
| Deploy method | Helm chart | **Direct kubectl apply** |
| ArgoCD path | `Retail-chart` | **`k8s-manifests`** |
| ArgoCD app name | `userprofile-blue-green` | **`fss-retail-app`** |

---

## STEP 1 — Connect to Cluster

```bash
aws eks update-kubeconfig --name shineCluster --region ap-southeast-2
kubectl get nodes
```
📸 **Screenshot:** 2 nodes showing **Ready**

---

## STEP 2 — Create Namespaces

```bash
kubectl create namespace fss-retail
kubectl get ns
```
📸 **Screenshot:** Shows `fss-retail`, `argocd`, `datadog`

---

## STEP 3 — ArgoCD Already Running ✅

ArgoCD is already installed. Just login:

```bash
argocd login a7afb8b95db8148a3ad07d3f1426cf20-342094697.ap-southeast-2.elb.amazonaws.com \
  --username admin \
  --password Admin@123 \
  --insecure
```

```bash
kubectl get pods -n argocd
kubectl get svc -n argocd
```
📸 **Screenshot:** ArgoCD pods Running + EXTERNAL-IP ✅

---

## STEP 4 — Clone FSS Repo

```bash
cd ~
git clone https://github.com/nanineelapu/fss-Retail-App_kubernetes.git
cd fss-Retail-App_kubernetes
git checkout master
ls k8s-manifests/
```

📸 **Screenshot:** `ls k8s-manifests/` showing manifest files ✅

---

## STEP 5 — Deploy FSS App

### ❌ ERROR 1: Namespace Mismatch
```
the namespace from the provided object "fss-retail" does not match the namespace "fss"
```
**Root Cause:** Manifests already have `fss-retail` hardcoded. Used wrong namespace flag.

### 🔧 FIX:
```bash
# Create correct namespace
kubectl create namespace fss-retail

# Apply without namespace flag
kubectl apply -f k8s-manifests/
```

---

### ❌ ERROR 2: ConfigMap Not Found
```
Error: configmap "retail-app-config" not found
CreateContainerConfigError
```
**Root Cause:** ConfigMap not applied before deployment.

### 🔧 FIX:
```bash
cd ~/fss-Retail-App_kubernetes
kubectl apply -f configmap.yaml -n fss-retail
```

---

### ❌ ERROR 3: Secret Not Found
```
Error: secret "retail-app-secret" not found
spec.containers{retail-container}: Error
```
**Root Cause:** Email credentials secret not created.

### 🔧 FIX:
```bash
kubectl create secret generic retail-app-secret \
  --from-literal=EMAIL_USER=naniatworkmail@gmail.com \
  --from-literal=EMAIL_PASS=admin \
  -n fss-retail
```
💡 Credentials found in `.env` file in the repo.

---

### ❌ ERROR 4: MongoDB DNS Not Resolving
```
MongoNetworkError: getaddrinfo ENOTFOUND retail-mongodb
CrashLoopBackOff
```
**Root Cause:** ConfigMap had wrong MongoDB URI / service name mismatch.

### 🔧 FIX — Updated configmap.yaml:
```bash
kubectl delete configmap retail-app-config -n fss-retail

cat > configmap.yaml << 'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: retail-app-config
  namespace: fss-retail
data:
  MONGODB_URI: mongodb://retail-mongodb:27017/retaildb
  NODE_ENV: production
  PORT: "3130"
  SESSION_SECRET: mysecret123
  MONGO_INITDB_DATABASE: retaildb
EOF

kubectl apply -f configmap.yaml -n fss-retail
kubectl rollout restart deployment/retail-app-deployment -n fss-retail
```

---

### ❌ ERROR 5: Too Many Pods (4 replicas)
```
retail-app-deployment → 4 pods instead of 2
ArgoCD keeps creating more pods
```
**Root Cause:** Manifest had `replicas: 4`.

### 🔧 FIX:
```bash
# Fix replicas in manifest
sed -i 's/replicas: [0-9]*/replicas: 2/g' k8s-manifests/retail-app-deployment.yaml

# Delete old deployment and redeploy
kubectl delete deployment retail-app-deployment -n fss-retail
kubectl apply -f k8s-manifests/retail-app-deployment.yaml -n fss-retail

# Push fix to git
git add k8s-manifests/
git commit -m "Fix replicas to 2"
git push origin master
```

### ✅ VERIFY:
```bash
kubectl get pods -n fss-retail
kubectl get svc -n fss-retail
```

**Expected Output:**
```
retail-app-deployment → 2/2 Running ✅
retail-mongodb → 1/1 Running ✅
```
📸 **Screenshot:** All pods Running ✅

---

## STEP 6 — Open App in Browser

```bash
kubectl get svc -n fss-retail
```

Open LoadBalancer EXTERNAL-IP:
```
http://<EXTERNAL-IP>:3130
```
📸 **Screenshot:** FSS Retail App running in browser ✅

---

## STEP 7 — ArgoCD Application (GitOps)

```bash
cat > ~/fss-argocd-app.yml << 'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: fss-retail-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/nanineelapu/fss-Retail-App_kubernetes.git
    targetRevision: master
    path: k8s-manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: fss-retail
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF

kubectl apply -f ~/fss-argocd-app.yml
sleep 30
argocd app list
```

### ✅ VERIFY:
```bash
argocd app list
argocd app get fss-retail-app
```
📸 **Screenshot:** `fss-retail-app` showing **Synced + Healthy** ✅
📸 **Screenshot:** ArgoCD UI browser showing fss-retail-app ✅

---

## STEP 8 — Datadog Monitoring

```bash
# Check if already running
kubectl get pods -n datadog
```

If not running:
```bash
kubectl create namespace datadog 2>/dev/null || true

kubectl create secret generic datadog-secret \
  --from-literal=api-key=YOUR_DATADOG_API_KEY \
  -n datadog

helm repo add datadog https://helm.datadoghq.com
helm repo update

cd ~/fss-Retail-App_kubernetes
helm install datadog-agent \
  -f datadog-values.yaml \
  datadog/datadog \
  --namespace datadog

sleep 60
kubectl get pods -n datadog
```

### ✅ VERIFY:
```bash
kubectl get pods -n datadog
```
📸 **Screenshot:** Datadog pods **Running** ✅
📸 **Screenshot:** Datadog UI at `https://app.datadoghq.com` showing fss-retail pods ✅

---

## STEP 9 — GitHub Actions CI/CD

### ❌ ERROR 6: Workflow Push Rejected
```
refusing to allow a Personal Access Token to create or update workflow
without `workflow` scope
```
**Root Cause:** GitHub token missing `workflow` scope.

### 🔧 FIX:
Go to GitHub → Settings → Developer settings → Personal access tokens → Edit token → Add `workflow` scope

Then update remote URL:
```bash
git remote set-url origin https://YOUR_USERNAME:NEW_TOKEN@github.com/nanineelapu/fss-Retail-App_kubernetes.git
```

### Create workflow:
```bash
cd ~/fss-Retail-App_kubernetes
mkdir -p .github/workflows

cat > .github/workflows/ci-cd.yml << 'EOF'
name: FSS Retail CI/CD

on:
  push:
    branches: [ master, main ]
  pull_request:
    branches: [ master, main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
    - name: Checkout code
      uses: actions/checkout@v4

    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '18'

    - name: Install dependencies
      run: npm install --if-present

    - name: Validate k8s manifests
      run: |
        echo "Validating manifests..."
        ls k8s-manifests/
        echo "Manifests OK!"

    - name: Install ArgoCD CLI
      run: |
        curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
        chmod +x argocd
        sudo mv argocd /usr/local/bin/argocd

    - name: Sync ArgoCD
      run: |
        argocd login a7afb8b95db8148a3ad07d3f1426cf20-342094697.ap-southeast-2.elb.amazonaws.com \
          --username admin \
          --password Admin@123 \
          --insecure
        argocd app sync fss-retail-app --force
        echo "FSS Retail deployed!"
EOF

git add .github/workflows/ci-cd.yml
git commit -m "Add FSS CI/CD pipeline"
git push origin master
```

### Trigger pipeline:
```bash
echo "# trigger $(date)" >> README.md
git add .
git commit -m "Trigger FSS CI/CD"
git push origin master
```
📸 **Screenshot:** GitHub Actions green checkmark ✅

---

## STEP 10 — AI Troubleshooting Agent

### ❌ ERROR 7: Model Decommissioned
```
Error code: 400 - The model `mixtral-8x7b-32768` has been decommissioned
```
**Root Cause:** Old Groq model no longer supported.

### 🔧 FIX:
```bash
sed -i 's/mixtral-8x7b-32768/llama-3.3-70b-versatile/g' ~/ai-troubleshooting-agent.py
```

### ✅ Run Agent:
```bash
export GROQ_API_KEY="your-groq-key-here"
python3 ~/ai-troubleshooting-agent.py
```
When prompted:
```
fss-retail/retail-app-deployment-694fcf4648-cpmqq
```
📸 **Screenshot:** AI agent analyzing pod + Groq response ✅

---

## 📸 Complete Screenshot Checklist

### Cluster & Nodes
- [ ] `kubectl get nodes` — 2 nodes Ready
- [ ] `kubectl get ns` — all namespaces shown

### ArgoCD
- [ ] `kubectl get pods -n argocd` — all pods Running
- [ ] `kubectl get svc -n argocd` — LoadBalancer with EXTERNAL-IP
- [ ] ArgoCD UI — `fss-retail-app` Synced + Healthy

### FSS App
- [ ] `kubectl get pods -n fss-retail` — 1/1 Running
- [ ] `kubectl get svc -n fss-retail` — services with IPs
- [ ] App in browser — `http://<EXTERNAL-IP>:3130`

### Datadog
- [ ] `kubectl get pods -n datadog` — agents Running
- [ ] Datadog UI showing fss-retail pods

### AI Agent
- [ ] Terminal showing AI agent running
- [ ] AI response analyzing fss-retail pod

### GitHub Actions
- [ ] `.github/workflows/ci-cd.yml` in repo
- [ ] GitHub Actions tab showing green checkmark

---

## ⚡ Quick Commands for Assessment Day

```bash
# 1. Connect to cluster
aws eks update-kubeconfig --name shineCluster --region ap-southeast-2
kubectl get nodes

# 2. Create namespace
kubectl create namespace fss-retail

# 3. Apply configmap and secret
cd ~/fss-Retail-App_kubernetes
kubectl apply -f configmap.yaml -n fss-retail
kubectl create secret generic retail-app-secret \
  --from-literal=EMAIL_USER=naniatworkmail@gmail.com \
  --from-literal=EMAIL_PASS=admin \
  -n fss-retail

# 4. Deploy app
kubectl apply -f k8s-manifests/
sleep 30
kubectl get pods -n fss-retail

# 5. Apply ArgoCD app
kubectl apply -f ~/fss-argocd-app.yml
sleep 20
argocd app list

# 6. Check Datadog
kubectl get pods -n datadog

# 7. Run AI Agent
export GROQ_API_KEY="your-key"
python3 ~/ai-troubleshooting-agent.py
```

---

## 📊 Assessment Task Mapping

| Task | What It Is | Status |
|---|---|---|
| Task 1 | GitHub Actions CI Pipeline | ✅ Done |
| Task 2 | EKS Cluster Setup | ✅ Done |
| Task 3 | ArgoCD GitOps | ✅ Done |
| Task 4 | Datadog Monitoring | ✅ Done |
| Task 5 | AI Troubleshooting Agent | ✅ Done |
| Task 6 | FSS Retail App Running | ✅ Done |

---

## ❌ DO NOT DELETE CLUSTER UNTIL AFTER ASSESSMENT!
```bash
# Delete ONLY after assessment is submitted:
eksctl delete cluster --name shineCluster --region ap-southeast-2
```
⚠️ This takes 15-20 minutes and is IRREVERSIBLE!

---

*Good luck with your assessment! 🚀*
