# Week 5 Lab: Infrastructure as Code with OpenTofu

## What you'll be able to do after this lab

- Explain what Infrastructure as Code is, and why a reviewed, versioned file beats a sequence of commands typed by hand
- Explain why this course uses OpenTofu, and what that choice does and does not change for you
- Install OpenTofu and initialize a working directory with a provider
- Rebuild last week's Kubernetes stack (web app, database, storage, configuration, secrets) as OpenTofu resources
- Read a plan before approving it, and explain what `apply` does with it
- Show what happens when someone changes the cluster by hand behind OpenTofu's back
- Explain what OpenTofu's state file is, and why it needs the same protection as `.env`

Last week ended with a folder of YAML files that a tool generated, that you patched by hand, and that you applied with `kubectl`. Nothing recorded why those files looked the way they did, and nothing would stop the next change from being another one-off command. This week the same two services get rebuilt as code that OpenTofu applies. It is the same app, the same Postgres, and the same `localhost:8080`. What changes is how the infrastructure is described and how changes get made to it.

Everything runs against your own k3s cluster. There is no cloud account, no login, and no billing involved, and OpenTofu keeps its records in a local file.

---

## Quick Reference: Terms You'll See in This Lab

| Term | What it means |
| --- | --- |
| **Infrastructure as Code (IaC)** | Describing infrastructure in files that a tool reads and applies, so the files are the record of what exists and why. |
| **OpenTofu** | An open source tool, maintained under the Linux Foundation as a fork of Terraform, that reads those files and makes the real infrastructure match them. The command is `tofu`. |
| **HCL** | The configuration language that `.tf` files are written in. |
| **Provider** | A plugin that teaches OpenTofu how to talk to one kind of system. The Kubernetes provider talks to your k3s cluster the way `kubectl` does. |
| **Resource** | One block in a `.tf` file describing one object that should exist, such as a Deployment or a Secret. |
| **Variable** | An input to the configuration, defined once and referenced by name. Real values come from `terraform.tfvars`. |
| **Output** | A value OpenTofu prints after an apply, for a person or another tool to use. |
| **State** | A file where OpenTofu records what it created and what it believes exists. It compares your files, the state, and the cluster to decide what to change. |
| **Plan** | A preview of what OpenTofu would change, produced without changing anything. |
| **Apply** | Carrying out a plan. |
| **Drift** | When the real infrastructure no longer matches the configuration, usually because someone changed it by hand. |
| **Idempotent** | Running an operation twice leaves the same result as running it once. A second `tofu apply` with no file changes does nothing. |
| **`sensitive = true`** | Hides a value from OpenTofu's screen output. It does not remove the value from the state file. |
| **`depends_on`** | Forces OpenTofu to create one resource after another when nothing in the configuration already implies that order. |

---

## Before You Begin

Pick up where Week 4 left off. SSH or reconnect through VS Code, then confirm the cluster is still up:

```
kubectl get nodes
```

You should see your VM with a status of `Ready`. If `kubectl` reports a permission error that mentions `/etc/rancher/k3s/k3s.yaml`, run `export KUBECONFIG=$HOME/.kube/config` in this terminal, the same fix as Week 4 Step 1. OpenTofu reads `~/.kube/config` directly, so this only matters for `kubectl`.

If last week's `kubectl port-forward` is still running in another terminal, stop it with `Ctrl+C`. It is about to lose the Service it points at.

Create a new Google Doc for Week 5, same as previous weeks.

> **Discussion Q1:** Last week you applied a folder of YAML with `kubectl apply -f .`. This week you will describe the same objects in a different language and apply them with `tofu apply`. Before reading further, write down what you think OpenTofu does that `kubectl apply` does not.

---

## Part 1: What IaC Means, and Why OpenTofu

Infrastructure as Code means the description of your infrastructure lives in files that a tool reads, instead of in the memory of whoever last typed a command. The files go into Git, so changes get reviewed in pull requests like application code, and the history shows who changed what and when.

