# Task 5: Health Checks, Zero-Downtime Releases and GitOps with Argo CD

In this task I took my Task 3 Helm chart and made it ready for "production". I added probes so Kubernetes knows when a Pod is alive and when it can take traffic, made the rollout never drop a request, and added a PodDisruptionBudget so I can drain a node without taking the app down. The biggest change: I don't run `helm install` anymore. The chart lives in a Git repo, and **Argo CD** inside the cluster deploys whatever is in Git.

```
me: git push ──> GitHub: webapp-gitops ──> Argo CD (in the cluster) pulls the chart
                                                │  helm template + apply
                                                v
Browser -> Ingress -> Service webapp-api -> 2 app Pods (readiness /ready, liveness /health)
                                              |-- writes --> mysql-write (1 Pod)
                                              |-- reads ---> mysql-read  (2 Pods)
```

The diagram from the task is here: [../task-session-5/images/architecture.png](../task-session-5/images/architecture.png)

**My GitOps repo: <https://github.com/ahmedm-sallam/webapp-gitops>**

## What I did, in simple words

- **Probes** on all three Deployments:
  - **startup**: "has it finished booting?" It holds the other two probes back until it passes.
  - **liveness**: "is it alive?" If it fails, Kubernetes restarts the container.
  - **readiness**: "can it take traffic now?" If it fails, the Pod is removed from the Service, but not restarted.
- **Zero-downtime rollout**: `maxSurge: 1`, `maxUnavailable: 0`, a `preStop` sleep and a 30 s grace period.
- **PodDisruptionBudget `webapp-api`**: at least 1 app Pod must stay up during a drain.
- **GitOps**: the chart is in the public repo `webapp-gitops`, and the Argo CD Application `webapp` syncs it with `prune` and `selfHeal`.
- **Release**: `task3` to `task5` by changing one file in Git, while a loop called the app every half second. Then rollback with `git revert`, and a node drain.

### Files in this folder

| Path | What it is |
|------|------------|
| `webapp-gitops/` | a copy of my GitOps repo as it is at the end of the task (the real one is on GitHub, link above) |
| `webapp-gitops/charts/webapp-stack/` | the chart. Changed since Task 3: `values.yaml`, `Chart.yaml`, `templates/webapp.yaml`, `templates/mysql-write.yaml`, `templates/mysql-read.yaml`, `templates/NOTES.txt`, and the new `templates/pdb.yaml` |
| `webapp-gitops/environments/dev/values.yaml` | only what is different for dev: the image tag and the readiness path |
| `webapp-gitops/argocd/application.yaml` | the Argo CD Application |
| `webapp/` | the `task5` app from `task-session-5`, the folder I built the image from |
| `loop-release.log`, `loop-drain.log` | the full output of my "call the app every 0.5 s" loop during the release and during the drain |
| `screenshots/` | the numbered pictures used below |

### Tool versions

minikube v1.39.0 (Kubernetes v1.37.0, 3 nodes), kubectl v1.36.1, helm **v4.3.2**, Argo CD chart `10.20.12` (Argo CD v3.6.6). The task says helm v3+, and v4 worked with every command here without changes.

---

## Step 1: Start the cluster

```powershell
minikube start
kubectl config use-context minikube
kubectl get nodes
helm list -n webapp-stack
kubectl get pods -n webapp-stack -o wide
```

