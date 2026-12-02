# Task 3: MySQL Read Replicas, RBAC, NetworkPolicy and Helm

For this task I made the Task 2 guestbook bigger. MySQL is now two parts: one write server and two read servers. The read servers copy every change from the write server (replication). The app sends writes to `mysql-write` and reads to `mysql-read`. I also made a new cluster user `dev-user` that can only work inside `webapp-stack`, closed MySQL with a NetworkPolicy so only the app can reach it, and put everything in one Helm chart that `dev-user` installs.

```
Browser -> Ingress -> Service webapp-api -> 2 app Pods
                                              |-- writes --> Service mysql-write -> 1 MySQL Pod  (PVC folder write/)
                                              |-- reads ---> Service mysql-read  -> 2 MySQL Pods (PVC folder read/<pod-name>)
                                                                                      ^ copy everything from mysql-write
```

The diagram from the task is here: [../task-session-3/images/architecture.png](../task-session-3/images/architecture.png)

## What I created, in simple words

- **User `dev-user`** (group `webapp-devs`): Kubernetes has no "user" object. A user is whoever has a certificate signed by the cluster CA. `CN` in the certificate is the user name and `O` is the group.
- **Role `webapp-developer` + RoleBinding**: what `dev-user` can do inside `webapp-stack`.
- **ClusterRole `pv-manager` + ClusterRoleBinding**: a PV has no namespace, so the Role can't cover it. This one gives `dev-user` rights on PVs.
- **Secret `mysql-secret`**: same as Task 2, plus `replication-password`.
- **ConfigMap `webapp-config`**: no `MYSQL_HOST` anymore. The new app reads `MYSQL_WRITE_HOST` and `MYSQL_READ_HOST`.
- **PV `mysql-pv` / PVC `mysql-pvc`**: one volume on `minikube-m02`. All three MySQL Pods use it, each in its own folder.
- **Deployment + Service `mysql-write`**: 1 Pod, the only one that accepts writes.
- **Deployment + Service `mysql-read`**: 2 Pods, read-only copies.
- **Deployment + Service `webapp-api`** and **Ingress `webapp-ingress`**: same as Task 2 with the new image.
- **NetworkPolicy `mysql-allow-app`**: only the app and the MySQL Pods can open port 3306.
- **Helm chart `webapp-stack`**: everything above except the user and RBAC (the admin makes those), installed as release `webapp`.

### Files in this folder

| Path                                     | What it is                                                                     |
| ---------------------------------------- | ------------------------------------------------------------------------------ |
| `user/csr.yaml`                          | the CertificateSigningRequest for `dev-user`                                   |
| `user/rbac.yaml`                         | Role, RoleBinding, ClusterRole, ClusterRoleBinding                             |
| `user/dev-user.csr`, `user/dev-user.crt` | the signing request and the signed certificate                                 |
| `user/dev-user.key`                      | the private key, not pushed (it is in `.gitignore`)                            |
| `webapp-stack/`                          | the Helm chart: `Chart.yaml`, `values.yaml`, the templates and `NOTES.txt`     |
| `mysql/`, `webapp/`                      | the image folders from `task-session-3`, with one fix in `mysql/Dockerfile`    |
| `screenshots/`                           | the numbered pictures used below                                               |

---

## Step 1: Start the cluster

My cluster was stopped, so first I ran `minikube start`. Then:

```powershell
minikube status
kubectl config use-context minikube
kubectl get nodes
kubectl get pods -n kube-system -l k8s-app=calico-node
```

- `minikube status`: all 3 nodes are `Running`.
- `kubectl config use-context minikube`: I make sure I'm the admin for this part.
- `kubectl get nodes`: the 3 nodes are `Ready`.
- `kubectl get pods ... calico-node`: Calico runs on all 3 nodes. I need it because without a network plugin that supports NetworkPolicy, the policy in this task would just do nothing.

![Cluster ready](screenshots/01-cluster-ready.png)

## Step 2: Build and load the `task3` images

Same as Task 2, the images are not on Docker Hub so I build them and load them into minikube. I keep the `task2` images, so I can go back to the old version if I need.

```powershell
docker build -t webapp-api:task3 ./webapp
docker build -t webapp-mysql:task3 ./mysql
minikube image load webapp-api:task3
minikube image load webapp-mysql:task3
minikube image ls | Select-String 'webapp'
```