Terraform made this workflow popular. In August 2023, HashiCorp moved Terraform from the MPL 2.0 open source license to the Business Source License (BSL). The Terraform CLI is still free to download and run, and a class running it on personal VMs would never have owed anyone anything. What the BSL restricts is narrower and commercial, mainly offering a product that competes with HashiCorp's own. In response, a group of contributors forked the last MPL-licensed version under the Linux Foundation and kept it under the original license. That fork is OpenTofu.

This course uses OpenTofu because the course keeps every tool open source and free of licensing questions, and not because Terraform would have cost anything here. The two share the same language, the same workflow, and mostly the same providers, so what you learn this week transfers directly. Where Terraform's command is `terraform`, OpenTofu's is `tofu`. The OpenTofu documentation is at https://opentofu.org/docs/.

> **Discussion Q2:** If the Terraform CLI is still free for what this class does with it, why does the license it ships under matter at all?

---

## Part 2: Install OpenTofu

```
curl --proto '=https' --tlsv1.2 -fsSL https://get.opentofu.org/install-opentofu.sh -o install-opentofu.sh
chmod +x install-opentofu.sh
sudo ./install-opentofu.sh --install-method deb
rm install-opentofu.sh
```

The script adds OpenTofu's apt repository and installs the package for your VM's CPU architecture. If you want to read it before running it with `sudo`, `less install-opentofu.sh` right after the download is a good habit for any script you run this way.

Verify:

```
tofu version
```

You should see a line starting with `OpenTofu v1.`.

---

## Part 3: Secrets First, Same Order as Every Week

The ignore rule exists before the file it protects does. This week there are two kinds of file to protect: your variable values, and OpenTofu's state file.

### Step 1: `.gitignore` first

From your repo root:

```
cd ~/inet4031-<your-username>
cat >> .gitignore << 'EOF'
week-5/terraform.tfvars
week-5/*.tfstate
week-5/*.tfstate.*
week-5/.terraform/
EOF
git add .gitignore
git commit -m "chore: ignore week 5 secrets and state before they exist"
git push origin master
```

The state entries matter as much as the `.tfvars` entry. Part 8 shows why. `.terraform.lock.hcl` is deliberately not ignored, you will commit it.

### Step 2: Create the example and real files

```
mkdir -p week-5
cd week-5
cat > terraform.tfvars.example << 'EOF'
postgres_user     = "replace-me"
postgres_password = "replace-me"
postgres_db       = "replace-me"
flask_secret_key  = "replace-me"
EOF
cp terraform.tfvars.example terraform.tfvars
```

Fill in real values in `terraform.tfvars`. `postgres_user` and `postgres_db` can be the same simple names as last week, like `incident_app` and `incidents`. Generate the other two:

```
python3 -c "import secrets; print(secrets.token_hex(16))"
```

Run that twice, once for each. Your database volume is brand new this week, so you can reuse last week's values or use fresh ones, either works. Keep the double quotes around every value.

Restrict who can read the file:

```
chmod 600 terraform.tfvars
```

### Step 3: Verify the rule works

```
cd ..
git check-ignore -v week-5/terraform.tfvars
```

**Take a screenshot of `git check-ignore -v week-5/terraform.tfvars` confirming the ignore rule works, and add it to your Google Doc.**

---

## Part 4: Write the Configuration

OpenTofu reads every `.tf` file in a directory as one configuration. Splitting it into several files is for people, not for the tool. Every command in this Part runs from inside `week-5/`, and the `cat > file << 'EOF'` commands write into whatever directory you are in, so check where you are first:

```
cd ~/inet4031-<your-username>/week-5
pwd
```

### Step 1: The provider

```
cat > providers.tf << 'EOF'
terraform {
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 3.0"
    }
  }
}

provider "kubernetes" {
  config_path = "~/.kube/config"
}
EOF
```

