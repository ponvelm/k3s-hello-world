# Step-by-Step Guide: k3s + Nginx "Hello World" CI/CD Challenge

This walks through every step in order, from a blank Linux machine to a working
pipeline. Anywhere you need to type your own value, it's called out as a
**FIELD TO FILL IN**.

---

## Before you start — what you need

| Item | Notes |
|---|---|
| A Linux machine (VM, cloud instance, home server) | Ubuntu/Debian or RHEL/CentOS. This is where k3s will run. |
| SSH access to that machine (if running remotely) | Or physical/console access if running the script directly on it. |
| A GitHub account | Free tier is fine. |
| `git` installed on your laptop | To push the repo. |
| `ansible` installed on your laptop (only if running the playbook remotely) | Not needed if you run the playbook locally on the target machine. |

---

## Step 0 (only if using AWS EC2): Launch and prepare the instance

If your Linux machine is a new AWS EC2 instance, do this before Step 1:

1. **Launch the instance:**
   - AMI: Ubuntu 22.04 or 24.04 (recommended — matches this guide's commands)
   - Instance type: `t3.small` minimum, `t3.medium` recommended
   - Key pair: create or select one, download the `.pem` file
2. **Security Group — open these inbound ports:**

   | Port | Purpose | Source |
   |---|---|---|
   | 22 | SSH | Your IP |
   | 6443 | k3s API server (GitHub Actions needs this) | `0.0.0.0/0` |
   | 30080 | NodePort (browser access to the app) | Your IP or `0.0.0.0/0` |

3. **Allocate an Elastic IP** and associate it with the instance. Without
   this, the public IP changes if you ever stop/start the instance, which
   would break your GitHub secret and browser URL.

   **FIELD TO FILL IN:** `FIELD_ELASTIC_IP` → your allocated Elastic IP —
   this becomes your `FIELD_SERVER_IP` everywhere else in this guide.

4. **Lock down the `.pem` key file permissions:**
   ```bash
   chmod 400 FIELD_PATH_TO_PEM_FILE
   ```
   **FIELD TO FILL IN:** `FIELD_PATH_TO_PEM_FILE` → path to the downloaded `.pem` file, e.g. `~/Downloads/my-key.pem`

5. **SSH username note:** Ubuntu AMIs use `ubuntu` as the SSH user; Amazon
   Linux AMIs use `ec2-user`. This is the `FIELD_SSH_USER` referenced in
   Step 2 below.

### AWS resources this creates (so you know what to clean up later)

| Resource | Created when | Billed even if idle? |
|---|---|---|
| EC2 instance | You launch it | Yes, per hour while **running** (stopped = no compute charge, but see EBS below) |
| EBS volume (root disk) | Auto-created with the instance | Yes, per GB-month, even while instance is **stopped** |
| Elastic IP | You allocate it | **Yes** if not associated with a running instance — this is the one people forget and get billed for |
| Security Group | You create it | No charge — free, but delete for tidiness |
| Key pair (.pem) | You create it | No charge |

Keep this table handy — the Cleanup section at the end tells you exactly how to remove each of these.

---

## Step 1: Get the project onto your machine

1. Unzip/copy the `k3s-hello-world` folder I gave you onto your laptop.
2. Open a terminal and `cd` into it:
   ```bash
   cd k3s-hello-world
   ```
3. Turn it into a git repo and create a matching **empty** repo on GitHub
   (github.com → New repository → name it, e.g. `k3s-hello-world` → don't
   initialize with a README):
   ```bash
   git init
   git add .
   git commit -m "Initial commit: k3s install, manifest, pipeline"
   git branch -M main
   git remote add origin https://github.com/FIELD_YOUR_GITHUB_USERNAME/FIELD_YOUR_REPO_NAME.git
   git push -u origin main
   ```

   **FIELDS TO FILL IN:**
   - `FIELD_YOUR_GITHUB_USERNAME` → your GitHub username
   - `FIELD_YOUR_REPO_NAME` → the repo name you created (e.g. `k3s-hello-world`)

---

## Step 2: Decide how you'll run the Ansible playbook

**Option A — Run it directly on the target Linux machine** (simplest, good for a single VM/home server):
```bash
cd ansible
ansible-playbook install_k3s.yml -i "localhost," -c local --ask-become-pass
```
You'll be prompted for the machine's `sudo` password — that's the
**BECOME PASSWORD** field, typed interactively, not written in any file.

**Option B — Run it remotely from your laptop over SSH** (control node → target server):

1. Open `ansible/inventory.ini` and edit these fields:
   ```ini
   [k3s_server]
   k3s-node ansible_host=FIELD_SERVER_IP ansible_user=FIELD_SSH_USER ansible_ssh_private_key_file=FIELD_PATH_TO_SSH_KEY
   ```

   **FIELDS TO FILL IN:**
   - `FIELD_SERVER_IP` → the target machine's IP address or hostname (e.g. `192.168.1.50`)
   - `FIELD_SSH_USER` → the SSH username on that machine (e.g. `ubuntu`, `root`)
   - `FIELD_PATH_TO_SSH_KEY` → path to your private key (e.g. `~/.ssh/id_rsa`)

2. Run it:
   ```bash
   ansible-playbook -i inventory.ini install_k3s.yml --ask-become-pass
   ```

Either way, once it finishes it prints the k3s version and fetches the
kubeconfig to `ansible/fetched-kubeconfig/kubeconfig.yaml`.

---

## Step 3: Verify k3s is running

On the target machine (or via SSH):
```bash
sudo k3s kubectl get nodes
```
You should see one node with status `Ready`. **This is a good moment to
start your screen recording if you haven't already**, or replay this step
on camera.

---

## Step 4: Deploy the app manually once, to sanity-check it

```bash
export KUBECONFIG=ansible/fetched-kubeconfig/kubeconfig.yaml
kubectl apply -f k8s/nginx-hello-world.yaml
kubectl get pods -l app=hello-world-nginx
```
Wait until pods show `Running`. Then open a browser to:
```
http://FIELD_SERVER_IP:30080
```
**FIELD TO FILL IN:**
- `FIELD_SERVER_IP` → same server IP as before (or `localhost` if running on your own machine)

You should see the "Hello World" page. This confirms the manifest works
before you wire up the pipeline.

---

## Step 5: Prepare the kubeconfig for GitHub Actions

GitHub's runners are off-host, so the kubeconfig must point to the real
server IP, not `127.0.0.1`.

```bash
sed -i 's/127.0.0.1/FIELD_SERVER_IP/' ansible/fetched-kubeconfig/kubeconfig.yaml
base64 -w 0 ansible/fetched-kubeconfig/kubeconfig.yaml
```
**FIELD TO FILL IN:**
- `FIELD_SERVER_IP` → same server IP as before

Copy the long base64 string that gets printed — you'll paste it in Step 6.

> **Important:** if your k3s machine is behind a home router/NAT/firewall
> and port `6443` isn't reachable from the internet, GitHub's hosted
> runners won't be able to reach it. In that case use a **self-hosted
> runner** instead (see the note at the end of this guide).

---

## Step 6: Add the kubeconfig as a GitHub secret

1. Go to your repo on GitHub → **Settings** → **Secrets and variables** →
   **Actions** → **New repository secret**.
2. Fill in:
   - **Name:** `KUBE_CONFIG` (must match exactly — the workflow file
     already expects this name, no field to change there)
   - **Value:** paste the base64 string from Step 5

   **FIELD TO FILL IN:**
   - The secret **value** → the base64 output from Step 5 (paste it in the GitHub UI, not into any file)

---

## Step 7: Trigger the pipeline

Make a small change to trigger it — e.g. edit a comment in the manifest:
```bash
echo "# triggering pipeline" >> k8s/nginx-hello-world.yaml
git add k8s/nginx-hello-world.yaml
git commit -m "Trigger deployment pipeline"
git push
```

Go to your repo's **Actions** tab on GitHub. You should see the **Deploy to
k3s** workflow start automatically, run through `kubectl apply`, and finish
green with a rollout status check.

---

## Step 8: Confirm the deployed app

Refresh `http://FIELD_SERVER_IP:30080` in your browser — same "Hello
World" page, now deployed by the pipeline rather than manually.

---

## Recording checklist

Capture one continuous take (OBS Studio or Loom) showing:
1. The Ansible playbook running to completion (Step 2).
2. `kubectl get nodes` showing `Ready` (Step 3).
3. `git push` triggering the run, and the Actions tab going green (Step 7).
4. The pipeline logs applying the manifest and finishing rollout.
5. The browser showing "Hello World" at the end (Step 8).

Upload the video to Google Drive/Dropbox and share the link, or attach the
file directly as your submission.

---

## Full list of fields you'll fill in (quick reference)

| Field | Where | Example |
|---|---|---|
| GitHub username | `git remote add origin` command | `johndoe` |
| GitHub repo name | `git remote add origin` command | `k3s-hello-world` |
| Sudo/become password | typed interactively when running the playbook | (not stored anywhere) |
| Server IP/hostname (EC2: your Elastic IP) | `inventory.ini`, browser URL, `sed` command | `192.168.1.50` or EC2 Elastic IP |
| SSH username | `inventory.ini` | `ubuntu` (Ubuntu AMI) or `ec2-user` (Amazon Linux) |
| Path to SSH private key | `inventory.ini` | `~/.ssh/id_rsa` or EC2 `.pem` file path |
| GitHub Actions secret name | GitHub UI | `KUBE_CONFIG` (fixed, don't change) |
| GitHub Actions secret value | GitHub UI | base64 output from Step 5 |
| (EC2 only) Security Group inbound rules | AWS Console | ports 22, 6443, 30080 open |
| (EC2 only) Elastic IP | AWS Console | associated with the instance |

---

## If your cluster isn't reachable from GitHub's runners

If port 6443 on your k3s machine isn't publicly reachable, install a
self-hosted GitHub Actions runner on your own network (or on the k3s
machine itself), then change one line in
`.github/workflows/main.yml`:
```yaml
runs-on: self-hosted
```
No other changes needed — the rest of the pipeline works the same way.

---

## Cleanup — delete everything after you're done (avoid surprise charges)

Do this once you've recorded your video and submitted the challenge. Delete
in this order (some resources can't be removed until the one before it is
gone).

### 1. Terminate the EC2 instance
- AWS Console → **EC2** → **Instances** → select your instance → **Instance state** → **Terminate instance**
- Terminating (not just stopping) also deletes the attached root EBS volume automatically, as long as "Delete on termination" was left checked (the default).
- Confirm the instance status shows **Terminated**, not just **Stopped** — a stopped instance still incurs EBS storage charges.

### 2. Release the Elastic IP
- AWS Console → **EC2** → **Elastic IPs**
- Select your IP → **Actions** → **Release Elastic IP addresses**
- **This step matters most** — AWS charges for an allocated Elastic IP the moment it's no longer attached to a running instance, even if you're not using it.

### 3. Delete the Security Group (optional, but tidy)
- AWS Console → **EC2** → **Security Groups**
- Select the one you created for this project → **Actions** → **Delete security group**
- (Not billed, but good hygiene — AWS accounts accumulate clutter otherwise.)

### 4. Delete the Key Pair (optional)
- AWS Console → **EC2** → **Key Pairs** → select it → **Actions** → **Delete**
- Not billed, but delete if you won't reuse it. Keep your local `.pem` file only if you plan to relaunch a similar setup later.

### 5. Double-check nothing is still running
- AWS Console → **Billing** → **Bills**, or the **Cost Explorer**, to confirm no ongoing EC2/EBS/Elastic IP charges.
- AWS Console → top-right region selector — repeat the checks above in **every region** you might have launched resources in, since the console only shows one region at a time.

### 6. Clean up GitHub (no cost, but good practice)
- Delete the `KUBE_CONFIG` secret from your repo's **Settings → Secrets and variables → Actions** if you're done with the project, since it grants cluster access.
- Optionally delete or archive the GitHub repo itself.

Once steps 1–2 are done, you should have **no ongoing AWS charges** from this exercise.