Docker showed a warning `SecretsUsedInArgOrEnv` for the MySQL image, because its Dockerfile has default passwords in `ENV`. I think it's fine here, because in Kubernetes the passwords come from `mysql-secret` and replace those defaults.

![Build images](screenshots/03-build-images.png)

![Load images](screenshots/04-load-images.png)

`minikube image ls` only looks at the main node, but my MySQL Pods will run on `minikube-m02`, so I wanted to check that node too. I tried `docker images` there and it failed: the nodes don't run Docker, they run **containerd** (it's in the `CONTAINER-RUNTIME` column of `kubectl get nodes -o wide`). For containerd the command is `crictl`, and with it I can see both `task3` images on `minikube-m02`.

![Images on the worker node](screenshots/05-images-on-worker.png)

## Step 3: Create the user `dev-user`

I did this part in Git Bash because `openssl` comes with Git for Windows. I worked in the `user/` folder.

```bash
openssl genrsa -out dev-user.key 2048
MSYS_NO_PATHCONV=1 openssl req -new -key dev-user.key -out dev-user.csr -subj "/CN=dev-user/O=webapp-devs"
openssl req -in dev-user.csr -noout -subject
```

- `openssl genrsa`: makes the private key.
- `openssl req -new`: makes the signing request with user `dev-user` and group `webapp-devs`. Like in Task 1, Git Bash changes `/CN=...` into a Windows path, so I put `MSYS_NO_PATHCONV=1` in front.
- `openssl req -noout -subject`: checks what is inside: `CN=dev-user, O=webapp-devs`.

![Key and CSR](screenshots/06-openssl-key-csr.png)

The first thing I did after this was add `user/dev-user.key` to `.gitignore`. Anyone who has this key can log in as `dev-user`, so it should never go to GitHub.

Then I wrote `csr.yaml`. The `request` field is the CSR file in base64 on one line (`base64 -w0 dev-user.csr`), `signerName` is `kubernetes.io/kube-apiserver-client` and the usage is `client auth`. I also set `expirationSeconds` to 30 days.

```bash
kubectl apply -f csr.yaml
kubectl get csr dev-user
kubectl certificate approve dev-user
kubectl get csr dev-user
kubectl get csr dev-user -o jsonpath='{.status.certificate}' | base64 -d > dev-user.crt
openssl x509 -in dev-user.crt -noout -subject -issuer -enddate
```

- After `apply` the CSR is `Pending`. After `certificate approve` (as admin) it is `Approved,Issued`.
- The signed certificate is in `.status.certificate` in base64, so I decode it into `dev-user.crt`.
- `openssl x509`: the certificate is for `CN=dev-user, O=webapp-devs`, signed by `minikubeCA`, and it ends on Jan 1 2027 (30 days).

![CSR approved](screenshots/07-csr-approve.png)

## Step 4: Give the user rights (as admin)

`rbac.yaml` has 4 objects:

- **Role `webapp-developer`** in `webapp-stack`: everything on pods, services, configmaps, secrets, PVCs, deployments, replicasets, networkpolicies and ingresses. `get` on `pods/log`, `get, create` on `pods/exec`, `pods/attach` and `pods/portforward`, and only reading for events and endpoints.
- **RoleBinding `webapp-developer-binding`**: gives that Role to `kind: User`, `name: dev-user`.
- **ClusterRole `pv-manager`**: everything on `persistentvolumes`.
- **ClusterRoleBinding `pv-manager-binding`**: gives it to `dev-user`.

Some things I had to find out while writing it:

- Pods, secrets and the other core objects have `apiGroups: [""]`. Deployments are in `apps`, and NetworkPolicy and Ingress are in `networking.k8s.io`. `kubectl api-resources` shows the group of everything.
- In my cluster `api-resources` shows two `networkpolicies`: the normal one from `networking.k8s.io` and one from `crd.projectcalico.org`, which is Calico's own. The task uses the normal one.
- `dev-user` needs rights on Secrets, because Helm saves every release as a Secret in the namespace.

```powershell
kubectl api-resources | Select-String 'networkpolicies|ingresses|deployments'
kubectl apply -f rbac.yaml
kubectl auth can-i create deployments -n webapp-stack --as dev-user
kubectl auth can-i create secrets -n webapp-stack --as dev-user
kubectl auth can-i create persistentvolumes --as dev-user
kubectl auth can-i get nodes --as dev-user
kubectl auth can-i get pods -n default --as dev-user
```