- The block is named `terraform` for compatibility with the language OpenTofu inherited. Do not rename it.
- `~> 3.0` means any 3.x release of the provider. After `tofu init`, a lock file pins the exact version.
- `config_path` is set explicitly so the result does not depend on which environment variables happen to be set in your shell. That dependency was behind last week's `KUBECONFIG` confusion.

### Step 2: The variables

```
cat > variables.tf << 'EOF'
variable "postgres_user" {
  type        = string
  description = "Postgres username the app connects as"

  validation {
    condition     = var.postgres_user != "replace-me"
    error_message = "Set postgres_user in terraform.tfvars, it is still the replace-me placeholder."
  }
}

variable "postgres_password" {
  type        = string
  description = "Postgres password for that user"
  sensitive   = true

  validation {
    condition     = var.postgres_password != "replace-me" && length(var.postgres_password) >= 16
    error_message = "Set postgres_password in terraform.tfvars to a real value of at least 16 characters, not the replace-me placeholder."
  }
}

variable "postgres_db" {
  type        = string
  description = "Name of the Postgres database the app uses"

  validation {
    condition     = var.postgres_db != "replace-me"
    error_message = "Set postgres_db in terraform.tfvars, it is still the replace-me placeholder."
  }
}

variable "flask_secret_key" {
  type        = string
  description = "Secret key Flask uses to sign session cookies"
  sensitive   = true

  validation {
    condition     = var.flask_secret_key != "replace-me" && length(var.flask_secret_key) >= 16
    error_message = "Set flask_secret_key in terraform.tfvars to a real value of at least 16 characters, not the replace-me placeholder."
  }
}
EOF
```

Two things to notice. `sensitive = true` hides those two values in OpenTofu's output. The `validation` blocks refuse to proceed while a value is still the `replace-me` placeholder or too short to be a real secret, which catches the "forgot to fill it in" mistake before anything touches the cluster.

### Step 3: Configuration and secrets

```
cat > config.tf << 'EOF'
resource "kubernetes_config_map_v1" "app_config" {
  metadata {
    name = "app-config"
  }

  data = {
    POSTGRES_USER = var.postgres_user
    POSTGRES_DB   = var.postgres_db
  }
}

resource "kubernetes_secret_v1" "app_secrets" {
  metadata {
    name = "app-secrets"
  }

  data = {
    POSTGRES_PASSWORD = var.postgres_password
    FLASK_SECRET_KEY  = var.flask_secret_key
  }
}
EOF
```

This is the split you made by hand in Week 4 Step 4: a username and a database name are ordinary configuration, a password and a signing key are secrets. This time it is the starting point instead of a repair.

### Step 4: The database

```
cat > db.tf << 'EOF'
resource "kubernetes_persistent_volume_claim_v1" "db_data" {
  metadata {
    name = "db-data"
  }

  spec {
    access_modes = ["ReadWriteOnce"]

    resources {
      requests = {
        storage = "1Gi"
      }
    }
  }

  # k3s only creates the volume once a pod uses the claim, so do not wait for it to bind here.
  wait_until_bound = false
}

resource "kubernetes_deployment_v1" "db" {
  metadata {
    name   = "db"
    labels = { app = "db" }
  }

  spec {
    replicas = 1

    strategy {
      type = "Recreate"
    }

    selector {
      match_labels = { app = "db" }
    }

    template {
      metadata {
        labels = { app = "db" }
      }

      spec {
        container {
          name  = "db"
          image = "postgres:16"

          port {
            container_port = 5432
          }

          env_from {
            config_map_ref {
              name = kubernetes_config_map_v1.app_config.metadata[0].name
            }
          }

          env {
            name = "POSTGRES_PASSWORD"

            value_from {
              secret_key_ref {
                name = kubernetes_secret_v1.app_secrets.metadata[0].name
                key  = "POSTGRES_PASSWORD"
              }
            }
          }

          volume_mount {
            name       = "db-data"
            mount_path = "/var/lib/postgresql/data"
          }

          readiness_probe {
            exec {
              command = ["sh", "-c", "pg_isready -U $POSTGRES_USER -d $POSTGRES_DB"]
            }

            initial_delay_seconds = 5
            period_seconds        = 5
            timeout_seconds       = 5
          }
        }

        volume {
          name = "db-data"

          persistent_volume_claim {
            claim_name = kubernetes_persistent_volume_claim_v1.db_data.metadata[0].name
          }
        }
      }
    }
  }
}

resource "kubernetes_service_v1" "db" {
  metadata {
    name = "db"
  }

  spec {
    selector = { app = "db" }

    port {
      port        = 5432
      target_port = 5432
    }
  }
}
EOF
```

