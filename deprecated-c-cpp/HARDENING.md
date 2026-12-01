<!-- markdownlint-disable -->

# Hardening Report: SonarSource--sonarqube-scan-action--deprecated-c-cpp/v8.5.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **SonarSource--sonarqube-scan-action--deprecated-c-cpp/v8.5.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup action outputs' writes values from outside the script to special environment files without first stripping newlines with printf '%s' ... | tr -d '\n\r'. Line 116: `echo "SONAR_HOST_URL=${SONAR_HOST_URL}" >> $GITHUB_ENV` passes along SONAR_HOST_URL, which the composite action inherits from the calling workflow (case e). Lines 120 and 128 write SONAR_SCANNER_BIN_DIR and BUILD_WRAPPER_BIN_DIR to $GITHUB_PATH. Lines 124 and 132 write SONAR_SCANNER_BIN and BUILD_WRAPPER_BIN to $GITHUB_OUTPUT. All four come from steps.configure_paths.outputs.*, which are built from inputs.installation-path. A newline in any of these values could add extra env vars, PATH entries or outputs.

Locations:

- `action.yml:116`
- `action.yml:120`
- `action.yml:124`
- `action.yml:128`
- `action.yml:132`

### github-env-injection (severity: high)

Step 'Configure paths' sends the stdout of configure_paths.sh straight to $GITHUB_OUTPUT (`run: ${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh >> $GITHUB_OUTPUT`). The output is built from untrusted env values, including INSTALL_PATH (inputs.installation-path) and steps.sonar-scanner-version.outputs.*. Newlines are not stripped and no random heredoc delimiter is used.

Locations:

- `action.yml:69`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/deprecated-c-cpp/action.yml b/deprecated-c-cpp/action.yml
index 15dbcf8..fb37123 100644
--- a/deprecated-c-cpp/action.yml
+++ b/deprecated-c-cpp/action.yml
@@ -24,6 +24,23 @@ outputs:
 runs:
   using: "composite"
   steps:
     # install packaged required for greadlink and sha256sum command on macOS
     - name: Install required packages for macOS
       if: runner.os == 'macOS'
@@ -66,12 +83,28 @@ runs:
         SONAR_SCANNER_SHA_MACOSX_X64: ${{ steps.sonar-scanner-version.outputs.sonar-scanner-sha-macosx-x64 }}
         SONAR_SCANNER_URL_MACOSX_AARCH64: ${{ steps.sonar-scanner-version.outputs.sonar-scanner-url-macosx-aarch64 }}
         SONAR_SCANNER_SHA_MACOSX_AARCH64: ${{ steps.sonar-scanner-version.outputs.sonar-scanner-sha-macosx-aarch64 }}
