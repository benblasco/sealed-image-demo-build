# Sealed RHEL 10 bootc Image Build

This repository uses GitHub Actions to build and publish sealed RHEL 10 bootc operating system images. The [Containerfile](Containerfile) defines the complete OS, its services, and a signed Unified Kernel Image (UKI) containing the composefs root filesystem digest. The [main workflow](.github/workflows/build_rhel_bootc.yml) builds the image and publishes it to GitHub Container Registry (GHCR).

## Sealed image customisations

The current build uses `registry.redhat.io/rhel10/rhel-bootc:10.3` and includes:

- A root filesystem reconstructed with `bootc-base-imagectl build-rootfs --manifest=standard`, then copied into a `FROM scratch` stage.
- A composefs digest embedded in a signed UKI. With Secure Boot configured to trust the signing certificate, the boot chain verifies the UKI and the OS image contents through composefs and fs-verity.
- `systemd-boot` signed with the same key as the UKI. The build removes `bootupd` and `shim-x64`, and places the UKI in `/boot/EFI/Linux/` for bootc's composefs bootloader backend.
- An ext4 default for the root filesystem, configured in `/usr/lib/bootc/install/00-ext4-default.toml`.
- `vim-enhanced`, `tmux`, `bash-completion`, and `cockpit`, plus `flightctl-agent` from `edge-manager-1.4-for-rhel-10-x86_64-rpms`.
- `flightctl-agent.service` and `cockpit.socket` enabled for boot, with `bootc-fetch-apply-updates.timer` masked so Edge Manager can control OS updates.
- A `flightctl` account with subordinate UID/GID ranges for rootless Podman, a sysusers declaration, and [tmpfiles rules](files/flightctl-sealed.conf) to recreate its home and linger state at boot.
- Build logs, caches, and mutable agent state scrubbed from `/var` before sealing. Runtime state is recreated separately from the sealed OS tree.

The default kernel console argument is `console=hvc0,115200`, and journald forwards logs to the console. The agent is installed and enabled; configure its enrollment separately for your Edge Manager server.

## How the build is sealed

| Stage | Purpose |
| --- | --- |
| `target-base` | Reconstruct the standard RHEL rootfs and install the additional compose-compatible packages. |
| `boot-rpms` | Enable the Edge Manager repository and download the bootloader, agent, and required dependencies against the reconstructed package set. |
| `tools` | Install `systemd-ukify` for UKI generation. This stage is not inherited by the final image. |
| `base-rootfs` | Install the downloaded RPMs offline with native DNF, including signature verification. The agent's post-install script runs here with writable `/var`, outside rpm-ostree's restricted compose sandbox. |
| `penultimate` | Apply OS configuration and service enablement, sign systemd-boot, and scrub mutable build state. |
| `sealer` | Compute the digest of the read-only `penultimate` tree, generate and sign the UKI, and run `bootc container lint --fatal-warnings`. |
| Final image | Inherit `penultimate` and copy in the signed UKI. |

Network access is used in the three preparation stages: `target-base`, `boot-rpms`, and `tools`. The later `RUN` instructions use `--network=none`.

Apply OS configuration changes, custom unit files, and `systemctl enable` commands in `penultimate` or an earlier stage, before sealing. Install `flightctl-agent` through the separate RPM download/offline installation path rather than adding it to `extra_packages`, because its post-install script writes to `/var`. Changes to the sealed filesystem after UKI generation would invalidate its embedded digest.

## Required GitHub Actions secrets

Under **Settings → Secrets and variables → Actions → New repository secret**, create all six secrets below. `SECUREBOOT_KEY` and `SECUREBOOT_CERT` are the additional secrets required for the sealed build.

| Secret | Value |
| --- | --- |
| `RHT_ORGID` | Red Hat Subscription Management organisation ID. |
| `RHT_ACT_KEY` | Activation key used to register the workflow's build container for package access. |
| `SOURCE_REGISTRY_USER` | Red Hat registry service-account username for `registry.redhat.io`. |
| `SOURCE_REGISTRY_PASSWORD` | Matching registry service-account password/token. |
| `SECUREBOOT_KEY` | Complete PEM contents of the unencrypted private signing key used for systemd-boot and the UKI. |
| `SECUREBOOT_CERT` | Complete PEM contents of the matching X.509 signing certificate. |

Paste the signing key and certificate as multiline PEM text, including their `BEGIN`/`END` lines and actual line breaks. The workflow expects the raw contents, without base64 encoding or literal `\n` escapes.

The workflow passes these values to Buildah as build secrets named `secureboot_key` and `secureboot_cert`. The private key is mounted only for signing and is not copied into the image. The certificate is public, but is also supplied through a secret mount; its public information is included in the signed boot artifacts. Deploying with Secure Boot requires the target firmware to trust the signing certificate. Firmware key enrollment is separate from this build workflow.

The Red Hat account and activation key must provide access to RHEL 10 BaseOS, AppStream, and the Edge Manager 1.4 repository. Registry credentials provide access to the base image; the subscription provides access to RPM content. The job unregisters its build container in an `always()` cleanup step.

GitHub supplies `GITHUB_TOKEN` automatically for GHCR login and push; you do not need to create a personal access token secret. The image build job grants this token `packages: write`.

## Running the main workflow

1. Configure the six repository secrets above.
2. Review the base image, Edge Manager repository, and console settings in the [Containerfile](Containerfile).
3. Open **Actions → Build RHEL bootc image with GHA → Run workflow**, and select the branch to build. Pushing a Git tag also triggers the workflow.
4. After a successful build and push, find the image in GHCR under `ghcr.io/<github-actor>/<repository-name>` in lowercase.

