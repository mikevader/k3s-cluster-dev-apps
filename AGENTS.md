# AGENTS.md

GitOps manifests for the dev/test k3s cluster. Shared homelab conventions and the other repos: `~/Developer/projects/k3s-home/AGENTS.md`.

- ArgoCD Application pattern, mirroring `k3s-cluster-infra-apps`: each app is a Helm chart (`Chart.yaml`, `values.yaml`, `templates/`) or plain manifests, still in the older `cluster-*-apps/<app>/` folders.
