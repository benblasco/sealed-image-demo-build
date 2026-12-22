### Root Cause: Unmounted rpm-ostree Cache Directory Breaks Rootfs Composition
* **Defect Category:** Broken Caching
* **Offending Instruction:** `Containerfile.broken` (Lines `78-107`, specifically line `86`)
* **Build Stage:** `target-base` (rootfs construction)

#### Mechanism of Failure

The `target-base` stage replaces the known-good `bootc-base-imagectl build-rootfs` invocation with a wrapper that passes `--cachedir=/var/tmp/bootc-debug-cache`. `bootc-base-imagectl` forwards this option to `rpm-ostree compose`.

On `rhem2`, the compose operation creates its work tree below that cache path. During postprocessing, the inline kernel-layout script attempts to write `/usr/lib/kernel/install.conf` and receives `Input/output error`. `rpm-ostree compose` exits unsuccessfully, so Podman cannot produce the image and the qcow2 conversion stage is never reached.

The package addition is not the trigger: `vim-enhanced` by itself built successfully and its `uki.dump` and `storage.dump` files matched. The diagnostic wrapper also built and passed the dump comparison after only `--cachedir` was removed. This isolates the plain cache path as the failing delta in this environment.

#### Problematic Snippet

```dockerfile
RUN --mount=type=tmpfs,target=/run --mount=type=tmpfs,target=/tmp <<'EOF'
set -euo pipefail
mkdir -p /var/tmp/bootc-debug-cache
build_status=0
RPMOSTREE_PRESERVE_TMPDIR=on-fail \
  /usr/libexec/bootc-base-imagectl build-rootfs \
    --manifest=standard \
    --cachedir=/var/tmp/bootc-debug-cache \
    ${extra_packages:+--install $extra_packages} \
    /target-rootfs \
  || build_status=$?
...
EOF
```

#### Suggested resolution

Keep the rpm-ostree cache functionality, but mount the cache path as a Podman/Buildah cache mount in the `RUN` instruction:

```dockerfile
RUN --mount=type=tmpfs,target=/run \
    --mount=type=tmpfs,target=/tmp \
    --mount=type=cache,target=/var/tmp/bootc-debug-cache <<'EOF'
```

Keep `--cachedir=/var/tmp/bootc-debug-cache` in the `bootc-base-imagectl build-rootfs` arguments. This alternative built successfully on the target host, and its UKI and storage dumps were identical. Buildah documents that cache mounts persist across uses, unlike tmpfs mounts ([Buildah RUN mount documentation](https://github.com/containers/podman-container-tools/buildah/blob/main/docs/buildah-run.1.md)).

Verify the result on the RHEL host by checking that the image exists and that the seal-time and storage dumps match:

```bash
podman image exists localhost/sealed-host:latest
podman run --rm localhost/sealed-host:latest cat /boot/uki.dump > /tmp/uki.dump
ID="$(podman images --noheading --format '{{.ID}}' localhost/sealed-host:latest | head -1)"
bootc container compute-composefs-digest-from-storage \
  --write-dumpfile-to /tmp/storage.dump "$ID"
diff -u /tmp/uki.dump /tmp/storage.dump
sha256sum /tmp/uki.dump /tmp/storage.dump
getenforce
```
