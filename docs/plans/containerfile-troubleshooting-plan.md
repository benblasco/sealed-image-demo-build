# Containerfile problem identification plan

## Objective

Identify the problem in the definition of Containerfile.broken that prevents the bootc container image that it builds from being able to be converted into a qcow2 VM image.  Do this without me having to intervene and troubleshoot or answer questions during the process.

### Target location

On server rhem2.hex.blasco.id.au, under the directory /root/git/rhel-bootc-examples/sealing which is accessible by switching from the bblasco user to the root user via sudo.
Treat that directory like a standalone software repository. This server should be reachable via SSH and via the linux-mcp-server MCP server.

### Primary goal
Trace the image defect back to the exact instruction(s), build stage, or context omission in the Containerfile, then
- Explain why this causes a failure
- Explain how the same outcome can be achieved without causing a failure, e.g. partly changing the instruction, moving the instruction to a different stage etc.

### Out of scope
Updates to the software repository itself. This is strictly a troubleshooting exercise to identify what needs to be changed/removed from Containerfile.broken to ensure a successful creation of a qcow2 image from the bootc container image built from Containerfile.broken

## Background information
This containerfile is used to build a "sealed bootc image" as described in these locations. Please read them before commencing execution.

Downstream Red Hat documentation:
- https://www.redhat.com/en/blog/how-sealed-images-red-hat-enterprise-linux-extend-os-integrity-boot-runtime
- https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/install-cryptographic_sealing_of_bootc_images (please follow links from this page if needed)

Upstream documentation from the bootc project:
- https://bootc.dev/bootc/building/bootc-sealed-images.7.html
- https://bootc.dev/blog/2026-may-04-sealed-images-security-chain/
- https://bootc.dev/blog/2026-may-06-sealed-images-building/

## Approach to testing

There is a file in the directory called Containerfile. This file can be used to build a container image that can successfully be converted into a qcow2 VM image. Containerfile.broken cannot be converted, so I want you to:

1. Based on the documentation and information provided, spend a small period of time trying to identify the issue without commencing any testing on the host. Even if you can do this successfully, prove it by following the rest of the procedure.
2. Carry out a diff between the two container images, ignoring differences in comments and other extraneous information. It does not have to be an exact diff, in that you should use your best judgement in representing the differences between the two files in a more abstract way than just comparing the exact syntax.
3. Knowing that Containerfile results in a successful qcow2, whereas Containerfile.broken does not, create a third file Containerfile.testing that starts as a copy of Containerfile. Check first that Containerfile.testing does not already exist; do not overwrite a pre-existing file.
4. Before the first build, record the existing local image ID for BOOTC_REF (or an empty value if there is no existing tag) under DEBUG_DIR so cleanup can restore the original tag. Build the container image and test it using the methods outlined in the Build and Test method section in this document. A test that results in the generated uki.dump and storage.dump files being identical (empty diff and identical sha256sum) is considered successful. A test that shows a difference is a failure. This first test should provide a baseline of success.
5. Introduce the deltas between Containerfile and Containerfile.broken progressively into Containerfile.testing and repeat the previous step each time. Assess success/failure the same way. You can decide if you want to do this via a bisect, or by introducing changes one by one. Record each isolated delta and cumulative test. If no single delta fails by itself but a combination does, test the relevant pair or subset against the baseline and report the interaction. For example, if change A passes alone, change B passes alone, but A+B fails, the failure is caused by their interaction.
6. Find the first or exact change, or interacting combination, that results in a build from Containerfile.testing causing a failure in testing.

## Build and test method

### Build
Before the first build, set the image and debug locations and save any pre-existing tag so the cleanup can restore it:
```bash
export BOOTC_REF='localhost/sealed-host:latest'
export DEBUG_DIR='/tmp/debug'
mkdir -p "$DEBUG_DIR"
ORIGINAL_IMAGE_ID="$(podman images --noheading --format '{{.ID}}' "$BOOTC_REF" | head -1)"
printf '%s\n' "$ORIGINAL_IMAGE_ID" > "$DEBUG_DIR/original-image-id"
```

