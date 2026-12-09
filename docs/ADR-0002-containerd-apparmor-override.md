# ADR-0002: Override containerd's default AppArmor profile

**Status:** Accepted
**Date:** 2026-12-08

## Context

After a reboot onto a newer Ubuntu 26.04 kernel (running 7.0.0-44), every site
on the cluster was unreachable. With
`kernel.apparmor_restrict_unprivileged_unconfined=1`, container processes can
carry the stacked label `cri-containerd.apparmor.d//&unconfined`. containerd's
default profile only allows signals and ptrace to the plain
`cri-containerd.apparmor.d` label, so the kernel denied them: ingress-nginx
could not reload (ports 80/443 refused) and Postgres could not start.

Kernel log signature:
`apparmor="DENIED" operation="signal" ... peer="cri-containerd.apparmor.d//&unconfined"`

References: containerd issue #14485 and PR #14487, k3s issue #15079.

## Decision

Ship our own `/etc/apparmor.d/cri-containerd.apparmor.d`
(`provision/files/cri-containerd.apparmor.d`): containerd's template plus the
two upstream rules. `install-k3s` installs it before k3s starts. AppArmor loads
it at boot, and containerd skips generating its own when one is already loaded.

## Alternatives considered

- **`kernel.apparmor_restrict_unprivileged_unconfined=0`** — one line, but
  removes a host-wide protection.
- **Disable AppArmor in containerd, or run pods unconfined** — removes
  container confinement.
- **Boot the older kernel** — gives up kernel security updates.
- **Wait for a k3s release with the fix** — the cluster is down now.

## Consequences

- Our copy hides any later changes to containerd's default profile. When k3s
  ships a containerd that includes PR #14487, delete the file from the node and
  the repo, remove Step 0 from `install-k3s`, and reboot.