`--as dev-user` lets the admin ask "what would happen if dev-user did this". Deployments, secrets and PVs are `yes`. Nodes and Pods in another namespace are `no`.

![RBAC](screenshots/08-rbac.png)

## Step 5: Add the user to my kubeconfig

A context is cluster + user + default namespace, so I need 4 commands: `set-cluster`, `set-credentials`, `set-context` and `use-context`. I used `--embed-certs=true`, so the certificates are copied inside the kubeconfig and it doesn't depend on where the files are.

```powershell
$SERVER = kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'; $SERVER
kubectl config set-cluster k8s-lab --server=$SERVER --certificate-authority="$env:USERPROFILE\.minikube\ca.crt" --embed-certs=true
kubectl config set-credentials dev-user --client-certificate=dev-user.crt --client-key=dev-user.key --embed-certs=true
kubectl config set-context dev-user@k8s-lab --cluster=k8s-lab --user=dev-user --namespace=webapp-stack
kubectl config use-context dev-user@k8s-lab
kubectl config get-contexts
kubectl auth whoami
kubectl get nodes
```

All the `config` commands said OK, and `get-contexts` showed `dev-user@k8s-lab` as the current one. But `kubectl auth whoami` didn't work:

```
Unable to connect to the server: dial tcp [::1]:8080: connectex: No connection could be made because the target machine actively refused it.
```

![kubeconfig, first try](screenshots/09-kubeconfig.png)

### Why `localhost:8080`?

I never wrote port 8080 anywhere, so this was strange. kubectl goes to `localhost:8080` when it has no server address at all. So I printed the server of every cluster in my kubeconfig:

```powershell
kubectl config view -o jsonpath='{range .clusters[*]}{.name}{" => "}{.cluster.server}{"\n"}{end}'
```

`minikube` had `https://127.0.0.1:63431`, but `k8s-lab` had nothing. The first line had printed the right address, but `$SERVER` was empty by the time `set-cluster` ran, so `--server=` got an empty value. kubectl doesn't give an error for that, it just saves the cluster without a server.

### Fix

I read the address again and ran `set-cluster` again. This time I added `--context minikube` to the first command. Now my current context is `dev-user@k8s-lab`, and `--minify` only shows the current context, so without it I would read the broken `k8s-lab` again.

```powershell
$SERVER = kubectl --context minikube config view --minify -o jsonpath='{.clusters[0].cluster.server}'
echo $SERVER
kubectl config set-cluster k8s-lab --server=$SERVER --certificate-authority="$env:USERPROFILE\.minikube\ca.crt" --embed-certs=true
kubectl auth whoami
kubectl get nodes
kubectl get pods
```

Now `whoami` says `dev-user` with group `webapp-devs`, `get nodes` is `Forbidden` (good, the user should not see nodes) and `get pods` works in `webapp-stack`. At this point the Task 2 Pods were still running there, I removed them later in Step 7.

![kubeconfig fixed](screenshots/10-fix-empty-server.png)

From here I worked as `dev-user`, and I only used `--context minikube` for admin things.

## Step 6: Write the Helm chart

The task says not to `kubectl apply` these files, because Helm has to create them itself. So I started the chart and removed the example templates:

```powershell
helm version
helm create webapp-stack
Remove-Item -Recurse webapp-stack\templates\*
Get-ChildItem webapp-stack
```

![helm create](screenshots/11-helm-create.png)

Then I wrote my own templates, starting from my Task 2 files and changing what the task asks:

**secret.yaml**: one new key, `replication-password`.

**configmap.yaml**: I removed `MYSQL_HOST` and added `MYSQL_WRITE_HOST: mysql-write` and `MYSQL_READ_HOST: mysql-read`, the names of the two new Services.

**pv-pvc.yaml**: the same as Task 2, only the sizes come from `values.yaml` now.

**mysql-write.yaml**: this is my old `mysql` file, renamed:

- labels `app: mysql` and `role: write`, in the Pod and in the selectors.
- `MYSQL_ROLE=source`, `MYSQL_REPL_USER=repl`, and `MYSQL_REPL_PASSWORD` from the Secret.
- the PVC mounted with `subPath: write`, so this server only sees the `write/` folder.
- The Service selector also needs `role: write`. Both MySQL Deployments have `app: mysql`, so with only that label the `mysql-write` Service would also send traffic to the read servers, and writes fail there.

**mysql-read.yaml**: new file, 2 replicas, labels `app: mysql` and `role: read`:

- `MYSQL_ROLE=replica` and `MYSQL_SOURCE_HOST=mysql-write`, so the replica finds the write server by its Service name.
- No `APP_DB_*` variables, the replicas copy the database from the write server.
- `POD_NAME` and `POD_IP` come from the Pod itself with `fieldRef` (Downward API). The image uses `POD_IP` to make a different server ID for each replica.
- The PVC mounted with `subPathExpr: read/$(POD_NAME)`. This was the part I had to think about the most. Two MySQL servers can't use the same data folder, but both read Pods come from one Deployment, so they have exactly the same spec. A normal `subPath` would give them the same folder. With `subPathExpr` each Pod gets `read/<its own name>`. `$(POD_NAME)` is Kubernetes syntax, not Helm, so Helm doesn't touch it.

All three MySQL Pods use the same PV, and the PV has `nodeAffinity` to `minikube-m02`, so all of them have to run on that node.

**webapp.yaml**: only the image changed, to `webapp-api:task3`. The ConfigMap goes in with `envFrom`, so the new keys arrive without changing anything else.

**networkpolicy.yaml**: `podSelector` `app: mysql` (so both write and read), `policyTypes: [Ingress]`. When a Pod is selected by a policy like this, every incoming connection is blocked except the ones in the rules. My rule allows TCP 3306 from Pods with `app: webapp-api` or `app: mysql`. Two items under one `from:` means OR. The `app: mysql` part is needed because the read servers connect to the write server for replication.

**ingress.yaml**: same as Task 2.

In `values.yaml` I put the things the task wants as variables, and used them in the templates like `{{ .Values.app.replicaCount }}`:

| Value                                                                       | Default                                                        |
| --------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `app.replicaCount` / `mysql.write.replicaCount` / `mysql.read.replicaCount` | `2` / `1` / `2`                                                |
| `app.image`, `mysql.write.image`, `mysql.read.image`                        | `webapp-api:task3`, `webapp-mysql:task3`, `webapp-mysql:task3` |
| `storage.pv.size` / `storage.pvc.size`                                      | `2Gi` / `2Gi`                                                  |

I also wrote a short `NOTES.txt`. Helm shows it after the install.

Then I checked the chart before installing it:

```powershell
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack | Select-String '^kind:|^  name:'
helm template webapp webapp-stack -n webapp-stack | kubectl apply --dry-run=server -f -
```

- `helm lint`: no errors, only the info that an icon is recommended.
- `helm template`: shows the YAML that Helm would create. I filtered it to see the kinds and names, all 12 objects are there.
- `--dry-run=server`: sends the YAML to the API server to check it, but doesn't create anything.

![lint and template](screenshots/12-helm-lint-template.png)

In the dry run some objects say `configured` or `unchanged` and not `created`. The Task 2 objects with the same names were still in the namespace. That is exactly what the task warns about: Helm won't install over objects it didn't create. So next I had to remove them.

## Step 7: Remove the Task 2 objects

The task puts this in Step 1, but I did it here, right before installing. When I ran the delete, nothing worked:

```
Unable to connect to the server: dial tcp 127.0.0.1:63431: connectex: No connection could be made because the target machine actively refused it.
```

From Task 2 I know `connection refused` on `127.0.0.1` usually means the cluster is stopped:

```powershell
minikube status
docker ps -a --filter name=minikube --format '{{.Names}}  {{.Status}}'
minikube start
```

All 3 nodes were `Stopped`, and the minikube containers were `Exited (130)` a few minutes before. My other Docker container (a postgres one) had been up for only 3 minutes, so Docker Desktop had restarted, and minikube runs inside Docker, so it stopped with it. `minikube start` brought it back.

![Cluster stopped and restarted](screenshots/02-cluster-stopped-restart.png)

Then the delete, as admin (`minikube start` had switched the context back to `minikube`):

```powershell
kubectl config current-context
kubectl delete -n webapp-stack ingress/webapp-ingress deploy/webapp-api deploy/mysql svc/webapp-api svc/mysql configmap/webapp-config secret/mysql-secret pvc/mysql-pvc
kubectl delete pv mysql-pv
minikube ssh -n minikube-m02 -- sudo rm -rf /data/webapp-mysql
minikube ssh -n minikube-m02 -- ls -la /data
kubectl get all,pvc,cm,secret -n webapp-stack
```

