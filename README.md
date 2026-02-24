# 🧹 KubeJanitor: Automated Cleanup for Kubernetes Resources

Do you find your Kubernetes cluster gradually filling up with redundant resources? Manually identifying and cleaning them can take hours—or even days. **KubeJanitor** streamlines this process, efficiently removing unnecessary resources and saving you valuable time.

With regular cleanup operations, KubeJanitor can clean up terminating namespaces, though this requires **cluster-scope permissions**. Beyond simply identifying idle resources, KubeJanitor intelligently detects resources that may not appear unused at first glance but no longer serve any purpose.

For instance:

* If you deploy two applications but only use one, KubeJanitor can automatically detect and remove the unnecessary pods based on each application’s resource history.
* It can also identify main applications that aren’t receiving traffic and clean up unused pods.

You can configure an **expiration time** for resources or rely on the default settings. For cleanup based on actual resource consumption, set the `cleanupPolicy` to `moderate`.

---

## 🔹 Why Use KubeJanitor

* **Prevent idle resources from lingering** – Resources kept for future use may be forgotten, and some might contain sensitive data. KubeJanitor ensures these are safely removed.
* **Clean pending pods** – If pods are pending and you have no plans to scale, KubeJanitor can remove them when `cleanupPolicy` is set to `moderate`.
* **Flexible backup** – Set `backup: true` to store resource YAML files in the `/kubejanitor/` directory before deletion, ensuring nothing is lost.

---

## ⚡ Cleanup Policy

| Policy       | Behavior                                                                                                                                        |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Low**      | Cleans idle resources and terminating namespaces.                                                                                               |
| **Moderate** | Cleans resources that aren’t actively serving users, even if they appear in use. Requires **metrics-server** for resource consumption tracking. |

---

## 📌 Usage Example

```yaml
apiVersion: kubejanitor.kubefit.com/v1
kind: ResourceCleaner
metadata:
  name: resourcecleaner-sample
spec:
  resources:
    include:
      - name: Service
        namespace: default
        backup: false
      - name: Pod
        namespace: default
        backup: false
    exclude:
      - name: Namespace
        namespace: kube-system
        backup: false
    backup: true
    backupDir: kubejanitor    
  schedule: "@every 1m"
  operation: CLEANUP
  cleanupPolicy: low
```

**Notes:**

* `include` and `exclude` allow you to select resources to target; leaving them empty makes KubeJanitor operate cluster-wide.
* `schedule` sets the reconciliation interval for cleanup.
* `operation` can be either `CLEANUP` (automatic deletion) or `SERVE` (manual deletion via the UI).
* `cleanupPolicy: low` performs basic cleanup; `moderate` performs deeper checks on resources that may appear in use.

**Backup:**

* Set `backup: true` to save resource YAML files under `<backupDir>/<resourceGroup><resourceName>`.
* If no directory is specified, the default `kubejanitor` directory is used.

**Installing Metrics Server for Moderate Policy:**

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.5.0/components.yaml
```

---

## 🛠️ Running KubeJanitor

### Build & Install

```bash
make build
make install
```

### Run Controller

```bash
make run
```

> **Tip:** Running `make install run` executes installation and controller start in one step.

### Modifying API Definitions

* Generate updated CRDs and manifests:

```bash
make manifests
```

* Check all available Make targets:

```bash
make --help
```

---

## 🔮 Planned Features

* Track deleted resources
* Cloud backups for deleted resources
* Reapply deleted resources easily
* Enhanced features via advanced `cleanupPolicy`

---

## 💡 Summary

KubeJanitor helps you:

* Reduce unnecessary resource usage in production clusters
* Avoid repetitive cleanup in development environments
* Prioritize resource creation while keeping your cluster tidy and secure

---

**License:** Apache License, Version 2.0
[Full license details](http://www.apache.org/licenses/LICENSE-2.0)