Compare this with last week's generated YAML, a few choices were made on purpose:

- **`wait_until_bound = false`.** By default OpenTofu waits for the claim to bind, and k3s does not create the volume until a pod uses the claim. Without this line the apply would wait five minutes and then fail.
- **`strategy` set to `Recreate`.** When the database Deployment changes, the old pod stops completely before the new one starts. Two Postgres processes sharing one data directory is how databases get corrupted.
- **The password comes from the Secret by key, and the user and database name come from the ConfigMap.** The database does not receive `FLASK_SECRET_KEY` at all, it has no use for it.
- **`readiness_probe`.** This is what stands in for Compose's `healthcheck`. Kubernetes only counts the pod as ready once `pg_isready` succeeds.
- **No `db-service.yaml` to write by hand.** The Service is just another resource here, so there is nothing to forget.

### Step 5: The web app

```
cat > web.tf << 'EOF'
resource "kubernetes_deployment_v1" "web" {
  metadata {
    name   = "web"
    labels = { app = "web" }
  }

  spec {
    replicas = 1

    selector {
      match_labels = { app = "web" }
    }

    template {
      metadata {
        labels = { app = "web" }
      }

      spec {
        container {
          name              = "web"
          image             = "docker.io/library/week-4-web:latest"
          image_pull_policy = "IfNotPresent"

          port {
            container_port = 5000
          }

          env_from {
            config_map_ref {
              name = kubernetes_config_map_v1.app_config.metadata[0].name
            }
          }

          env {
            name = "POSTGRES_PASSWORD"

            value_from {
              secret_key_ref {
                name = kubernetes_secret_v1.app_secrets.metadata[0].name
                key  = "POSTGRES_PASSWORD"
              }
            }
          }

          env {
            name = "FLASK_SECRET_KEY"

            value_from {
              secret_key_ref {
                name = kubernetes_secret_v1.app_secrets.metadata[0].name
                key  = "FLASK_SECRET_KEY"
              }
            }
          }

          readiness_probe {
            exec {
              command = ["python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:5000')"]
            }

            initial_delay_seconds = 5
            period_seconds        = 10
            timeout_seconds       = 5
          }
        }
      }
    }
  }

  # web does not reference anything from the db Deployment, so state the order explicitly.
  depends_on = [kubernetes_deployment_v1.db]
}

resource "kubernetes_service_v1" "web" {
  metadata {
    name = "web"
  }

  spec {
    selector = { app = "web" }

    port {
      port        = 8080
      target_port = 5000
    }
  }
}
EOF
```

The Service maps port 8080 to the container's 5000, exactly as last week's generated `web-service.yaml` did, so the port-forward command at the end is unchanged. The image is the one you imported into k3s last week, and `image_pull_policy = "IfNotPresent"` keeps Kubernetes from looking for it on Docker Hub.

> **Discussion Q3:** `web.tf` never says "create the Secret first," yet OpenTofu creates it before the Deployment. How does it know? And why did `web` still need an explicit `depends_on` for `db`, when the Secret did not?

### Step 6: An output