- I deleted the old MySQL folder too, because the new write server has to start with an empty folder. MySQL only creates the database and users on the first start (I learned this in Task 2).
- I kept the namespace. Only `kube-root-ca.crt` is left in it, and Kubernetes puts that one in every namespace.

![Task 2 removed](screenshots/02b-remove-task2.png)

### The restart also broke `dev-user`

With the Docker driver on Windows, minikube gives the API server a random port on my laptop, and after a restart it gets a new one. `minikube start` updates its own `minikube` cluster in the kubeconfig, but it doesn't know about my `k8s-lab`. So `dev-user` was still going to the old port: `63431`, and the new one was `51967`.

```powershell
kubectl config use-context dev-user@k8s-lab
kubectl auth whoami
kubectl config view -o jsonpath='{range .clusters[*]}{.name}{" => "}{.cluster.server}{"\n"}{end}'
$SERVER = kubectl --context minikube config view --minify -o jsonpath='{.clusters[0].cluster.server}'
kubectl config set-cluster k8s-lab --server=$SERVER
kubectl auth whoami
minikube ssh -n minikube-m02 -- sudo crictl images | Select-String 'task3'
```

`set-cluster` only changes what I give it, so the CA inside stays. After that `whoami` worked again. I also checked that the `task3` images were still on `minikube-m02` after the restart, and they were.

![Fix port after restart](screenshots/13-fix-port-after-restart.png)

## Step 8: Install the chart as `dev-user`

```powershell
kubectl config current-context
helm install webapp ./webapp-stack -n webapp-stack
kubectl get pods -n webapp-stack -o wide
```

The install worked and Helm printed my `NOTES.txt`. All 3 MySQL Pods went to `minikube-m02` because of the PV `nodeAffinity`.

![helm install](screenshots/14-helm-install.png)

```powershell
kubectl rollout status deploy/mysql-write -n webapp-stack --timeout=300s
kubectl rollout status deploy/mysql-read -n webapp-stack --timeout=300s
kubectl rollout status deploy/webapp-api -n webapp-stack --timeout=300s
kubectl get pods -n webapp-stack -o wide
```

Everything rolled out and all Pods were `1/1 Running`. But every MySQL Pod had `RESTARTS 1`, also `mysql-write`. The task only says a read replica may restart once, if it starts before the write server is ready. The write server has no reason to restart.

![Pods running, but restarted](screenshots/15-pods-running.png)

## The problem I ran into: the MySQL setup never ran

### What I saw

In Task 2 I wrote down that a new Pod with `RESTARTS` above 0 means I should read `--previous` before anything else. So I did that this time:

```powershell
kubectl get pods -n webapp-stack
kubectl logs deploy/mysql-write -n webapp-stack --previous --tail=5
kubectl exec -n webapp-stack deploy/mysql-write -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SHOW DATABASES; SELECT user FROM mysql.user;"'
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SHOW REPLICA STATUS\G"'
kubectl exec -n webapp-stack deploy/mysql-write -- ls -l /docker-entrypoint-initdb.d/
```

The previous container's log:

```
/docker-entrypoint-initdb.d/01-setup.sh: line 12: mysql_note: command not found
/docker-entrypoint-initdb.d/01-setup.sh: line 13: docker_process_sql: command not found
```

I knew this error, it's the second error from Task 2. Then I checked how bad it was:

- `mysql-write` had no `webapp` database and no `webapp` or `repl` user, only the default MySQL ones.
- `SHOW REPLICA STATUS` on `mysql-read` printed nothing, so replication was never set up.
- The script in the image is `-rwxr-xr-x`, so it is executable.

![Init failed](screenshots/16-issue-restarts-init-failed.png)

The Pods were `Ready` the whole time. The readiness probe only does `mysqladmin ping`, which checks that MySQL answers, not that the database is there. Without looking at the restarts I would have missed it.

### The cause

It's the same as in Task 2. The MySQL entrypoint sources `.sh` files that are not executable, and then `mysql_note` and `docker_process_sql` exist. If the file is executable, it runs it as a separate program and those functions don't exist. Docker on Windows copies files into the image as executable (755). The script failed, the container stopped, and on the restart MySQL saw a folder that wasn't empty anymore, so it skipped the setup and just started.

In Task 2 I fixed this in `task-session-2/mysql/Dockerfile`, but `task-session-3` has its own `mysql` folder without my fix, so I got the bug again. The line endings were OK this time, because the `.gitattributes` I added after Task 2 keeps `.sh` files as LF.

