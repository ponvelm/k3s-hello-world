# k3s + Nginx "Hello World" — CI/CD Coding Challenge

This repo satisfies all three parts of the challenge:

1. `ansible/install_k3s.yml` — installs a single-node k3s cluster (latest stable) plus dependencies.
2. `k8s/nginx-hello-world.yaml` — Deployment + Service + ConfigMap serving a static "Hello World" page via Nginx.
3. `.github/workflows/main.yml` — GitHub Actions pipeline that applies the manifest to k3s on every push to `main`.

## Part 1 — Install k3s

On the target Linux machine (or from a control node via SSH):

```bash
cd ansible

# Remote host (edit inventory.ini with your server's IP/user first)
ansible-playbook -i inventory.ini install_k3s.yml --ask-become-pass

# OR run directly on the machine you want to install k3s on
ansible-playbook install_k3s.yml -i "localhost," -c local --ask-become-pass
```

What it does:
- Installs prerequisites (`curl`, `ca-certificates`, `open-iscsi`/`iscsi-initiator-utils`).
- Installs k3s via the official `get.k3s.io` install script (always pulls latest stable).
- Waits for the node to report `Ready`.
- Enables and starts the `k3s` systemd service.
- Fetches `/etc/rancher/k3s/k3s.yaml` back to `ansible/fetched-kubeconfig/kubeconfig.yaml`.

**Verify the cluster:**
```bash
sudo k3s kubectl get nodes
sudo k3s kubectl get pods -A
```

## Part 2 — Deploy the app manually (optional sanity check)

```bash
export KUBECONFIG=ansible/fetched-kubeconfig/kubeconfig.yaml
kubectl apply -f k8s/nginx-hello-world.yaml
kubectl get pods -l app=hello-world-nginx
```

Then visit `http://<server-ip>:30080` in a browser — you should see "Hello World".

## Part 3 — Set up the CI/CD pipeline

1. Push this repo to GitHub.
2. On the k3s host, get a base64 copy of the kubeconfig (with the server address
   updated from `127.0.0.1` to the node's real IP, since GitHub Actions runs
   off-host):
   ```bash
   sed -i 's/127.0.0.1/YOUR_SERVER_IP/' ansible/fetched-kubeconfig/kubeconfig.yaml
   base64 -w 0 ansible/fetched-kubeconfig/kubeconfig.yaml
   ```
3. In your GitHub repo: **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `KUBE_CONFIG`
   - Value: the base64 string from step 2
4. Push a change under `k8s/` to `main` — the **Deploy to k3s** workflow runs
   automatically, applies the manifest, and waits for the rollout to finish.

> Note: your k3s API server (port 6443) needs to be reachable from GitHub's
> hosted runners, or you'll need a self-hosted runner on your own network
> (common for private/home-lab clusters). If the cluster isn't publicly
> reachable, switch `runs-on: ubuntu-latest` to a self-hosted runner instead.

## Recording checklist (for the video deliverable)

Record a single take (OBS Studio or Loom) showing, in order:
1. `ansible-playbook install_k3s.yml ...` running to completion.
2. `kubectl get nodes` showing the node `Ready`.
3. `git push` triggering the GitHub Actions run (show the Actions tab going green).
4. The pipeline logs applying the manifest and completing rollout status.
5. Opening `http://<server-ip>:30080` in a browser showing "Hello World".

Upload the recording to Google Drive/Dropbox and share the link, or attach the file directly.

## Notes on secrets handling

- The kubeconfig is **never** committed to the repo (`fetched-kubeconfig/` is git-ignored).
- It's stored only as an encrypted GitHub Actions secret (`KUBE_CONFIG`), decoded at runtime into an ephemeral runner file that's discarded when the job ends.
- For production use, prefer a scoped ServiceAccount token with RBAC limited to the target namespace rather than the full cluster-admin kubeconfig used here for simplicity.
GitHub Actions test - July 24, 2026
