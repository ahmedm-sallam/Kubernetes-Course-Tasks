# 🚀 Task Session 5: Health Checks, Zero-Downtime Releases & GitOps with Argo CD

## 📝 Description

Take the Task 3 Helm chart to production:

- 🩺 Add **probes**: Kubernetes must know when each Pod is alive and when it is ready for traffic.
- 🔁 Release with **zero downtime**: a rolling update that never drops below the wanted replicas, and a Pod that shuts down gracefully.
- 🛡️ Add a **PodDisruptionBudget**, then **drain a node** without taking the app down.
- 🐙 Move the chart into **Git** and let **Argo CD** deploy it: a change in Git is a release, a manual change is reverted, and `git revert` is the rollback.
- 🏷️ Release the new app image **`webapp-api:task5`** through Git, while a client keeps calling the app.

The new app (`webapp/`) is provided in this folder. MySQL keeps the `webapp-mysql:task3` image.

---

## 🧩 Diagram

![Session 5 architecture](images/architecture.png)

- You no longer run `helm install`. You push to GitHub, and Argo CD (inside the cluster) pulls the chart and applies it.
- Argo CD compares Git with the cluster all the time: if someone changes the cluster by hand, it puts Git back.
- The app has a readiness probe on `/ready` (checks both MySQL servers) and a liveness probe on `/health` (the process only).

---

## 🧰 What You Need

- **Tools:** `minikube`, `kubectl`, `helm` (v3+), `docker`, `git`, a **GitHub** account
- **From Task 3:** the running 3-node cluster with Calico and the Ingress Controller, the `task3` images, and your chart `webapp-stack`
- **`task3` vs `task5` app image:**

| | `task3` | `task5` |
|---|---|---|
| `/health` | process alive | process alive (use it for **liveness** and **startup**) |
| `/ready` | — | `200` only when **both** MySQL servers answer (use it for **readiness**) |
| `/api/info` → `version` | `task3` | `task5` |

- **Names:**

| Resource | Name |
|----------|------|
| Namespace | `webapp-stack` (from Task 3) |
| App image | `webapp-api:task5` (MySQL stays `webapp-mysql:task3`) |
| PodDisruptionBudget | `webapp-api` |
| GitHub repository | `webapp-gitops` (public) |
| Argo CD namespace / release | `argocd` / `argocd` |
| Argo CD Application | `webapp` |

---

## 🚀 Steps

### 1. Prepare the cluster (as admin)

- Start the cluster if it is stopped. Check that the Task 3 release still runs.

```bash
minikube start
kubectl config use-context minikube
helm list -n webapp-stack                       # check: webapp deployed
kubectl get pods -n webapp-stack
```

### 2. Build and load the `task5` app image

- Run the commands from **this** task's folder. Keep the `task3` images: you will release from `task3` to `task5`, and roll back to `task3`.

```bash
docker build -t webapp-api:task5 ./webapp
minikube image load webapp-api:task5
minikube image ls | grep webapp                 # check: webapp-api task3 and task5, webapp-mysql task3
```

### 3. Add probes to the chart

Work in your Task 3 chart folder `webapp-stack`.

- **`webapp-api`** (port `8000`):

| Probe | Check | Settings |
|-------|-------|----------|
| `startupProbe` | `httpGet` `/health` | `periodSeconds: 2`, `failureThreshold: 30` |
| `livenessProbe` | `httpGet` `/health` | `periodSeconds: 10`, `failureThreshold: 3` |
| `readinessProbe` | `httpGet` **`{{ .Values.app.readinessPath }}`** | `periodSeconds: 5`, `failureThreshold: 2` |

- Add `app.readinessPath: /ready` to `values.yaml`. It is a value because the `task3` image has no `/ready`: your first Git version will use `/health`, the release to `task5` switches to `/ready`.
- **`mysql-write` and `mysql-read`:** `livenessProbe` with `mysqladmin ping`, `readinessProbe` with `SELECT 1`, both `exec`. Add a `startupProbe` (`mysqladmin ping`, `periodSeconds: 5`, `failureThreshold: 36`): the first start creates the database and can take a minute.