The workflow publishes `latest`, the full commit SHA, and the branch or Git tag name from `github.ref_name`. It normalises tags to lowercase before building so the build and push actions use identical names. For manual builds, use a branch name that is also a valid image tag, such as `edge-manager`; avoid `/` in that name. Subsequent builds overwrite the `latest` and matching branch tags.

The GitHub job runs in a privileged UBI 10 container with `fuse-overlayfs` configured for nested Podman/Buildah storage. Its build arguments grant the capabilities and `/dev/fuse` access needed by rootfs reconstruction.

## Build and workflow settings

Containerfile build arguments can be overridden with `--build-arg` locally or the build action's `build-args` input:

| Build argument | Default | Purpose |
| --- | --- | --- |
| `base` | `registry.redhat.io/rhel10/rhel-bootc:10.3` | Source RHEL bootc image. |
| `extra_packages` | `vim-enhanced tmux bash-completion cockpit` | Space-separated additional packages installed during rootfs reconstruction. |
| `console_kargs` | `console=hvc0,115200` | Console argument(s) embedded in the UKI. |

The Edge Manager repository is currently set directly in the `boot-rpms` stage. Adjust it to match your intended Edge Manager release and target architecture.

The main workflow also defines these environment settings:

| Setting | Default |
| --- | --- |
| `SMDEV_CONTAINER_OFF` | `1`; retain the workflow's Subscription Manager configuration. |
| `SOURCE_REGISTRY_HOST` | `registry.redhat.io` |
| `CONTAINERFILE` | `Containerfile` |
| `DEST_IMAGE` | `${{ github.actor }}/${{ github.event.repository.name }}` |
| `TAGLIST` | `latest ${{ github.sha }} ${{ github.ref_name }}`, lowercased before build. |
| `DEST_REGISTRY_HOST` | `ghcr.io` |
| `DEST_REGISTRY_USER` | `${{ github.actor }}` |
| `DEST_REGISTRY_PASSWORD` | Automatically supplied `${{ secrets.GITHUB_TOKEN }}` |

## Disk images and deployment

The main workflow publishes the sealed OCI image. The repository also contains [QCOW2](.github/workflows/build_rhel_qcow2.yml) and [ISO](.github/workflows/build_rhel_iso.yml) helper workflows, plus [local build-host instructions](README-buildhost.md).

These helpers align with the sealed image: the QCOW2 workflow uses `osbuild/image-builder-action` with `registry.redhat.io/rhel10/image-builder` and `bootc_default_fs: ext4`; the ISO workflow uses RHEL 10 `bootc-image-builder` with `--rootfs ext4` (el10 `composefs-libs`, not Fedora `image-builder-cli:latest`). [config.toml](config.toml) uses ext4 for `/`; other logical volumes may remain XFS. The helper workflows run independently of the main build, so the source image tag must already exist in GHCR before a disk-image build starts.

### Debugging composefs digest mismatches

The build embeds a composefs manifest at **`/boot/uki.dump`** (written during `bootc container ukify` over the sealed `penultimate` tree). After pulling a tag from GHCR, compare that seal-time view to how the same tree looks from a **separate mount** or from **containers-storage**.

Set `IMAGE` to your GHCR reference (for example `ghcr.io/<actor>/sealed-image-demo-build:<sha>`).

```bash
podman pull "$IMAGE"

mkdir -p ./debug
podman run --rm "$IMAGE" cat /boot/uki.dump > ./debug/uki.dump
```

`bootc container compute-composefs-digest` **cannot use `/` inside `podman run`** (`Cannot operate on active root filesystem`). Rootless **`podman mount`** needs `podman unshare`. After mount, run **`bootc` on the host** against the mount path in that same unshare session — a nested `podman run` uses a different mount namespace and typically fails with `Opening /target: Permission denied`.

Install host `bootc` if needed (`dnf install bootc`). Prefer a version close to the one in the image.

```bash
export IMAGE DEBUG_DIR="$PWD/debug"   # use an absolute path for DEBUG_DIR

podman unshare bash -ec '
cid=$(podman create "$IMAGE")
mnt=$(podman mount "$cid")
cleanup() { podman umount "$cid" 2>/dev/null; podman rm -f "$cid" 2>/dev/null; }
trap cleanup EXIT
bootc container compute-composefs-digest \
  --write-dumpfile-to "$DEBUG_DIR/image.dump" "$mnt"
'

diff -u ./debug/uki.dump ./debug/image.dump | less
```

Differences are expected in two cases: the mounted tree includes the UKI under `/boot/EFI/Linux/` (added after seal), and host `podman`/`image-builder` install paths may see overlay xattrs that the bind-mounted build did not ([bootc discussion #1984](https://github.com/bootc-dev/bootc/discussions/1984)).

For a view closer to **QCOW install** (containers-storage), on a host with a recent `bootc` package after `podman pull`:

```bash
ID="$(podman images --format '{{.ID}}' "$IMAGE" | head -1)"
bootc container compute-composefs-digest-from-storage \
  --write-dumpfile-to ./debug/storage.dump "$ID"
diff -u ./debug/uki.dump ./debug/storage.dump | less
```

`/boot/uki.dump` is a **debug artifact** and can be large; remove it from the Containerfile when you no longer need install-time diffs.

Verify the dump shipped in a new build:

```bash
podman run --rm "$IMAGE" test -f /boot/uki.dump && echo OK
```