Use or modify the steps in the `just build` command from the Justfile to build a locally stored container image. You should not encounter issues with the build, but if you do notify me immediately.

### Test

Extract and compare the dump files using the following procedure.  Replace BOOTC_REF with the name if the locally hosted image you are testing against
```bash


# podman pull "$BOOTC_REF"

# 1) Seal-time manifest shipped in the image
podman run --rm "$BOOTC_REF" cat /boot/uki.dump > "$DEBUG_DIR/uki.dump"

# 2) Same view image-builder / bootc install uses (containers-storage)
ID="$(podman images --noheading --format '{{.ID}}' "$BOOTC_REF" | head -1)"
if [[ -z "$ID" ]]; then
  echo "No local image for $BOOTC_REF" >&2
  exit 1
fi
bootc container compute-composefs-digest-from-storage \
  --write-dumpfile-to "$DEBUG_DIR/storage.dump" \
  "$ID"

# 3) Compare by capturing the diff output and the file hashes.
diff_status=0
diff -u "$DEBUG_DIR/uki.dump" "$DEBUG_DIR/storage.dump" > "$DEBUG_DIR/diff.txt" || diff_status=$?
case "$diff_status" in
  0) echo "Dump files are identical." ;;
  1) echo "Dump files differ; see $DEBUG_DIR/diff.txt." ;;
  *) echo "diff failed with status $diff_status." >&2; exit "$diff_status" ;;
esac
# less "$DEBUG_DIR/diff.txt"
sha256sum "$DEBUG_DIR/uki.dump" "$DEBUG_DIR/storage.dump"

# 4) Clean up when finished
rm -f "$DEBUG_DIR/uki.dump" "$DEBUG_DIR/storage.dump" "$DEBUG_DIR/diff.txt"
# Step 3 requires confirming this file was absent before creating it, so this
# removes only the temporary file created by this run.
rm -f Containerfile.testing
# Restore the original image tag, or remove the test tag if none existed before.
ORIGINAL_IMAGE_ID="$(cat "$DEBUG_DIR/original-image-id")"
if [[ -n "$ORIGINAL_IMAGE_ID" ]]; then
  podman tag "$ORIGINAL_IMAGE_ID" "$BOOTC_REF"
else
  podman rmi "$BOOTC_REF" 2>/dev/null || true
fi
rm -f "$DEBUG_DIR/original-image-id"
# Do not run a global `podman image prune`, which can remove unrelated images.

```

### Constraints
- Do not change the container image build command
- Do not change the UKI dump file comparison procedure
- Prioritise a higher level understanding of what causes the fault, and how the specific Containerfile change causes it, along with an approach to avoid the fault without avoiding the functionality the specific change is trying to implement.
- Do not use foreman or lightspeed mcp servers

## Output format Specification

Report the identified root cause in a markdown file in the same directory as this plan file.

```markdown
### Root Cause: [Short Descriptive Title]
* **Defect Category:** [Image Bloat | Runtime Failure | Security/Secrets | Broken Caching | Process/Signal Handling]
* **Offending Instruction:** `Containerfile` (Lines `XX-YY`)
* **Build Stage:** `[Stage name or index, e.g., Stage 2 (runtime)]`

#### Mechanism of Failure
[Explain step-by-step how the Containerfile instruction produces the observed defect in the built image.]

#### Problematic Snippet
```dockerfile
# Exact lines from the Containerfile causing the issue

#### Suggested resolution
[Explain what could be changed in the Containerfile to achieve the same outcome without causing the observed defect in the built image]
```


## Notifications

Send a brief Signal notification when testing completes, a blocking issue occurs, or a build fails. Use the approved notification mechanism configured for the environment; do not store recipient details, service addresses, or message-upload commands in this plan.
