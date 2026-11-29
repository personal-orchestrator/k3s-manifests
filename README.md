# k3s-manifests
Infrastructure-as-code repository containing Kubernetes manifests, NATS deployments, and volume mappings for the local cluster.

## Environments
- `environments/local-edge`: the laptop cluster the stack started on (secrets generated from `.env.secrets`). Retired:
  don't apply it again (see below).
- `environments/homeserver`: the home server (Dell Wyse 5070, 192.168.50.242), which has run the stack since 2026-11-29.

### Deploying to the home server
The Tailscale operator is a Helm chart, so build with Helm enabled:
```bash
kubectl kustomize --enable-helm environments/homeserver | kubectl --kubeconfig ~/.kube/homeserver.yaml apply -f -
```
The images are built locally (`localhost/local/<service>:latest`, no registry), so every service's image has to be
imported on the server before its pod can start. Load a new build onto the server with:
```bash
podman save localhost/local/ingestion:latest | ssh homeserver sudo k3s ctr -n k8s.io images import -
kubectl --kubeconfig ~/.kube/homeserver.yaml -n personal-orchestrator rollout restart deploy/ingestion
```
Secrets are not in this repo and not generated for this environment; they were copied from the laptop cluster:
`personal-orchestrator/ingestion-secrets`, `ai-worker-secrets`, `google-token` and `tailscale/operator-oauth`,
plus `tailscale/operator` (the operator's own Tailscale identity, so it stays the same device).
Data is in `/var/lib/personal-orchestrator/data` on the server, as on the laptop.

### Two things to keep in mind
- The public name `ingestion.tailc4cbaa.ts.net` belongs to the Funnel proxy device, not to the operator. If an `ingestion`
  device already exists in the tailnet when a proxy registers, even an offline one, the new one becomes `ingestion-1`.
  So to move the Ingress elsewhere, delete it first while its operator still runs (that removes the device).
- Never run a second operator with the `tailscale/operator` identity (e.g. the laptop's `local-edge`): two copies fight over it.