- 💡 Liveness answers "is it alive?" (fail → restart). Readiness answers "can it take traffic now?" (fail → removed from the Service, no restart). Startup holds both back until the app has booted.
- 💡 Never check the database in the liveness probe: if MySQL is slow for a minute, every app Pod restarts at the same time.
- 💡 Skeleton of an `exec` probe that needs an environment variable:

  ```yaml
  livenessProbe:
    exec:
      command: ["sh", "-c", 'mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"']
    periodSeconds: 10
    timeoutSeconds: 5
  ```

### 4. Release with zero downtime

In the `webapp-api` Deployment template:

- `strategy`: `RollingUpdate` with `maxSurge: 1` and `maxUnavailable: 0`.
- `terminationGracePeriodSeconds: 30`.
- A `preStop` hook that runs `sleep 5`.
- An env variable `APP_VERSION: {{ .Values.app.image.tag | quote }}`, so `/api/info` shows the tag you deployed.

- 💡 `maxSurge: 1` adds one new Pod at a time; `maxUnavailable: 0` never removes an old Pod before a new one is **ready**. The readiness probe decides what "ready" means.
- 💡 When a Pod is deleted, it leaves the Service endpoints and gets `SIGTERM` at almost the same moment. The `preStop` sleep gives the Ingress Controller time to stop sending it requests.
- 💡 Skeleton:

  ```yaml
  lifecycle:
    preStop:
      exec:
        command: ["sleep", "5"]
  ```

### 5. Add a PodDisruptionBudget

- New template `templates/pdb.yaml`: PodDisruptionBudget `webapp-api`, `minAvailable: {{ .Values.app.pdb.minAvailable }}`, selector `app: webapp-api`.
- Add `app.pdb.minAvailable: 1` to `values.yaml`.

- 💡 A PDB limits **voluntary** disruptions (a drain, a node upgrade): `kubectl drain` waits instead of evicting the last ready Pod. It does not protect against a node crash.

```bash
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack | grep -E "kind:|Probe|preStop|maxSurge|minAvailable"
```

### 6. Create the GitOps repository

- Create an **empty public** repository `webapp-gitops` on GitHub, with this layout:

```text
webapp-gitops/
├── charts/
│   └── webapp-stack/          # your chart (Chart.yaml, values.yaml, templates/)
├── environments/
│   └── dev/
│       └── values.yaml        # only what differs for this environment
└── argocd/
    └── application.yaml       # Step 9
```

- `environments/dev/values.yaml` starts on the **old** image, so the release in Step 10 is a real change:

  ```yaml
  app:
    image:
      tag: task3
    readinessPath: /health      # task3 has no /ready
  ```

```bash
git init -b main
git add . && git commit -m "webapp-stack chart, dev on task3"
git remote add origin https://github.com/<you>/webapp-gitops.git
git push -u origin main
```

- 💡 Never commit real passwords to Git. For this course the chart's Secret uses the test passwords from Task 3; in real projects use Sealed Secrets or External Secrets.

### 7. Remove the Task 3 release

- Argo CD will create the same objects, and two tools must not own one object. Remove the release, keep the namespace and the MySQL data:

```bash
helm uninstall webapp -n webapp-stack
kubectl get all -n webapp-stack                 # check: empty
minikube ssh -n minikube-m02 -- ls /data/webapp-mysql     # check: write/ is still there
```

- 💡 Deleting the PV object does not delete the `hostPath` folder. When Argo CD creates the PV again, MySQL finds its data and your Task 3 messages come back.

### 8. Install Argo CD (as admin)