### Fix, part 1: the Dockerfile

I copied `mysql/` and `webapp/` into my `Task-3` folder (the task wants all files I used in here anyway) and changed the `COPY` line in `mysql/Dockerfile`, like in Task 2:

```dockerfile
COPY --chmod=644 initdb/01-setup.sh /docker-entrypoint-initdb.d/01-setup.sh
```

```powershell
Select-String -Path mysql\Dockerfile -Pattern 'COPY'
docker build -t webapp-mysql:task3 ./mysql
docker run --rm --entrypoint ls webapp-mysql:task3 -l /docker-entrypoint-initdb.d/
```

Inside the new image the script is `-rw-r--r--`.

![Rebuild image](screenshots/17-fix-rebuild-image.png)

### Fix, part 2: start with an empty folder again

The data folder already had the half-done MySQL files, so I had to empty it again. In Task 2 I made the mistake of deleting the folder while the old Pod was maybe still stopping, so this time I waited until the MySQL Pods were really gone:

```powershell
helm uninstall webapp -n webapp-stack
kubectl wait --for=delete pod -l app=mysql -n webapp-stack --timeout=120s
kubectl get pods -n webapp-stack
minikube ssh -n minikube-m02 -- sudo ls /data/webapp-mysql /data/webapp-mysql/read
minikube ssh -n minikube-m02 -- sudo rm -rf /data/webapp-mysql
minikube ssh -n minikube-m02 -- ls /data
```

The `ls` before deleting was a nice surprise: `write/` and `read/`, and inside `read/` one folder for each read Pod with the Pod name. So `subPathExpr` did what I wanted.

![Uninstall and wipe](screenshots/18-fix-uninstall-wipe.png)

### Fix, part 3: get the new image into minikube

The new image has the same tag `task3`, and minikube can keep the old one with that tag. So I removed it from minikube first and loaded it again:

```powershell
docker images webapp-mysql:task3
minikube image rm webapp-mysql:task3
minikube image load webapp-mysql:task3
minikube ssh -n minikube-m02 -- sudo crictl images | Select-String 'webapp-mysql'
docker image inspect webapp-mysql:task3 --format '{{.Id}}'
minikube ssh -n minikube-m02 -- sudo crictl inspecti -o go-template --template '{{.status.id}}' webapp-mysql:task3
```

I wanted to compare the ID in Docker with the ID on the node, but they are different (`85321e...` and `861ca5...`). At first that confused me. Then I saw the same thing with `webapp-api` in Step 2: Docker showed `2527cae...` but the node showed `7753a0fa...`, and both numbers are in the build output, one as the "manifest list" and one as the "config". So Docker and containerd just show different IDs for the same image. The better check is the old ID on the node against the new one: it was `4479a5744f...` before and `861ca5899e...` now, so the node has the new image.

![Reload image](screenshots/19-fix-reload-image.png)

### Fix, part 4: install again

```powershell
kubectl config current-context
helm install webapp ./webapp-stack -n webapp-stack
kubectl rollout status deploy/mysql-write -n webapp-stack --timeout=300s
kubectl rollout status deploy/mysql-read -n webapp-stack --timeout=300s
kubectl rollout status deploy/webapp-api -n webapp-stack --timeout=300s
kubectl get pods -n webapp-stack -o wide
```

This time all Pods have `RESTARTS 0`.

![Reinstall](screenshots/20-fix-reinstall.png)

And the logs show the setup really ran:

```powershell
kubectl exec -n webapp-stack deploy/mysql-write -- ls -l /docker-entrypoint-initdb.d/
kubectl logs deploy/mysql-write -n webapp-stack | Select-String 'Role:|01-setup'
kubectl logs deploy/mysql-read -n webapp-stack | Select-String 'Role:|Replica I/O thread|Replica SQL thread|replication'
```

- The script is `-rw-r--r--` inside the Pod.
- The log says `sourcing /docker-entrypoint-initdb.d/01-setup.sh`. Before it said `running`, which was the whole problem.
- The write server says `Role: source (write). Creating database 'webapp', users and tables`.
- The read server says `Role: replica (read)` and later `connected to source 'repl@mysql-write:3306' ... Starting GTID-based replication`.

There is also a MySQL warning about `--relay-log` and the hostname changing. Every read Pod has its own folder named after the Pod, and a new Pod gets a new empty folder and copies everything from the write server again, so I don't think it's a problem here.

![Fix verified](screenshots/21-fix-verified-logs.png)