```
cat > outputs.tf << 'EOF'
output "port_forward_command" {
  description = "Run this in a second terminal to reach the app at http://localhost:8080"
  value       = "kubectl port-forward --address 0.0.0.0 service/${kubernetes_service_v1.web.metadata[0].name} 8080:${kubernetes_service_v1.web.spec[0].port[0].port}"
}
EOF
```

### Step 7: Initialize, format, and validate

```
tofu init
tofu fmt
tofu validate
```

`tofu init` downloads the Kubernetes provider into `.terraform/` (the folder you already gitignored) and writes `.terraform.lock.hcl`. `tofu fmt` rewrites your files into the standard layout and prints the names of any it changed, it may print nothing. `tofu validate` checks the configuration against the provider's schema without touching the cluster, and should end with `Success! The configuration is valid.`

If `validate` reports an unsupported argument or block, the file named in the error has a typo, most often a missing or extra brace from copying. Fix it there and run it again.

Stay in `week-5/` for Parts 5 through 8.

---

## Part 5: Clear Out Last Week's Deployment

OpenTofu manages what it created. It does not know about the objects you created with `kubectl` last week, and it is about to create objects with the same names (`web`, `db`, `db-data`), which would fail with "already exists." So last week's objects have to go first.

### Step 1: Make sure the image is still in k3s

```
sudo k3s ctr images ls | grep -i week-4-web
```

You should see `docker.io/library/week-4-web:latest`. If nothing prints, for example because you reinstalled k3s since last week, import it again:

```
docker save week-4-web:latest -o web-image.tar
sudo k3s ctr images import web-image.tar
rm web-image.tar
```

If `docker images` no longer shows `week-4-web` either, run `docker compose build web` from your `week-4/` folder first, then come back here and repeat the commands above.

### Step 2: See what is there

```
kubectl get deploy,svc,pvc,configmap,secret
```

### Step 3: Remove it by name

```
kubectl delete deployment web db --ignore-not-found
kubectl delete service web db --ignore-not-found
kubectl delete pvc db-data --ignore-not-found
kubectl delete configmap env --ignore-not-found
kubectl delete secret db-credentials --ignore-not-found
```

The Deployments go first so their pods release the volume before the claim is deleted. This is deliberately destructive: removing the claim removes the database volume, and with it any tickets from last week. `--ignore-not-found` just keeps the commands quiet if an object is already gone.

### Step 4: Confirm it is empty

```
kubectl get deploy,svc,pvc,pv,configmap,secret
```

Only `service/kubernetes` and `configmap/kube-root-ca.crt` should remain, they belong to the cluster itself. If a PersistentVolume is still listed, wait a few seconds and run it again, k3s deletes the volume shortly after the claim.

**Take a screenshot of that output showing only the two cluster defaults, and add it to your Google Doc.**

> **Discussion Q4:** You deleted last week's objects and rebuilt them, which also deleted the database volume. OpenTofu can instead adopt existing objects with `tofu import`. When would adopting be worth the extra work, and when is rebuilding the better call?

---

## Part 6: Plan, Apply, and Reach the App

### Step 1: Plan

```
tofu plan
```

Read it before doing anything else. Lines starting with `+` are objects OpenTofu would create, and values from your sensitive variables show as `(sensitive value)`. The summary at the bottom should read `Plan: 7 to add, 0 to change, 0 to destroy.` Nothing has changed on the cluster yet.

If the plan stops with `Invalid value for variable` and one of the messages you wrote in `variables.tf`, a value in `terraform.tfvars` is still the placeholder or too short. Fix the file and run the plan again.

**Take a screenshot of the plan summary line, and add it to your Google Doc.**

> **Discussion Q5:** `tofu plan` changed nothing on your cluster. What is the value of a separate preview step, and what would you look for in a plan before approving it against a production database?

### Step 2: Apply

```
tofu apply
```

OpenTofu shows the same plan again and waits. Type `yes` to approve. The apply does not return until each Deployment reports ready, `db` first and then `web`, so expect it to sit for a minute or two. It should finish with `Apply complete! Resources: 7 added, 0 changed, 0 destroyed.` and print the `port_forward_command` output.

