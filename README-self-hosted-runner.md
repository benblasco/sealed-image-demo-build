# Self-hosted RHEL runner for sealed image builds

For this repository's tested sealed-image build, use a full RHEL 10 host or VM with Podman and Buildah installed on the host. The GitHub-hosted workflow runs inside a UBI job container on an Ubuntu runner. Its latest tested run failed during `rpm-ostree compose rootfs`: package scripts could not open `/etc/gshadow` and `groupadd` returned `Permission denied`. The logs show the failure occurred inside rootfs composition, before dump verification.

The self-hosted workflow runs directly on the RHEL host as the runner account. The tested runner is `rhem2`, with the GitHub runner installed under `/opt/github-runner/actions-runner` and running as the non-root `bblasco` user. Its workflow used Buildah 1.45.2 and `--layers=true`, completed rootfs composition, and verified identical UKI and storage dump hashes. The latest successful test is [GitHub Actions run 51051391666](https://github.com/benblasco/sealed-image-demo-build/actions/runs/51051391666). Keep the cache mount in the Containerfile; it addresses a separate cache-path issue.

Both the hosted and self-hosted build runs passed `--layers=true`. In this comparison, the hosted run failed before dump verification while the self-hosted RHEL run succeeded and matched the dumps. This supports using the self-hosted RHEL workflow for the sealed bootc build; it does not establish that nested execution is the only possible cause of the hosted compose failure.

## Runner host prerequisites

Use a dedicated RHEL 10 x86_64 host or VM. Keep SELinux enforcing. Install the host tools used by the workflow and the GitHub runner bootstrap:

```bash
sudo dnf install -y podman buildah skopeo fuse-overlayfs git curl tar gzip bootc
```

`fuse-overlayfs` supports rootless container storage where the host kernel or storage setup requires it. The runner account must be able to run Podman and Buildah, access `/dev/fuse`, and use the build options in the workflow. Verify the tools as that account:

```bash
getenforce
podman version
buildah version
skopeo --version
test -c /dev/fuse
dnf list installed podman buildah skopeo fuse-overlayfs git curl tar gzip bootc
```

The host must already be registered with Red Hat Subscription Management and have access to the RHEL repositories used during the build. Red Hat's Podman on RHEL can pass the host's entitlement data into containers through the configured container secret mounts. The workflow logs into `registry.redhat.io` with the repository service-account secrets; it does not register or unregister the RHEL host on each run. The workflow also needs the Secure Boot key and certificate secrets. Install the `bootc` CLI on the host if you want to run the dump comparison below.

## Register the runner with GitHub

Follow GitHub's instructions for adding a Linux x64 self-hosted runner:

[Add a self-hosted runner to a repository](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners)

In the repository, open **Settings → Actions → Runners → New self-hosted runner**, select Linux and x64, and run the generated download and configuration commands on the RHEL host. Add a custom label such as `rhel10-sealed-builder` during configuration. Install the runner as a `systemd` service and confirm it appears online in the repository's runner settings.

### SELinux and the systemd service

Keep SELinux enforcing. The working runner installation is under `/opt/github-runner/actions-runner`, owned by the non-root `bblasco` account. It uses the default `usr_t` file context; no runner-specific SELinux module, file-context override, or permission changes are required. The service runs directly from this location. Alex Kraker's [RHEL 10 self-hosted runner guide](https://alexkraker.com/blog/gh-runner-rhel/) documents the `/opt` layout and service setup.

Verify the working configuration on the RHEL host:

```bash
sudo systemctl status actions.runner.benblasco-sealed-image-demo-build.rhem2 --no-pager
matchpathcon -V /opt/github-runner/actions-runner/runsvc.sh
getenforce
```

## Use the self-hosted workflow

The separate manual-only workflow is `.github/workflows/build_rhel_bootc_self_hosted.yml`. It targets the `rhel10-sealed-builder` label and publishes to the existing GHCR image with the existing `latest`, commit SHA, and ref-name tags. It compares the UKI dump and storage dump before pushing, and stops the job if they differ. Dispatch it from **Actions → Build RHEL sealed bootc image on self-hosted RHEL → Run workflow**.

The GitHub-hosted workflow remains available for comparison and tag-triggered builds. The self-hosted workflow has no job-level `container:` block, so steps run directly on the RHEL host. Its Buildah action uses the host-installed tools and shares one runner-temp registry auth file across login, build, and push.

```yaml
runs-on: [self-hosted, linux, x64, rhel10-sealed-builder]
```

The workflow keeps the Containerfile's required Buildah capabilities, RHEL SELinux label, seccomp setting, and `/dev/fuse` device. It does not use the old nested UBI storage setup or the AppArmor setting. Do not disable SELinux.

Only allow trusted workflow revisions to run on this host. A self-hosted runner executes repository workflow code on the runner machine; GitHub warns that workflows from public-repository forks can put a self-hosted runner at risk. The new workflow is manual-only, so restrict runner access and manual dispatch to trusted maintainers and avoid adding an untrusted pull-request trigger to this privileged build job. The existing GitHub-hosted workflow still has its own tag and manual triggers.

## Verify the runner and sealed output

On the RHEL host, verify the runner's security mode and container tools:

```bash
getenforce
podman version
buildah version
```

After the image is built, confirm the seal-time UKI dump matches the storage dump. Set `BOOTC_REF` to the local image reference created by the build:

```bash
BOOTC_REF=localhost/sealed-host:latest
podman image exists "$BOOTC_REF"
podman run --rm "$BOOTC_REF" cat /boot/uki.dump > /tmp/uki.dump
IMAGE_ID="$(podman images --noheading --format '{{.ID}}' "$BOOTC_REF" | head -1)"
bootc container compute-composefs-digest-from-storage \
  --write-dumpfile-to /tmp/storage.dump "$IMAGE_ID"
diff -u /tmp/uki.dump /tmp/storage.dump
sha256sum /tmp/uki.dump /tmp/storage.dump
```

The `diff` must be empty and the two hashes must match. A successful image build alone does not establish the sealed-image dump match.