- Install it with Helm in namespace `argocd`, release `argocd`, with a **pinned** chart version, and open the UI.

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm search repo argo/argo-cd --versions | head -5          # pick a CHART VERSION
helm install argocd argo/argo-cd -n argocd --create-namespace --version <chart-version>
kubectl get pods -n argocd -w                               # Ctrl+C when all are Running

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl port-forward svc/argocd-server -n argocd 8443:443   # second terminal, then https://localhost:8443 (user admin)
```

- 💡 `--version` pins the chart, so every cluster runs the same Argo CD.
- 💡 On Windows PowerShell, decode the password with `[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("<value>"))`.

### 9. Write the Application

- `argocd/application.yaml`: an `Application` named `webapp` in namespace `argocd`:

| Field | Value |
|-------|-------|
| `source.repoURL` / `targetRevision` / `path` | your repo / `main` / `charts/webapp-stack` |
| `source.helm.releaseName` | `webapp` |
| `source.helm.valueFiles` | `../../environments/dev/values.yaml` |
| `destination` | `https://kubernetes.default.svc`, namespace `webapp-stack` |
| `syncPolicy.automated` | `prune: true`, `selfHeal: true` |

- 💡 `valueFiles` paths are relative to the chart folder (`path`), so `../../` goes back to the repo root.
- 💡 Skeleton:

  ```yaml
  apiVersion: argoproj.io/v1alpha1
  kind: Application
  metadata:
    name: <name>
    namespace: argocd
  spec:
    project: default
    source:
      repoURL: <repo>
      targetRevision: <branch>
      path: <chart folder>
      helm:
        releaseName: <release>
        valueFiles: [<file>]
    destination:
      server: https://kubernetes.default.svc
      namespace: <namespace>
    syncPolicy:
      automated: { prune: true, selfHeal: true }
  ```

- Commit and push it, then create it. This is the **last** `kubectl apply` for the app.

```bash
kubectl apply -f argocd/application.yaml
kubectl get application webapp -n argocd -w     # Ctrl+C at Synced / Healthy
kubectl get pods -n webapp-stack
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80   # another terminal
curl -s http://localhost:8080/api/info          # "version": "task3"
```

- 💡 Argo CD renders the chart with `helm template` and applies the result, so `helm list` shows nothing: Argo CD, not Helm, owns the objects now.

### 10. Release `task5` through Git, with zero downtime

- In a **separate terminal**, keep calling the app every half second:

  ```bash
  while true; do curl -s -m 2 http://localhost:8080/api/info | grep -o '"version": *"[^"]*"' || echo FAILED; sleep 0.5; done
  ```

- In `environments/dev/values.yaml`, set `tag: task5` and `readinessPath: /ready`. Commit and push.
- Argo CD checks Git about every 3 minutes. To not wait, ask it to refresh now:

```bash
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
kubectl get pods -n webapp-stack -l app=webapp-api -w     # one new Pod at a time; Ctrl+C
```

- Expected in the loop terminal: `"version":"task3"` lines, a few mixed lines, then only `"version":"task5"`, and **no `FAILED` line**.
- 💡 A new Pod gets traffic only after `/ready` answers, and an old Pod stops only after a new one is ready. That is the whole zero-downtime release.

### 11. Self-heal: a manual change is reverted

```bash
kubectl scale deploy webapp-api -n webapp-stack --replicas=5
kubectl get deploy webapp-api -n webapp-stack -w          # 5, then back to 2 within seconds; Ctrl+C
```

- 💡 With `selfHeal: true`, `kubectl edit` and `kubectl scale` are not fixes any more: change Git instead.

### 12. Roll back with `git revert`

```bash
git revert --no-edit HEAD && git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
curl -s http://localhost:8080/api/info          # "version": "task3" again
git log --oneline                               # the release and its rollback are both commits
```

- Release `task5` again (revert the revert, or edit the file and push): the rest of the task runs on `task5`.

### 13. Drain a node without downtime (as admin)

- Find a node that runs a `webapp-api` Pod and is **not** `minikube-m02` (the MySQL data is pinned there):