**Take a screenshot of the `Apply complete!` line, and add it to your Google Doc.**

> **⚠️ If the apply seems stuck on `web` for more than two or three minutes,** open a second terminal and run `kubectl get pods`. A `web` pod in `ImagePullBackOff` means the image is not in k3s, go back to Part 5 Step 1. OpenTofu gives up after ten minutes with an error, and running `tofu apply` again picks up where it stopped.

### Step 3: Check the pods

```
kubectl get pods
```

Both pods should be `Running` and `1/1`.

**Take a screenshot of `kubectl get pods`, and add it to your Google Doc.**

> **⚠️ If you ever change `postgres_password` after this first apply,** `web` will start failing with `password authentication failed`. Postgres only reads that password when its data directory is first created, so the database keeps the old one. With no data worth keeping, `tofu destroy` followed by `tofu apply` rebuilds everything, including a fresh volume.

### Step 4: Reach the app

The Services are only reachable from inside the cluster, so you need a port-forward to get to the app from your laptop. OpenTofu works out the exact command for you, but it does not run it. There are two steps.

**1. Print the command.**

```
tofu output -raw port_forward_command; echo
```

The `; echo` only adds a line break. `-raw` prints no trailing newline, so without it your shell prompt lands on the end of the command, and copying that whole line gives you a broken port argument. It should print this:

```
kubectl port-forward --address 0.0.0.0 service/web 8080:8080
```

**2. Run it.** Copy that command, only the command and not your prompt, and run it in this terminal:

```
kubectl port-forward --address 0.0.0.0 service/web 8080:8080
```

You should see `Forwarding from 0.0.0.0:8080 -> 5000`. This is the same command as Week 4 Step 6, including the reasons for `8080:8080` and `--address 0.0.0.0`. It stays in the foreground and does not give your prompt back, so leave it running and open a **second terminal** for everything else, starting with:

```
cd ~/inet4031-<your-username>/week-5
```

**3. Open `http://localhost:8080`** on your own computer and create a ticket.

**Take a screenshot of the app loading in your browser at `http://localhost:8080`, and add it to your Google Doc.**

> **⚠️ If the port-forward fails with `address already in use`,** something else holds port 8080. Check for an old port-forward still running in another terminal, or a Compose stack that was never stopped, with `sudo ss -ltnp | grep 8080`.

---

## Part 7: Change It Two Ways

### Step 1: Change it through the code

In `week-5/`, change the web app to two replicas:

```
sed -i 's/replicas = 1/replicas = 2/' web.tf
tofu plan
```

The plan should show one object changing in place (`~`) and nothing else, `Plan: 0 to add, 1 to change, 0 to destroy.` Apply it, then look at the pods:

```
tofu apply
kubectl get pods
```

You should see two `web` pods.

### Step 2: Run the plan again

```
tofu plan
```

It should report `No changes. Your infrastructure matches the configuration.` Running the same plan twice and getting nothing the second time is idempotency.

**Take a screenshot of the `No changes` message, and add it to your Google Doc.**

### Step 3: Change it behind OpenTofu's back

```
kubectl scale deployment web --replicas=3
tofu plan
```

OpenTofu notices that the real cluster no longer matches its records, and proposes to put it back, replicas from 3 to 2. That mismatch is drift.

**Take a screenshot of the plan showing the replica change, and add it to your Google Doc.**

> **Discussion Q6:** After you scaled `web` by hand, OpenTofu proposed to undo it. Suppose someone fixes production at 2 a.m. with `kubectl`. What happens at the next `tofu apply`, and what should the team do about it?

Reconcile it, then return to a single replica through the code:

```
tofu apply
sed -i 's/replicas = 2/replicas = 1/' web.tf
tofu apply
```

Type `yes` at each prompt. Your file ends up with `replicas = 1`, which is what you commit later.

