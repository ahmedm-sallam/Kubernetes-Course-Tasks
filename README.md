<p align="center">
  <img src="images/kubernetes-logo.png" alt="Kubernetes logo" width="120">
</p>

<h1 align="center">Kubernetes Course Tasks</h1>

This repo is my practice for my Kubernetes learning journey. I'm following the Kubernetes course from the [MLOps MENA Community](https://github.com/MLOpsMENACommunity), and every task I finish goes here: the YAML files, what I ran, screenshots, and the problems I hit along the way.

Everything runs on a local 3-node minikube cluster on my Windows machine.

## Tasks

| Task | What I built | My solution |
|------|--------------|-------------|
| Task 1 | A page served by nginx, using an init container and a sidecar in the same Pod | [Task-1](Task-1/) |
| Task 2 | A FastAPI + MySQL guestbook with a ConfigMap, a Secret, a PV/PVC and an Ingress | [Task-2](Task-2/) |
| Task 3 | MySQL read replicas, a new user `dev-user` with RBAC, a NetworkPolicy, and everything in one Helm chart | [Task-3](Task-3/) |
| Task 5 | Probes, zero-downtime rolling updates, a PodDisruptionBudget, and GitOps with Argo CD (release, self-heal, `git revert` rollback, node drain) | [Task-5](Task-5/) |

The `task-session-*` folders are the original task descriptions and starter files from the course. The `Task-*` folders are my own work: the manifests, the README for each task, and the screenshots.

From Task 5 on, the app is deployed by Argo CD from a separate Git repo: [webapp-gitops](https://github.com/ahmedm-sallam/webapp-gitops).

## How each task folder is organized

- The YAML files I wrote (or the Helm chart)
- A README that explains the steps in simple words
- Screenshots of the commands and the results

If something went wrong, I wrote it down too. Some examples:

- Task 2: a MySQL `Access denied` error that took me a while to figure out.
- Task 3: the MySQL setup script that never ran, even though all Pods were `Ready`.
- Task 5: a forgotten test Pod that blocked `kubectl drain`, Argo CD saying `Healthy` before anything was deployed, and my antivirus blocking the Argo CD UI.

## Tools I use

- minikube (3 nodes)
- kubectl
- Helm
- Argo CD
- Docker
- Git Bash and PowerShell on Windows

## Note

I'm still learning, so some things may not be perfect. I'll keep adding the next tasks here as I go.