```bash
kubectl get pods -n webapp-stack -o wide
kubectl get pdb webapp-api -n webapp-stack                # ALLOWED DISRUPTIONS 1
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl get pods -n webapp-stack -l app=webapp-api -o wide # both Pods on other nodes
kubectl uncordon <node>
```

- Keep the loop from Step 10 running during the drain. If the Ingress Controller Pod was on that node, restart the `port-forward` after it moves.
- 💡 `cordon` stops new Pods, `drain` evicts the Pods (respecting the PDB), `uncordon` puts the node back in service. Pods do not move back by themselves.

---

## 🔍 Verify

Run as admin.

| # | Check | Command | Expected result |
|---|-------|---------|-----------------|
| 1 | Argo CD | `kubectl get pods -n argocd` | all `Running` |
| 2 | Application | `kubectl get application webapp -n argocd` | `Synced`, `Healthy` |
| 3 | No Helm release | `helm list -n webapp-stack` | empty (Argo CD owns the objects) |
| 4 | App probes | `kubectl get deploy webapp-api -n webapp-stack -o jsonpath='{.spec.template.spec.containers[0].readinessProbe.httpGet.path} {.spec.template.spec.containers[0].livenessProbe.httpGet.path}'` | `/ready /health` |
| 5 | MySQL probes | `kubectl describe deploy mysql-read -n webapp-stack \| grep -E "Liveness\|Readiness\|Startup"` | three probes, `exec` |
| 6 | Rollout settings | `kubectl get deploy webapp-api -n webapp-stack -o jsonpath='{.spec.strategy.rollingUpdate}'` | `maxSurge` `1`, `maxUnavailable` `0` |
| 7 | preStop | `kubectl get deploy webapp-api -n webapp-stack -o jsonpath='{.spec.template.spec.containers[0].lifecycle.preStop.exec.command}'` | `["sleep","5"]` |
| 8 | Ready endpoint | `kubectl exec -n webapp-stack deploy/webapp-api -- python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:8000/ready').read())"` | `{"status":"ready"}` |
| 9 | Version | `curl http://localhost:8080/api/info` | `"version": "task5"` |
| 10 | Zero downtime | the loop of Step 10 during the release | no `FAILED` line |
| 11 | Self-heal | `kubectl scale deploy webapp-api -n webapp-stack --replicas=5`, wait 10 s, `kubectl get deploy webapp-api -n webapp-stack` | back to `2/2` |
| 12 | Rollback in Git | `git log --oneline` | the release commit and its `Revert "..."` commit |
| 13 | PDB | `kubectl get pdb webapp-api -n webapp-stack` | `MIN AVAILABLE 1`, `ALLOWED DISRUPTIONS 1` |
| 14 | Drain | `kubectl get nodes` after Step 13 | all `Ready`, none `SchedulingDisabled` |
| 15 | Data kept | `curl http://localhost:8080/api/messages` | your messages from Task 3 are still there |

> 💡 On Windows PowerShell, use `curl.exe` instead of `curl`. For the loop of Step 10: `while ($true) { try { (Invoke-RestMethod http://localhost:8080/api/info -TimeoutSec 2).version } catch { "FAILED" }; Start-Sleep -Milliseconds 500 }`

---

## 🧹 Clean Up (optional)

Keep the cluster and the GitOps repository for Session 6.

```bash
kubectl delete application webapp -n argocd     # the app objects stay; delete them with the namespace if needed
helm uninstall argocd -n argocd
```

---

## 📤 Submission

To submit your task:

1. **GitHub Repository:** Use your repository **`Kubernetes Course Tasks`** that hosts all course tasks.
2. **Task Folder:** Create a folder named **`Task-5`** inside this repository. Put a link to your `webapp-gitops` repository in it, with the files you changed in the chart.
3. **README with Screenshots:** Include a `README.md` file inside the `Task-5` folder documenting what was done, along with screenshots of: the Argo CD UI (`Synced`, `Healthy`), the loop terminal during the release (Step 10), the self-heal (Step 11), and the drain (Step 13).