My cluster was stopped again (`minikube status` showed every node `Stopped` and returned exit code 7, which just means "stopped", it's not an error). `minikube start` brought it back.

Right after the start, some Pods were `0/1 Unknown`: the MySQL Pods, the Ingress Controller and `calico-node` on two nodes. I didn't touch anything, I just waited about a minute and checked again. The kubelet was still reporting the old containers from before the stop, and after that everything was `Running` by itself. Every Pod had `RESTARTS 1`, from the cluster restart.

The Task 3 release `webapp` was still there: revision 3, app version `task3`.

![Cluster ready](screenshots/01-cluster-ready.png)

## Step 2: Build and load the `task5` image

I copied `task-session-5/webapp` into this folder and built from here. I kept the `task3` images, because I need them to roll back.

```powershell
docker build -t webapp-api:task5 ./webapp
minikube image load webapp-api:task5
minikube image ls | Select-String 'webapp'
docker run --rm webapp-api:task5 python -c "import os; print(os.getenv('APP_VERSION'))"
```

`minikube image ls` shows `webapp-api` `task2`, `task3` and `task5`, and `webapp-mysql` `task2` and `task3`. The last command prints `task5`, so the image really has the new version inside. I also checked the worker nodes with `minikube ssh -n minikube-m02 -- sudo crictl images` (I learned in Task 3 that the nodes use containerd, not Docker), and all three nodes have the `task5` image.

The build gave two pip warnings ("running pip as root" and "a new pip version is available"). Both are normal inside a Docker build, so I left them.

![task5 image](screenshots/02-task5-image.png)

## Steps 3–5: Probes, zero-downtime rollout and PDB in the chart

I copied my `Task-3/webapp-stack` chart and changed it. Copying it also brought an empty `charts/` folder (it's for chart dependencies). I deleted it, because I have no dependencies and Git doesn't keep empty folders anyway.

### The app (`templates/webapp.yaml`)

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1          # add one new Pod at a time
    maxUnavailable: 0    # never remove an old Pod before a new one is ready
...
terminationGracePeriodSeconds: 30
containers:
  - name: webapp-api
    env:
      - name: APP_VERSION
        value: {{ .Values.app.image.tag | quote }}
    lifecycle:
      preStop:
        exec:
          command: ["sleep", "5"]
    startupProbe:
      httpGet: {path: /health, port: 8000}
      periodSeconds: 2
      failureThreshold: 30
    livenessProbe:
      httpGet: {path: /health, port: 8000}
      periodSeconds: 10
      failureThreshold: 3
    readinessProbe:
      httpGet: {path: {{ .Values.app.readinessPath }}, port: 8000}
      periodSeconds: 5
      failureThreshold: 2
```

- **Liveness only checks `/health`**, which doesn't touch the database. If MySQL is slow for a minute and liveness checked it, every app Pod would restart at the same time, and that would make things worse, not better.
- **Readiness uses `/ready`**, which checks both MySQL servers. If the database is down, the Pod just stops getting traffic.
- The readiness path is a value (`app.readinessPath`), because the `task3` image has no `/ready`. The first Git version uses `/health`, and the release to `task5` switches it to `/ready`.
- I removed the old `initialDelaySeconds` from Task 3. The startup probe does that job now: up to 2 s × 30 = 60 s to boot.
- **`preStop: sleep 5`**: when a Pod is deleted, it leaves the Service endpoints and gets `SIGTERM` at almost the same moment. The Ingress Controller can still send it a request for a short time, so the Pod waits 5 seconds before stopping.

### MySQL (`templates/mysql-write.yaml` and `mysql-read.yaml`)

```yaml
startupProbe:
  exec:
    command: ["sh", "-c", 'mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"']
  periodSeconds: 5
  failureThreshold: 36       # the first start creates the database, up to 3 minutes
  timeoutSeconds: 5
livenessProbe:
  exec:
    command: ["sh", "-c", 'mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"']
  periodSeconds: 10
  timeoutSeconds: 5
readinessProbe:
  exec:
    command: ["sh", "-c", 'mysql -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SELECT 1"']
  periodSeconds: 5
  timeoutSeconds: 5
```

The command runs through `sh -c` because `exec` doesn't use a shell, so `$MYSQL_ROOT_PASSWORD` would not be replaced without it. The outer quotes are single quotes in YAML, so the double quotes inside are kept as they are.

In Task 3 the MySQL readiness was only `mysqladmin ping`. Now readiness really runs a query, so "ready" means "can answer SQL", not just "the process answers".

### The PDB (`templates/pdb.yaml`)

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: webapp-api
spec:
  minAvailable: {{ .Values.app.pdb.minAvailable }}
  selector:
    matchLabels:
      app: webapp-api
```

New values in `values.yaml`: `app.readinessPath: /ready`, `app.pdb.minAvailable: 1`, and the default tag is now `task5`. I also changed `Chart.yaml` to version `0.2.0`, app version `task5`, and `NOTES.txt` now says that Argo CD manages the release.

### Checking the chart

```powershell
helm lint charts/webapp-stack -f environments/dev/values.yaml
helm template webapp charts/webapp-stack -n webapp-stack -f environments/dev/values.yaml | Select-String -Pattern '^kind:|Probe:|preStop|maxSurge|maxUnavailable|minAvailable|path: /|image: "webapp-api'
```

Lint is OK (only the "icon is recommended" info). With the dev values, the app image is `task3` and all three app probes use `/health`, as planned. There are 3 probes on each MySQL Deployment, plus `maxSurge: 1`, `maxUnavailable: 0`, `preStop` and the PDB with `minAvailable: 1`.

![helm lint and template](screenshots/03-helm-lint-template.png)

Without the dev file (only the chart defaults) the image is `task5` and readiness is `/ready`:

![chart defaults and PDB](screenshots/04-chart-defaults-pdb.png)

## Step 6: Create the GitOps repository

I didn't create the GitOps repo inside my course repo folder. A Git repo inside another Git repo makes the outer one see it as a strange "embedded repository", so I made it next to it, in `D:\side project\webapp-gitops`. The `Task-5/webapp-gitops/` folder here is just a copy for the submission.

`environments/dev/values.yaml` starts on the **old** image, so the release in Step 10 is a real change:

```yaml
app:
  image:
    tag: task3
  readinessPath: /health      # task3 has no /ready
```

```powershell
git init -b main
git add .
git commit -m "webapp-stack chart, dev on task3"
gh repo create ahmedm-sallam/webapp-gitops --public --source . --remote origin --push
```

I used `gh repo create` because it creates the GitHub repo, adds the remote and pushes in one command. The repo has to be public, so Argo CD can clone it without a password.

The Secret in the chart has the test passwords from Task 3 (`rootpass123` and so on), so they are now on public GitHub. That's OK only because they are course passwords. With real passwords I would use Sealed Secrets or External Secrets.

![GitOps repo pushed](screenshots/06-gitops-repo-pushed.png)

## Step 7: Remove the Task 3 release

Argo CD will create the same objects, and two tools must not own the same object, so the Helm release has to go. Before that I saved what `/api/messages` showed (4 messages), to compare at the end.

```powershell
helm uninstall webapp -n webapp-stack
kubectl wait --for=delete pod --all -n webapp-stack --timeout=120s
kubectl get all -n webapp-stack
kubectl get pv
minikube ssh -n minikube-m02 -- ls /data/webapp-mysql /data/webapp-mysql/read
```

The namespace is empty and the PV is gone, but the folder on the node is still there: `write/` and the two `read/<pod-name>` folders. Deleting a PV object doesn't delete a `hostPath` folder.

This time I waited for the Pods to be really deleted (`kubectl wait --for=delete`), because of my mistake in Task 2, when I touched the data folder while the old MySQL Pod was maybe still stopping.

One more thing: in Git Bash, `minikube ssh ... ls /data/webapp-mysql` fails with `cannot access 'C:/Program Files/Git/data/webapp-mysql'`. Git Bash changes anything that looks like a Unix path into a Windows path. Same problem as Task 1 and Task 3: put `MSYS_NO_PATHCONV=1` in front, or use PowerShell, which doesn't do this.

![Task 3 release removed](screenshots/07-remove-task3-release.png)

## Step 8: Install Argo CD

```powershell
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm search repo argo/argo-cd --versions | Select-Object -First 4
helm install argocd argo/argo-cd -n argocd --create-namespace --version 10.20.12
kubectl wait --for=condition=Ready pod --all -n argocd --timeout=300s
kubectl get pods -n argocd
```

I pinned chart `10.20.12` (Argo CD v3.6.6), the newest one at that moment. With `--version` every install gives the same Argo CD, even if a new chart comes out tomorrow.

**Small problem:** `kubectl wait --all` printed `condition met` for the 7 Argo CD Pods, and then `Error from server (NotFound): pods "argocd-redis-secret-init-..." not found`. That Pod belongs to a one-time Job that creates the Redis password. `kubectl wait` took the list of Pods at the start, the Job finished and its Pod was deleted while `wait` was still waiting for it. So the error is harmless, and `kubectl get pods -n argocd` shows all 7 `Running`.

Also, Helm's notes after the install say to port-forward the UI to `8080`. I already use `8080` for the app through the Ingress, so I used `8443` like the task says.

![Argo CD installed](screenshots/08a-argocd-install.png)

The admin password is in a Secret in base64. PowerShell has no `base64 -d`, so I decoded it with .NET (I hid most of it in the picture):

```powershell
$b64 = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}'
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($b64))
kubectl port-forward svc/argocd-server -n argocd 8443:443      # second terminal
```

![Argo CD password](screenshots/08b-argocd-password.png)

**Kaspersky blocked the UI.** When I opened <https://localhost:8443>, I didn't get Argo CD but a Kaspersky page: "Visiting an untrustworthy website has been prevented". Argo CD makes its own self-signed certificate, and my antivirus checks HTTPS certificates itself, so it blocks the page before the browser can even show its normal warning. I had to let the site through in Kaspersky before I could log in as `admin`. On a laptop without antivirus like this, the browser shows its usual "Your connection is not private" page instead.

## Step 9: Create the Application

`argocd/application.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/ahmedm-sallam/webapp-gitops.git
    targetRevision: main
    path: charts/webapp-stack
    helm:
      releaseName: webapp
      valueFiles:
        - ../../environments/dev/values.yaml   # relative to the chart folder
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp-stack
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

```powershell
kubectl apply -f argocd/application.yaml
kubectl wait application/webapp -n argocd --for=jsonpath='{.status.health.status}'=Healthy --timeout=240s
kubectl get application webapp -n argocd
kubectl get pods -n webapp-stack -o wide
helm list -n webapp-stack
```

This is the last `kubectl apply` for the app. Everything after this goes through Git.

**Something I didn't expect:** my `wait` for `Healthy` finished at once, but the Application was still `OutOfSync` and all Pods were `Pending`. Argo CD says an Application is `Healthy` when there is nothing to check yet, and before the first sync there are no objects. So "Healthy" alone means nothing here. You have to wait for **`Synced` and `Healthy` together**.

![Application applied](screenshots/09a-apply-application.png)

About a minute later it was `Synced` + `Healthy` and all 5 Pods were `1/1 Running` with `0` restarts. The startup probes did their job: no MySQL restart this time, even on the first start. `helm list` is empty, because Argo CD renders the chart with `helm template` and applies the YAML itself, so there is no Helm release.

`/api/info` says `task3`, and `/api/messages` shows **my 4 messages from Task 3**. The new write server found its old `write/` folder. The read Pods have new names, so they got new empty `read/<pod-name>` folders and copied everything from the write server again through replication.

![Synced and Healthy](screenshots/09b-synced-healthy.png)

The same in the Argo CD UI:

![Argo CD applications](screenshots/09c-argocd-ui-list.png)

The tree of the `webapp` app shows all 13 objects (with the new PDB and the NetworkPolicy) `Synced` and `Healthy`. This picture is from after Step 12, so you can also see two ReplicaSets of `webapp-api`: `rev:3` (task3, 0 Pods) and `rev:4` (task5, 2 Pods).

![Argo CD tree](screenshots/09d-argocd-ui-tree.png)

## Step 10: Release `task5` through Git, with zero downtime

In another terminal I started a loop that calls the app every half second and writes each answer with the time into `loop-release.log`:

```bash
while true; do r=$(curl -s -m 2 http://localhost:8080/api/info | grep -o '"version": *"[^"]*"' || echo FAILED); echo "$(date +%H:%M:%S.%3N) $r" >> loop-release.log; sleep 0.5; done
```

Then the release is just a change in Git:

```yaml
# environments/dev/values.yaml
app:
  image:
    tag: task5
  readinessPath: /ready       # task5 has /ready (checks both MySQL servers)
```

```powershell
git commit -am "release task5 to dev"
git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
kubectl get pods -n webapp-stack -l app=webapp-api -w
```

Argo CD checks Git about every 3 minutes. The `annotate` tells it to check now.

In the watch you can see exactly what `maxSurge: 1` + `maxUnavailable: 0` do: one new Pod is created, it goes `0/1 Running` and then `1/1` (the readiness probe passed), and **only then** an old Pod goes to `Terminating`. Then the second new Pod, and then the second old one. The two old Pods stay `Terminating` for a few seconds, that's the `preStop` sleep.

![Release through Git](screenshots/10a-release-task5-git.png)

The loop during the release (this picture shows part of `loop-release.log` around the switch, the full file is in this folder):

![Loop during the release](screenshots/10b-release-loop-no-failed.png)

- 250 calls: 34 `task3`, then 216 `task5`, and **0 `FAILED`**.
- The first `task5` answer came at 16:23:06, about 11 seconds after my commit.
- At 16:23:08 there is one `task3` between the `task5` lines. That's the "mixed" part the task talks about: for a moment both versions are behind the Service.

## Step 11: Self-heal

```powershell
kubectl scale deploy webapp-api -n webapp-stack --replicas=5
kubectl get deploy webapp-api -n webapp-stack -w
```

The first line of the watch shows `2/5`, and in the same second it was back to `2/2`. Kubernetes didn't even have time to start the 3 extra Pods. Argo CD saw that the cluster is different from Git and put Git back.

So with `selfHeal: true`, `kubectl scale` and `kubectl edit` are not real fixes anymore. If I want 3 replicas, I have to change it in Git.

![Self-heal](screenshots/11-self-heal.png)

## Step 12: Roll back with `git revert`

```powershell
git revert --no-edit HEAD
git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
kubectl rollout status deploy/webapp-api -n webapp-stack --timeout=150s
curl.exe -s http://localhost:8080/api/info
```

**This confused me a bit:** `rollout status` said `successfully rolled out` immediately, but `/api/info` still said `task5`. The command right after it showed that the Deployment was already on `webapp-api:task3` with `/health`. So `rollout status` ran before Argo CD changed the Deployment, and it checked the **old**, already finished rollout. After `annotate` you have to give Argo CD a few seconds, or check that the image changed first.

![git revert](screenshots/12a-git-revert-rollback.png)

When I checked again, the new `task3` Pods were running and the two `task5` Pods were `Terminating`, and one request was still answered by a `Terminating` `task5` Pod. That's the `preStop` sleep: the Pod keeps serving for 5 seconds while the Ingress catches up, so the request doesn't fail. The next request got `task3`.

![Rollback verified](screenshots/12b-rollback-verified.png)

A few seconds later only `task3` was left. Then I released `task5` again by reverting the revert, because the rest of the task runs on `task5`. `git log` now has the whole story in 4 commits: the first version, the release, the rollback (`Revert "..."`) and the release again (`Reapply "..."`).

![Clean rollback and release again](screenshots/12c-rollback-clean-and-rerelease.png)

## Step 13: Drain a node without downtime

The app Pods were on `minikube` and `minikube-m03`. I can't drain `minikube-m02`, because the MySQL data is pinned there, and `minikube` is the control plane and runs the Ingress Controller. So I drained `minikube-m03`.

### Problem: a Pod I forgot about

```powershell
kubectl drain minikube-m03 --ignore-daemonsets --delete-emptydir-data
```

```
node/minikube-m03 cordoned
error: unable to drain node "minikube-m03" due to error: cannot delete Pods that declare no controller (use --force to override): lol/nginx
```

There was a Pod `nginx` in a namespace `lol` from my practice on Nov 7, made with `kubectl run`. It has no Deployment or ReplicaSet behind it (`ownerReferences` is empty), so if drain deletes it, nothing will ever create it again. That's why drain stops and wants `--force`. The node was already cordoned (`SchedulingDisabled`), so I ran `kubectl uncordon` to put it back while I decided.

![Drain blocked](screenshots/13a-drain-blocked-by-bare-pod.png)

It was just an old test Pod, so I decided to let it go and drained again with `--force`. If I need it again: `kubectl run nginx -n lol --image=nginx`.

### The drain

I started the loop again, this time printing which Pod answered, and then:

```powershell
kubectl get pdb webapp-api -n webapp-stack
kubectl drain minikube-m03 --ignore-daemonsets --delete-emptydir-data --force
kubectl get nodes
kubectl get pods -n webapp-stack -l app=webapp-api -o wide
```

- Before: the PDB says `MIN AVAILABLE 1`, `ALLOWED DISRUPTIONS 1`. With 2 ready Pods, 1 is allowed to go.
- The drain skipped the DaemonSet Pods (`calico-node`, `kube-proxy`, they must stay on every node), deleted `lol/nginx` and evicted the app Pod and three Argo CD Pods.
- After: `minikube-m03` is `Ready,SchedulingDisabled`, and the evicted app Pod was replaced by a new one on `minikube-m02`. The other one stayed on `minikube`.

![Drain](screenshots/13b-drain-with-pdb.png)

```powershell
kubectl uncordon minikube-m03
kubectl get nodes
```

All nodes are `Ready` again. The loop made 32 calls during the drain with **0 `FAILED`**: the old Pod `...vrtdx` answered until it was evicted, then the new Pod `...47xfp` took over.

![Uncordon and loop](screenshots/13c-uncordon-and-loop.png)

Two side effects:

- My `port-forward` to Argo CD on `8443` stopped, because `argocd-server` was one of the evicted Pods. A port-forward is connected to one Pod, not to the Service, so when that Pod goes away you have to start it again. The app port-forward kept working, because the Ingress Controller is on `minikube`.
- Pods don't move back by themselves after `uncordon`. `minikube-m03` stays almost empty until new Pods are scheduled.

---

## Verify

| # | Check | Result |
|---|-------|--------|
| 1 | Argo CD Pods | all 7 `Running` |
| 2 | Application | `Synced`, `Healthy` |
| 3 | `helm list -n webapp-stack` | empty |
| 4 | App probes | `/ready /health` |
| 5 | MySQL probes | Liveness, Readiness and Startup, all `exec` |
| 6 | Rollout settings | `{"maxSurge":1,"maxUnavailable":0}` |
| 7 | preStop | `["sleep","5"]` |
| 8 | Ready endpoint | `{"status":"ready"}` |
| 9 | Version | `"version":"task5"` |
| 10 | Zero downtime | 0 `FAILED` in 250 calls (release) and 32 calls (drain) |
| 11 | Self-heal | back to `2/2` |
| 12 | Rollback in Git | `release task5 to dev` and `Revert "release task5 to dev"` are both in `git log` |
| 13 | PDB | `MIN AVAILABLE 1`, `ALLOWED DISRUPTIONS 1` |
| 14 | Nodes | all `Ready`, none `SchedulingDisabled` |
| 15 | Data kept | the 4 messages from Task 3 are still there |

![Verify 1-5](screenshots/v01-05-argocd-app-probes.png)

![Verify 6-9](screenshots/v06-09-rollout-prestop-ready-version.png)

The last picture is from the `webapp-gitops` folder, because check 12 needs its `git log`:

![Verify 11-15](screenshots/v11-15-selfheal-git-pdb-nodes-data.png)

---

## What I take from this

- Liveness and readiness are not the same question. Liveness never checks the database, otherwise a slow database restarts all app Pods together.
- `maxUnavailable: 0` only works because of the readiness probe. Kubernetes waits for "ready", so "ready" must really mean ready.
- The `preStop` sleep is small but I could see it working: a `Terminating` Pod still answered a request during the rollback.
- With Argo CD, Git is the truth. `kubectl scale` was undone in less than a second, and a rollback is just a `git revert`, which also stays in the history.
- Argo CD shows `Healthy` before anything is deployed. Wait for `Synced` + `Healthy`.
- `kubectl rollout status` right after a Git change can look at the old rollout. Give Argo CD a few seconds first.
- `kubectl drain` won't delete Pods nobody owns without `--force`. Old test Pods can block maintenance, so it's better to always create things with a Deployment.
- A port-forward is tied to one Pod. When that Pod moves, the port-forward dies.
- My antivirus checks HTTPS itself and blocks self-signed certificates, even on `localhost`.

## Commands I kept using

```powershell
kubectl get application webapp -n argocd                                      # Synced? Healthy?
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite   # check Git now
kubectl get pods -n webapp-stack -l app=webapp-api -w                          # watch a rollout
kubectl get pdb webapp-api -n webapp-stack
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <node>
helm template webapp charts/webapp-stack -n webapp-stack -f environments/dev/values.yaml
git revert --no-edit HEAD; git push                                            # rollback
```
