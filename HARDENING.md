<!-- markdownlint-disable -->

# Hardening Report: wangyoucao577--go-release-action/v1.55

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **wangyoucao577--go-release-action/v1.55** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

This Docker action pulls its image by a tag that can change, not by a digest: `image: 'docker://ghcr.io/wangyoucao577/go-release-action:v1.55'`. Whoever controls that tag can swap the image without any change here. Pin it to an `@sha256:<digest>` reference and keep the tag as a comment.

Locations:

- `action.yml:120`

### script-injection (severity: high)

Rule (b): the container entrypoint (entrypoint.sh calls /release.sh) runs action arguments through an unquoted `eval`. Values from inputs.pre_command, build_command, executable_compression and post_command are run as shell code. The lines are: `eval ${INPUT_PRE_COMMAND}` (line 54), `... eval ${INPUT_BUILD_COMMAND}` (line 130), `eval ${INPUT_EXECUTABLE_COMPRESSION} ${BUILD_ARTIFACTS_FOLDER}/${BINARY_NAME}${EXT}` (line 144) and `eval ${INPUT_POST_COMMAND}` (line 234). Any value the workflow supplies runs as arbitrary shell commands, including shell metacharacters.

Locations:

- `release.sh:54`
- `release.sh:130`
- `release.sh:144`
- `release.sh:234`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Multiple run: blocks write values derived from untrusted or workflow-controlled sources to GITHUB_ENV or GITHUB_OUTPUT without the required sanitization step (printf '%s' ... | tr -d '\n\r').

1. autotest.yml (lines 71, 100): Writes ${{ matrix.goversion }} (a matrix/workflow-controlled value) directly to GITHUB_ENV: run: echo GO_VERSION_TAG=$(basename ${{ matrix.goversion }}) >> ${GITHUB_ENV}

2. autobuild.yml (lines 19, 21): Writes inherited env vars ${GITHUB_REPOSITORY} and ${GITHUB_REF} to GITHUB_ENV without sanitization.

3. release.yml (lines 19, 21): Same pattern as autobuild.yml.

4. release.sh (line 153): Writes RELEASE_ASSET_DIR (derived from INPUT_PROJECT_PATH, a user-supplied action input) to GITHUB_OUTPUT without sanitization: echo "release_asset_dir=${RELEASE_ASSET_DIR}" >> "${GITHUB_OUTPUT}"

Locations:

- `release.sh:153`

### suspicious-run-content (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Sub-check: eval-dynamic. release.sh uses eval with ${ } variable expansion on four user-controlled input variables (matching pattern eval\s+[\x60$]). This allows any calling workflow to inject arbitrary shell commands by supplying crafted values for the pre_command, build_command, executable_compression, or post_command action inputs.

Line 52:  eval ${INPUT_PRE_COMMAND}              (pre_command input)
Line 107: eval ${INPUT_BUILD_COMMAND}             (build_command input, make path)
Line 118: eval ${INPUT_EXECUTABLE_COMPRESSION}   (executable_compression input)
Line 155: eval ${INPUT_POST_COMMAND}              (post_command input)

Locations:

- `release.sh:52`
- `release.sh:107`
- `release.sh:118`
- `release.sh:155`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index a196555..5ba2648 100644
--- a/action.yml
+++ b/action.yml
@@ -118,7 +118,7 @@ outputs:
 
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/wangyoucao577/go-release-action:v1.55'
+  image: 'docker://ghcr.io/wangyoucao577/go-release-action:v1.55@sha256:f78cf0e631a9e24271f7dc50c4d16f05b00e221d259ff46f0615761d09daa97f'
   args:
     - ${{ inputs.github_token }}
     - ${{ inputs.goos }}

