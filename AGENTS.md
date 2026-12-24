# homelab — agent guide

GitOps homelab: a single-node k3s cluster on a NixOS server, managed by Argo CD.
`readme.md` covers human bootstrap/install and upgrades; this file is the
operating context an agent needs to navigate safely. Current chart/app
versions live in the manifests (Renovate proposes bumps) — check files rather
than trusting memory.

## Layout

- `manifest.yaml` — root Argo CD `Application` (`argocd-manager`) that syncs
  everything under `apps/` recursively with prune + selfHeal.
- `apps/` — one file per concern (see map below). Most files are multi-doc:
  an Argo `Application` and/or plain manifests in the same file.
- `renovate.json` — automated dependency/chart update PRs.

| File | Contents |
|---|---|
| `kyverno.yaml` | Argo Application: kyverno + kyverno-policies charts (sync-wave -5, installs first) |
| `policies.yaml` | Kyverno Mutating/GeneratingPolicies: secure pod defaults, resource limits, read-only rootfs, default-deny NetworkPolicy generation |
| `tailscale-operator.yaml` | Argo Application: Tailscale operator Helm chart → `tailscale` namespace |
| `tailscale-proxyclass.yaml` | `ProxyClass` named `disable-udp-gso` (see gotchas) |
| `argocd.yaml` | Tailscale Ingress for Argo CD UI |
| `kube-prom-grafana.yaml` | Argo Application: kube-prometheus-stack (Grafana + Prometheus) + Grafana Ingress |
| `headlamp-deployment.yaml` | Argo Application: Headlamp chart + Headlamp Ingress |
| `hubble.yaml` | Tailscale Ingress for Hubble UI (`kube-system`) |
| `hermes-operator.yaml` | Namespaced app manifest (Deployment/PVC/Service) + Hermes dashboard Ingress |
| `minecraft-smp.yaml` | Namespaced app manifest + Tailscale-exposed Service (TCP game + UDP voice chat) |
| `trivy-operator.yaml` | Argo Application: Trivy operator (image vulnerability scanning) |

## Architecture

- **Cluster:** k3s server-only on one NixOS host, Flannel disabled.
  Networking is Cilium (tunnel routing mode, kubeProxyReplacement), installed
  manually per `readme.md` — it is not itself GitOps-managed here.
- **GitOps:** Argo CD (bootstrapped manually, see `readme.md`) drives all
  `apps/` manifests. Changes land by committing to this repo and letting
  Argo sync; there is no CI deploy step.
- **Tailscale exposure (two mechanisms, both intentional):**
  - Web UIs → `Ingress` with `ingressClassName: tailscale` and `tls.hosts`.
    The operator terminates HTTPS with automatically provisioned certificates
    (browser-valid, no `-k`) and proxies HTTP to the backend. Current/default
    backend routing: Argo CD in `argocd` ns, Grafana/Headlamp/Hubble/Hermes
    each in their own namespace objects in the files above.
  - Minecraft → exposed `Service` (annotations `tailscale.com/expose`,
    `tailscale.com/hostname`, `tailscale.com/tags`) with raw TCP 25565 +
    UDP 24454 forwarding. Ingresses cannot do this; don't "unify" them.
  - The server host also runs its own `tailscaled` (SSH, direct host access,
    game streaming). That coexisting with operator proxy devices is normal.
- **Policies:** Kyverno MutatingPolicies apply secure defaults (non-root,
  RuntimeDefault seccomp, drop ALL caps, read-only rootfs, CPU/memory
  limits) and a GeneratedPolicy creates default-deny intra-namespace
  NetworkPolicies (with a Tailscale-proxy ingress allowance). Pod Security
  Admission is `restricted` except `kube-system` and `tailscale`.
  Caveat: the `tailscale` namespace is exempt from most policies but **not**
  from `add-resource-limits` — proxy pods inherit a 500m CPU cap that limits
  proxy throughput (~35–50 Mbps aggregate). Raising it is a deliberate choice
  (ProxyClass `resources` overrides the policy default; the policy preserves
  explicitly set limits) — see `readme.md` history / git log.
- **Secrets are pre-created manually on the server and must never be
  committed:** Grafana admin credentials, Tailscale operator OAuth client,
  app config secrets referenced via `secretRef`/`existingSecret`. Refer to
  them by name only.

## Known gotchas (do not rediscover these the hard way)

- **Slow Tailscale transfers (~70 KB/s, TLS handshake ~300 ms+):** upstream
  tailscale#20858 — Linux `tailscaled` batches WireGuard UDP sends
  (`UDP_SEGMENT`); when a batch exceeds the path MTU the kernel
  returns `EMSGSIZE` for the whole batch and tailscale drops it instead of
  falling back (only `EIO` is handled). Lone/small packets pass, so SSH and
  small requests look fine while bulk transfers crawl.
  Workaround in place: `TS_DEBUG_DISABLE_UDP_GSO=true` on **all senders you
  control** — operator proxies via `tailscale-proxyclass.yaml` (+
  `proxyConfig.defaultProxyClass` in `tailscale-operator.yaml`), and NixOS
  hosts' `tailscaled` via system config. Do not remove these without an
  upstream fix *and* a retest (bulk download speed + upload iperf). The same
  env-knob on hosts also fixes bulk uploads from Linux clients across
  low-PMTU paths.
- **First connection to a newly created proxy device** can show ~230 ms TLS
  while its direct endpoint is learned; steady state is ~45 ms. Normal.
- **Device hostnames gaining a `-1` suffix** (e.g. `headlamp-1`) means a
  stale device registration is squatting the name. Fix: delete the stale
  device in the Tailscale admin console, then restart the operator/proxies.
- **MTU facts (verified, don't chase):** physical NICs 1500; `tailscale0`
  is 1280 by design on every node (and manual changes are reset); Cilium
  pod veths autodetect to 1280 in tunnel mode on this host. Raising MTUs is
  not a fix for Tailscale slowness — the trigger above is batch size vs.
  PMTU, and low-PMTU transit segments between networks are outside your
  control. Host-to-host direction asymmetry (fast one way, slow bulk-upload
  the other) is the signature of the GSO bug, not a config error.

## How agents should operate here

- The working machine is a **client/laptop**, not the cluster server. Never
  SSH into or modify the server directly. For server-side checks/changes,
  give the user copy-paste `kubectl` commands using
  `sudo kubectl --kubeconfig /etc/rancher/k3s/k3s.yaml …` to run there.
- **Do not commit or push unless explicitly asked in the moment.** Make local
  changes only; the user reviews diffs, commits, pushes, and syncs Argo CD.
  Explain *why* each change is made and show the diff.
- Never commit secret values, tokens, real IPs, or tailnet-specific DNS
  suffixes into manifests/docs. Use names/placeholders.
- Verify before claiming success. Useful read-only checks from the laptop:
  - YAML: `nix shell nixpkgs#yq-go -c yq …` (no python/jq on this host)
  - Reachability/TLS: `tailscale status`, `tailscale ping <device>`,
    `curl -w 'dns=%{time_namelookup} conn=%{time_connect} tls=%{time_appconnect} \
    total=%{time_total} code=%{http_code}\n'` (omit `-k` to also validate certs)
  - Host-to-host throughput: `nix shell nixpkgs#iperf3 -c iperf3 -c <server>`
    (user runs `iperf3 -s` on the server; `-R` = server→client direction)
- Version bumps (charts/images) usually arrive as Renovate PRs — review the
  rendered diff (`git diff`) rather than bumping pins ad hoc, and watch for
  chart-breaking changes noted inline in the manifests.