### Step 4: Does the data survive?

Make sure there is at least one ticket in the app, then restart the database:

```
kubectl rollout restart deployment db
kubectl rollout status deployment db
```

Because the Deployment uses the `Recreate` strategy, the old database pod is gone before the new one starts. Reload the app once the rollout finishes, your ticket should still be there, because the new pod mounted the same volume.

> **Discussion Q7:** The database survived `kubectl rollout restart` but would not survive `tofu destroy`. Why not? Name one thing you could add to the OpenTofu configuration, and one thing outside it, that would protect that data.

---

## Part 8: The State File

Everything OpenTofu knows about what it created lives in the state file. Look at it:

```
ls -la
tofu state list
```

You should see `terraform.tfstate` in the directory, and seven resources in the list. The state file also holds the values of those resources, including the Secret.

`sensitive = true` hid your password from the plan and apply output. It did not remove it from the state file. Check that for yourself, without printing the password:

```
grep -c "$(grep '^postgres_password' terraform.tfvars | cut -d '"' -f2)" terraform.tfstate
```

That prints how many lines of the state file contain your password. Anything above zero means it is sitting in the file in plain text. You can open `terraform.tfstate` in VS Code and search for it to see it directly, but do not screenshot that.

**Take a screenshot of the number that command prints, and add it to your Google Doc.**

This is why `*.tfstate` went into `.gitignore` back in Part 3, next to `terraform.tfvars`. The two files do different jobs, but they end up holding the same secrets.

> **Discussion Q8:** `sensitive = true` hid your password in the plan output but not in the state file. What does the flag actually protect against, and who benefits from it?

> **Discussion Q9:** Your state file lives on one VM and is gitignored. Describe two problems that creates once a team of four manages the same infrastructure.

### Security checkpoint

**Covered:**

- `terraform.tfvars` and the state file were gitignored before they existed, and `terraform.tfvars` is restricted to owner-only access
- Placeholder and too-short secrets are rejected before anything reaches the cluster
- Secrets and ordinary configuration are separate objects, and the database only receives the one secret it needs
- Both Services are cluster-internal, reachable from your laptop only through `kubectl port-forward`

**Not covered, worth knowing about:** the state file holds your secrets in plain text, and ignoring it in Git is protection against committing it, not against anyone who can read the VM's disk. Kubernetes Secrets are only base64 encoded unless the cluster is configured to encrypt them at rest. The `web` container still runs as `root`, neither Deployment has CPU or memory limits, there is no `NetworkPolicy`, and `postgres:16` is a floating tag, the same gaps as last week. None of this is urgent for a single-student VM, and all of it matters once the infrastructure is shared.

---

## Part 9: Document What You Built

Create `week-5/README.md`. From inside `week-5/`:

````
cat > README.md << 'EOF'
# Week 5, Infrastructure as Code with OpenTofu

## What this does
Defines the Week 4 stack (Flask web app, PostgreSQL, storage, configuration, and secrets) as OpenTofu resources on a local k3s cluster.

## Requirements
- OpenTofu
- A running k3s cluster and `~/.kube/config`
- The `week-4-web:latest` image imported into k3s (see Week 4)
- A `terraform.tfvars` file in `week-5/` (copy `terraform.tfvars.example` and fill in real values)

## Deploy
```
tofu init
tofu plan
tofu apply
```

## Verify
```
kubectl get pods
tofu output -raw port_forward_command
```
Run the command it prints, then visit http://localhost:8080 in a browser.

## Tear down
```
tofu destroy
```
This deletes the database volume along with everything else.

## Known limitation
`terraform.tfstate` holds the database password and the Flask secret key in plain text. It is gitignored, not encrypted.
EOF
````

---

## Part 10: Branch, Commit, and Open a Pull Request

Same workflow as Weeks 3 and 4. Run the blocks below one at a time and check the result of each before moving on, because a failure early on does not stop the commands that follow it. Go back to your repo root first, not still inside `week-5/`:

