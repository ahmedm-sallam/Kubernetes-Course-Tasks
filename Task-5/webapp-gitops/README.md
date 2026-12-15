# webapp-gitops

This is the GitOps repo for my guestbook app from the Kubernetes course (FastAPI + one MySQL write server + two MySQL read replicas). I don't run `helm install` for it anymore. Argo CD runs inside my minikube cluster, watches the `main` branch here, and makes the `webapp-stack` namespace look like what is in Git.

The full write-up with screenshots is in my course repo: [Kubernetes-Course-Tasks/Task-5](https://github.com/ahmedm-sallam/Kubernetes-Course-Tasks/tree/master/Task-5).

## What is in here

```text
webapp-gitops/
├── charts/
│   └── webapp-stack/          # my Helm chart from Task 3, plus probes, rolling update, preStop and a PDB
├── environments/
│   └── dev/
│       └── values.yaml        # only what is different for dev (image tag and readiness path)
└── argocd/
    └── application.yaml       # the Argo CD Application "webapp"
```

## How Argo CD uses it

1. I applied `argocd/application.yaml` one time with `kubectl apply`. That was the last `kubectl apply` for the app.
2. Argo CD clones this repo and runs `helm template` on `charts/webapp-stack`, with release name `webapp` and the extra values file `../../environments/dev/values.yaml`. The path is relative to the chart folder, that's why it starts with `../../`.
3. It applies the result to the `webapp-stack` namespace.
   - `prune: true`: if I remove something from Git, Argo CD deletes it from the cluster.
   - `selfHeal: true`: if I change something by hand with `kubectl`, Argo CD changes it back.

Because Argo CD applies the YAML itself, `helm list` shows nothing.

## How I release and roll back

To release, I change `environments/dev/values.yaml`, commit and push. This is how dev went from `task3` to `task5`:

```yaml
app:
  image:
    tag: task5
  readinessPath: /ready
```

To roll back, I run `git revert` on the release commit and push. The history keeps both the release and the rollback.

## Notes

- The Secret in the chart has the test passwords from the course. That's OK for practice, but with real passwords I would use Sealed Secrets or External Secrets and never put them in Git.
- Before pushing I check the chart locally:

  ```bash
  helm lint charts/webapp-stack -f environments/dev/values.yaml
  helm template webapp charts/webapp-stack -n webapp-stack -f environments/dev/values.yaml
  ```