## Step 9: Open the app

`dev-user` has no rights in the `ingress-nginx` namespace, so I ran the port-forward as admin in a second terminal and left it open:

```powershell
kubectl --context minikube port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

Then I opened <http://localhost:8080>. The page shows which app Pod answered, the image version `task3`, and which MySQL write server and read server it used. When I refresh, the app Pod and the read server change, because the Services balance between the Pods.

![App in the browser](screenshots/v11-app-in-browser.png)

## Step 10: Check that everything is correct

Everything here is as `dev-user`, except 10.4 which needs the admin.

### 10.1 Who am I and what can I do

```powershell
kubectl auth whoami
kubectl auth can-i create ingresses -n webapp-stack
kubectl auth can-i create persistentvolumes
kubectl get nodes
helm list -n webapp-stack
```

`dev-user` in group `webapp-devs`. Ingresses and PVs are `yes`, nodes are `Forbidden`. The release `webapp` is `deployed` with app version `task3`.

![Identity, rights, release](screenshots/v01-04-identity-rights-release.png)

### 10.2 The objects, replicas and images

```powershell
kubectl get deploy,svc,pvc,secret,configmap,ingress,networkpolicy -n webapp-stack
kubectl get deploy -n webapp-stack -o wide
```

3 Deployments, 3 Services, `mysql-pvc` is `Bound`, `mysql-secret` has 4 keys now, and `webapp-config`, `webapp-ingress` and `mysql-allow-app` are there. There is also a Secret `sh.helm.release.v1.webapp.v1` that I didn't write. That is the one Helm saves the release in, and the reason `dev-user` needs rights on Secrets. `webapp-api` is `2/2`, `mysql-write` `1/1`, `mysql-read` `2/2`, all with `task3` images.

![Objects and replicas](screenshots/v05-06-objects-replicas.png)

### 10.3 Replication

```powershell
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SHOW REPLICA STATUS\G"' | Select-String 'Source_Host|Source_User|Replica_IO_Running|Replica_SQL_Running|Last_IO_Error|Seconds_Behind'
```

`Source_Host: mysql-write`, `Source_User: repl`, `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes` and `Seconds_Behind_Source: 0`. The full output is very long, so I filtered the lines I need.

![Replication](screenshots/v08-replication.png)

### 10.4 The folders on the node (admin)

```powershell
kubectl --context minikube get pods -n webapp-stack -l role=read
minikube ssh -n minikube-m02 -- ls /data/webapp-mysql /data/webapp-mysql/read
```

`read` and `write`, and in `read/` the two folders have the same names as the two read Pods.

![Folders](screenshots/v07-folders-admin.png)

### 10.5 The replica is read-only, and the app config

```powershell
kubectl exec -n webapp-stack deploy/mysql-read -- sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "CREATE DATABASE test"'
kubectl exec -n webapp-stack deploy/webapp-api -- env | Select-String 'MYSQL|APP_'
```

- `CREATE DATABASE` on the replica gives `ERROR 1290 ... --super-read-only`, even for root. Good, nobody can write there by mistake.
- The app has `MYSQL_WRITE_HOST=mysql-write` and `MYSQL_READ_HOST=mysql-read`, and no `MYSQL_HOST`.
- There are also many variables like `MYSQL_WRITE_PORT_3306_TCP_ADDR` that I didn't set. Kubernetes makes them for every Service (I saw this in Task 2 with `MYSQL_PORT`). This time there is no Service called `mysql`, so there is no `MYSQL_PORT` from Kubernetes, and the app gets `MYSQL_PORT=3306` from my ConfigMap.

![Read-only and app env](screenshots/v09-10-readonly-appenv.png)

### 10.6 The API

```powershell
curl.exe -s http://localhost:8080/api/info
```

`"version":"task3"`, `write_host: mysql-write`, `read_host: mysql-read`, the write server has `read_only: 0` and the read server `read_only: 1`.

![api/info](screenshots/v11-api-info.png)

Then write a message and read it back. The task has a tip for Windows to write the JSON with `\"`, so I tried that first:

```powershell
curl.exe -s -X POST http://localhost:8080/api/messages -H "Content-Type: application/json" -d '{\"author\":\"student\",\"content\":\"hello from task 3\"}'
```

The app answered `JSON decode error`. That tip is for the old Windows PowerShell 5.1, which breaks quotes when it calls programs like `curl.exe`, so there you have to add the backslashes. I checked my version: PowerShell 7.7, which passes the quotes correctly, so my backslashes went to the server as they are and the JSON was wrong. With normal JSON it worked:

