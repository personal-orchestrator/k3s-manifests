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

### chore-tracker
The girls' chore skill (plan: `docs/plans/chore-tracker.md` in the `.github` repository). Before its first deploy:
```bash
sudo mkdir -p /var/lib/chore-tracker/backup        # on homeserver; outside the vault on purpose
kubectl --kubeconfig ~/.kube/homeserver.yaml -n personal-orchestrator create secret generic chore-tracker-secrets \
  --from-literal=GROQ_API_KEY=... --from-literal=ALEXA_SKILL_ID=amzn1.ask.skill.... --from-literal=API_TOKEN=...
  # with Story 4b, also: --from-literal=HA_WEBHOOK_URL=http://192.168.50.242:8123/api/webhook/<id>
kubectl --kubeconfig ~/.kube/homeserver.yaml -n personal-orchestrator create secret generic chore-tracker-kids \
  --from-file=kids.yaml          # names, birth dates, weekly_goals: never in git (format in the chore-tracker README)
```
The image is built in the `chore-tracker` repository and loaded like the others; it carries `config/catalogue.yaml`
(chores, points, the family's goals), so a catalogue change is a rebuild, import and restart. The Funnel ingress
serves `/alexa` only, at `https://chore-tracker.<tailnet>.ts.net/alexa`, the endpoint for the Alexa developer
console; check that `curl -X POST <that URL> -d '{}'` gets the app's 400. `/standings` is
`http://chore-tracker.personal-orchestrator.svc.cluster.local/standings` inside the cluster.

To change a key, patch it in place so the others stay:
`kubectl ... patch secret chore-tracker-secrets --type merge -p '{"stringData":{"KEY":"value"}}'`. To change
`kids.yaml` (new goals), delete and recreate `chore-tracker-kids` from the file. Then
`kubectl ... rollout restart deploy/chore-tracker` (the app reads both at startup). For Story 1's session with the
girls, log what Alexa heard with `kubectl ... set env deploy/chore-tracker LOG_LEVEL=DEBUG`, and remove it afterwards
with `kubectl ... set env deploy/chore-tracker LOG_LEVEL-`: a later `apply` does not remove it, and DEBUG writes the
girls' sentences to the pod log.

The nightly CronJob writes `/var/lib/chore-tracker/backup/chores-<date>.db`; adding that folder to the house backup
(`home-automation-k3s` `backup.yaml`) is a separate step.

### Two things to keep in mind
- The public name `ingestion.tailc4cbaa.ts.net` belongs to the Funnel proxy device, not to the operator. If an `ingestion`
  device already exists in the tailnet when a proxy registers, even an offline one, the new one becomes `ingestion-1`.
  So to move the Ingress elsewhere, delete it first while its operator still runs (that removes the device).
- Never run a second operator with the `tailscale/operator` identity (e.g. the laptop's `local-edge`): two copies fight over it.