-      run: ${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh >> $GITHUB_OUTPUT
+      run: |
+        # Strip newlines from workflow-controlled values before they reach $GITHUB_OUTPUT
+        for var in INSTALL_PATH SONAR_SCANNER_VERSION \
+          SONAR_SCANNER_URL_WINDOWS_X64 SONAR_SCANNER_SHA_WINDOWS_X64 \
+          SONAR_SCANNER_URL_LINUX_X64 SONAR_SCANNER_SHA_LINUX_X64 \
+          SONAR_SCANNER_URL_LINUX_AARCH64 SONAR_SCANNER_SHA_LINUX_AARCH64 \
+          SONAR_SCANNER_URL_MACOSX_X64 SONAR_SCANNER_SHA_MACOSX_X64 \
+          SONAR_SCANNER_URL_MACOSX_AARCH64 SONAR_SCANNER_SHA_MACOSX_AARCH64; do
+          safe_val=$(printf '%s' "${!var}" | tr -d '\n\r')
+          export "$var=$safe_val"
+        done
+        raw_output="$("${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh")"
+        while IFS= read -r line; do
+          [ -z "$line" ] && continue
+          safe_line=$(printf '%s' "$line" | tr -d '\n\r')
+          printf '%s\n' "$safe_line" >> "$GITHUB_OUTPUT"
+        done <<< "$raw_output"
 
     - name: Cache sonar-scanner installation
       id: cache-sonar-tools
       if: inputs.cache-binaries == 'true'
       uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       env:
         # The default value is 60mins. Reaching timeout is treated the same as a cache miss.
         SEGMENT_DOWNLOAD_TIMEOUT_MINS: 1
@@ -113,22 +146,27 @@ runs:
         source ${GITHUB_ACTION_PATH}/../scripts/utils.sh
 
         echo "::group::Action outputs"
-        echo "SONAR_HOST_URL=${SONAR_HOST_URL}" >> $GITHUB_ENV
-        echo "'SONAR_HOST_URL' environment variable set to '${SONAR_HOST_URL}'"
+        SAFE_SONAR_HOST_URL=$(printf '%s' "${SONAR_HOST_URL}" | tr -d '\n\r')
+        echo "SONAR_HOST_URL=${SAFE_SONAR_HOST_URL}" >> "$GITHUB_ENV"
+        echo "'SONAR_HOST_URL' environment variable set to '${SAFE_SONAR_HOST_URL}'"
 
-        SONAR_SCANNER_BIN_DIR=$(realpath "${SONAR_SCANNER_DIR}/bin")
-        echo "${SONAR_SCANNER_BIN_DIR}" >> $GITHUB_PATH
+        raw_path=$(realpath "${SONAR_SCANNER_DIR}/bin")
+        SONAR_SCANNER_BIN_DIR=$(printf '%s' "$raw_path" | tr -d '\n\r')
+        echo "${SONAR_SCANNER_BIN_DIR}" >> "$GITHUB_PATH"
         echo "'${SONAR_SCANNER_BIN_DIR}' added to the path"
 
-        SONAR_SCANNER_BIN=$(realpath "${SONAR_SCANNER_BIN}")
-        echo "sonar-scanner-binary=${SONAR_SCANNER_BIN}" >> $GITHUB_OUTPUT
+        raw_path=$(realpath "${SONAR_SCANNER_BIN}")
+        SONAR_SCANNER_BIN=$(printf '%s' "$raw_path" | tr -d '\n\r')
+        echo "sonar-scanner-binary=${SONAR_SCANNER_BIN}" >> "$GITHUB_OUTPUT"
         echo "'sonar-scanner-binary' output set to '${SONAR_SCANNER_BIN}'"
 
-        BUILD_WRAPPER_BIN_DIR=$(realpath "${BUILD_WRAPPER_DIR}")
-        echo "${BUILD_WRAPPER_BIN_DIR}" >> $GITHUB_PATH
+        raw_path=$(realpath "${BUILD_WRAPPER_DIR}")
+        BUILD_WRAPPER_BIN_DIR=$(printf '%s' "$raw_path" | tr -d '\n\r')
+        echo "${BUILD_WRAPPER_BIN_DIR}" >> "$GITHUB_PATH"
         echo "'${BUILD_WRAPPER_BIN_DIR}' added to the path"
 
-        BUILD_WRAPPER_BIN=$(realpath "${BUILD_WRAPPER_BIN}")
-        echo "build-wrapper-binary=${BUILD_WRAPPER_BIN}" >> $GITHUB_OUTPUT
+        raw_path=$(realpath "${BUILD_WRAPPER_BIN}")
+        BUILD_WRAPPER_BIN=$(printf '%s' "$raw_path" | tr -d '\n\r')
+        echo "bu
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I fixed both findings in hardened/action/action.yml by applying the previous harden's changes again.
- 'Configure paths' step: it now strips newlines from INSTALL_PATH and the sonar-scanner version, URL and SHA values before calling configure_paths.sh. The script's output is saved to a variable first, so the step still stops if the script fails. It is then written to $GITHUB_OUTPUT one line at a time, with CR/LF removed and blank lines skipped.
- 'Setup action outputs' step: SONAR_HOST_URL and the four paths have newlines stripped before they are written to $GITHUB_ENV, $GITHUB_PATH or $GITHUB_OUTPUT. Each realpath result is saved before it is cleaned, so a failing realpath still stops the step. The file names are now quoted.

Not tested. I couldn't read configure_paths.sh: it sits in ../scripts, outside the action directory. The new code assumes the script prints one key=value per line, which is what upstream's plain `>> $GITHUB_OUTPUT` needs anyway.

I did not restore one part of the previous patch. The diff I was given was cut off, and it shows a 17-line block added near the top of runs.steps without showing what was in it. The parts of that patch I could see (the edits to the two steps above) are re-applied in full.