```
cd ~/inet4031-<your-username>
git checkout -b add-opentofu-config
git add week-5/*.tf week-5/terraform.tfvars.example week-5/.terraform.lock.hcl week-5/README.md
git status
```

`git add` should print nothing. Then read the list of staged files under `Changes to be committed`. You should see nine: the six `.tf` files, `terraform.tfvars.example`, `.terraform.lock.hcl`, and `README.md`. If `terraform.tfvars`, any `.tfstate` file, or anything under `.terraform/` appears, stop and sort that out before committing.

> **⚠️ If `git add` prints `fatal: pathspec ... did not match any files`,** nothing was staged at all, not even the files that do exist. Git refuses the whole command if any one path is wrong. The usual cause is a missing `week-5/README.md`, so check that Part 9 was done from inside `week-5/`, then run the `git add` again. If you skip this and carry on, `git commit` finds nothing to commit, the branch stays identical to `master`, and `gh pr create` fails with `No commits between master and add-opentofu-config`.

```
git commit -m "feat: define week 4 stack as opentofu resources"
```

The commit should report `9 files changed`. If it says `nothing to commit` instead, stop and go back to the `git add` step.

```
git push origin add-opentofu-config
gh pr create --fill
```

Review the diff yourself, then:

```
gh pr merge --merge --delete-branch
```

**Take a screenshot of your merged pull request on GitHub, and add it to your Google Doc.**

```
git checkout master
git pull origin master
git branch -d add-opentofu-config
```

> **Discussion Q10:** Counting the Dockerfile, the Compose file, last week's generated manifests, and this week's `.tf` files, you have described one application four ways. What does the OpenTofu version give you that the Kubernetes YAML did not?

---

## Deliverables

Screenshots showing:

1. `git check-ignore -v week-5/terraform.tfvars` confirming the ignore rule works
2. `kubectl get deploy,svc,pvc,pv,configmap,secret` after the cleanup, showing only the two cluster defaults
3. The `tofu plan` summary line (`7 to add`)
4. The `Apply complete!` line
5. `kubectl get pods` with both pods `Running`
6. The app loading in your browser at `http://localhost:8080`
7. `tofu plan` reporting `No changes`
8. `tofu plan` showing the replica change after you scaled `web` by hand
9. The number printed by the `grep -c` command against `terraform.tfstate`
10. Your merged pull request

Files that should exist in your repo:

- `week-5/providers.tf`
- `week-5/variables.tf`
- `week-5/config.tf`
- `week-5/db.tf`
- `week-5/web.tf`
- `week-5/outputs.tf`
- `week-5/terraform.tfvars.example`
- `week-5/.terraform.lock.hcl`
- `week-5/README.md`
- `.gitignore` (repo root, now also covering `week-5/terraform.tfvars`, the state files, and `week-5/.terraform/`)

Files that should **not** exist in your repo:

- `week-5/terraform.tfvars`
- `week-5/terraform.tfstate` or `week-5/terraform.tfstate.backup`
- `week-5/.terraform/`

Leave the stack running when you finish, you do not need to run `tofu destroy`.

Plus answers to all ten discussion questions above, submitted in your Google Doc via Canvas.

---

## Preparing for Next Week

Everything in this lab was applied by you, from one VM, with the records sitting in a file only you can read. That is fine for a class exercise, and it stops working when more than one person needs to change the same infrastructure, or when nobody is at a keyboard. Discussion Q9 points at that gap.

Next week has two parts. The first is GitHub Actions, so the checks you ran by hand this week, such as `tofu fmt` and `tofu validate`, can run automatically on every pull request instead of depending on someone remembering to run them. The second is observability: you will install Prometheus and Grafana on your cluster with Helm, which packages a many-part Kubernetes install into a chart you configure with a handful of values, and then use them to see what the cluster and your app are doing. Leave this week's stack running, so there is something to look at.