```powershell
$PSVersionTable.PSVersion.ToString(); $PSNativeCommandArgumentPassing
curl.exe -s -X POST http://localhost:8080/api/messages -H "Content-Type: application/json" -d '{"author":"student","content":"hello from task 3"}'
curl.exe -s http://localhost:8080/api/messages
curl.exe -s http://localhost:8080/api/messages
```

- The POST gives `id` 3 and `written_to: mysql-write-...`.
- I ran the GET two times. My message is in both answers, and `served_by` is a different read Pod each time. So the message was written on the write server and both read servers already had it. That shows replication works with real data, not only in `SHOW REPLICA STATUS`.

![Write and read](screenshots/v12-write-read.png)

### 10.7 The NetworkPolicy

```powershell
kubectl exec -n webapp-stack deploy/webapp-api -- python -c "import socket; socket.create_connection(('mysql-write', 3306), 3); print('connected')"
kubectl run nettest -n webapp-stack --rm -i --restart=Never --image=busybox:1.36 -- nc -zv -w 3 mysql-write 3306
kubectl run nettest2 -n webapp-stack --rm -i --restart=Never --image=busybox:1.36 -- nc -zv -w 3 webapp-api 80
```

- From the app Pod: `connected`.
- From a busybox Pod without labels: `Connection timed out`.
- A timeout alone could also mean that DNS or the network is broken, so I ran the same kind of busybox Pod against `webapp-api` on port 80, and that was `open`. Same Pod, same network, only MySQL is closed, so it is the NetworkPolicy.
- I used `-i` and not `-it` from the task, because I only need the output. The `couldn't attach to pod` warning in the second test is because the Pod was already finished when kubectl tried to attach, so it showed the logs instead.

![NetworkPolicy](screenshots/v13-14-networkpolicy.png)

### 10.8 Change a value with Helm

```powershell
helm upgrade webapp ./webapp-stack -n webapp-stack --set app.replicaCount=3
kubectl rollout status deploy/webapp-api -n webapp-stack --timeout=120s
kubectl get deploy webapp-api -n webapp-stack
helm history webapp -n webapp-stack
helm rollback webapp 1 -n webapp-stack
kubectl rollout status deploy/webapp-api -n webapp-stack --timeout=120s
kubectl get deploy webapp-api -n webapp-stack
helm history webapp -n webapp-stack
```

- `--set app.replicaCount=3` changes one value without editing `values.yaml`. `webapp-api` goes to `3/3`.
- `helm history` shows revision 1 (install) and 2 (upgrade).
- `helm rollback webapp 1` goes back to the values of revision 1, so `2/2` again. The rollback doesn't delete revision 2, it makes a new revision 3 "Rollback to 1".

![Helm upgrade and rollback](screenshots/v15-helm-upgrade-rollback.png)

---

## What I take from this

- This time I didn't ignore `RESTARTS 1`, and that is how I found the broken setup. The Pods were `Running` and `Ready` the whole time.
- When a course folder has its own copy of the files, a fix I made in an older task is not there. I should check the Dockerfile for the Windows problems before building.
- A Kubernetes user is just a name in a certificate. RBAC decides what that name can do, and a Role can't cover things without a namespace, like PVs or nodes.
- Helm needs rights on Secrets, because it keeps the release in a Secret.
- `subPathExpr` with the Pod name is an easy way to give every Pod of one Deployment its own folder.
- With minikube on Docker Desktop, a restart gives the API server a new port, and my own clusters in the kubeconfig (like `k8s-lab`) have to be updated by hand.
- If kubectl tries `localhost:8080`, the cluster in the context has no server address.
- Tips for "Windows PowerShell" don't always work in PowerShell 7.

## Commands I kept using

```powershell
kubectl config current-context                                   # am I dev-user or admin?
kubectl --context minikube <command>                             # one admin command without switching
kubectl auth can-i <verb> <resource> --as dev-user               # check RBAC as admin
kubectl logs deploy/mysql-write -n webapp-stack --previous       # logs of the container before the restart
kubectl config view -o jsonpath='{range .clusters[*]}{.name}{" => "}{.cluster.server}{"\n"}{end}'
helm template webapp webapp-stack -n webapp-stack                # see the YAML before installing
helm history webapp -n webapp-stack
```