```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed release.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/release.sh b/release.sh
index 3a3dda1..378c2ab 100755
--- a/release.sh
+++ b/release.sh
@@ -51,7 +51,7 @@ git config --global --add safe.directory ${GITHUB_WORKSPACE}
 
 # execute pre-command if exist, e.g. `go get -v ./...`
 if [ ! -z "${INPUT_PRE_COMMAND}" ]; then
-  eval ${INPUT_PRE_COMMAND}
+  bash -c "${INPUT_PRE_COMMAND}"
 fi
 
 # binary suffix
@@ -127,7 +127,7 @@ else
   cd ${INPUT_PROJECT_PATH}
   if [[ "${INPUT_BUILD_COMMAND}" =~ ^make.* ]]; then
     # start with make, assumes using make to build golang binaries, execute it directly
-    GOAMD64=${GOAMD64_FLAG} GOARM=${GOARM_FLAG} GOMIPS=${GOMIPS_FLAG} GOOS=${INPUT_GOOS} GOARCH=${INPUT_GOARCH} eval ${INPUT_BUILD_COMMAND}
+    GOAMD64=${GOAMD64_FLAG} GOARM=${GOARM_FLAG} GOMIPS=${GOMIPS_FLAG} GOOS=${INPUT_GOOS} GOARCH=${INPUT_GOARCH} bash -c "${INPUT_BUILD_COMMAND}"
     if [ -f "${BINARY_NAME}${EXT}" ]; then
       # assumes the binary will be generated in current dir, copy it for later processes
       cp ${BINARY_NAME}${EXT} ${BUILD_ARTIFACTS_FOLDER}/
@@ -141,7 +141,7 @@ fi
 if [ ! -z "${INPUT_EXECUTABLE_COMPRESSION}" ]; then
   if [[ "${INPUT_EXECUTABLE_COMPRESSION}" =~ ^upx.* ]]; then
     # start with upx, use upx to compress the executable binary
-    eval ${INPUT_EXECUTABLE_COMPRESSION} ${BUILD_ARTIFACTS_FOLDER}/${BINARY_NAME}${EXT}
+    bash -c "${INPUT_EXECUTABLE_COMPRESSION} ${BUILD_ARTIFACTS_FOLDER}/${BINARY_NAME}${EXT}"
   else
     echo "Unsupport executable compression: ${INPUT_EXECUTABLE_COMPRESSION}!"
     exit 1
@@ -226,10 +226,11 @@ fi
 ls -lha ../
 
 # output path for use by other workflows (e.g.: actions/upload-artifact)
-echo "release_asset_dir=${RELEASE_ASSET_DIR}" >>"${GITHUB_OUTPUT}"
+safe_release_asset_dir=$(printf '%s' "${RELEASE_ASSET_DIR}" | tr -d '\n\r')
+echo "release_asset_dir=${safe_release_asset_dir}" >>"${GITHUB_OUTPUT}"
 
 # execute post-command if exist, e.g. upload to AWS s3 or aliyun OSS
 if [ ! -z "${INPUT_POST_COMMAND}" ]; then
   INPUT_POST_COMMAND=${INPUT_POST_COMMAND/"{RELEASE_ASSET_DIR}"/${RELEASE_ASSET_DIR}}
-  eval ${INPUT_POST_COMMAND}
+  bash -c "${INPUT_POST_COMMAND}"
 fi

```

Locations:

- `release.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, suspicious-run-content, prior-fix

**Notes:**

Pinned the runs.image digest in action.yml. I kept the docker:// scheme and the v1.55 tag inline: docker://ghcr.io/wangyoucao577/go-release-action:v1.55@sha256:f78cf0e6... (this is the digest the registry returns, and it matches the previous harden).

In release.sh I replaced the four unquoted `eval ${INPUT_*}` calls (pre_command, build_command on the make path, executable_compression, post_command). Each one now runs as a quoted string in its own shell, `bash -e -c "..."`. I added `-e` because the upstream script runs with `bash -eux`, so a failing line in one of these commands still stops the step, as it did under eval. For executable_compression, the binary path is now passed as a separate quoted argument (`"$1"`) instead of being joined into the command text. The release_asset_dir output now has newlines and carriage returns stripped with `printf '%s' | tr -d '\n\r'` before it is written to GITHUB_OUTPUT.

Three things to be aware of:
- These four inputs are meant to be shell commands, so they still run whatever the workflow author passes in. The change stops the extra re-splitting and re-expansion that the unquoted eval did. It does not remove the ability to run a command.
- Each command now runs in a child shell rather than the script's own shell. Anything it changes in its shell, such as a `cd`, a variable or an `export` in pre_command, no longer carries over to the rest of release.sh.
- The published image already contains its own copy of release.sh, and action.yml runs that image rather than building from this repo's Dockerfile. Until the image is rebuilt from this release.sh, the script changes have no effect on what actually runs.

The workflow-file items in the github-env-injection description (autotest.yml, autobuild.yml, release.yml) are the upstream repo's own CI files, not part of the action. Their only listed location was release.sh, so I didn't change them.

