<!-- markdownlint-disable -->

# Hardening Report: SonarSource--sonarqube-scan-action--deprecated-c-cpp/v8.4.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **SonarSource--sonarqube-scan-action--deprecated-c-cpp/v8.4.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup action outputs' writes workflow-controlled values to special environment files without the `printf '%s' ... | tr -d '\n\r'` sanitization step. Line 116: `echo "SONAR_HOST_URL=${SONAR_HOST_URL}" >> $GITHUB_ENV` passes on SONAR_HOST_URL, which the calling workflow sets and the composite action inherits. Lines 120 and 128 write SONAR_SCANNER_BIN_DIR and BUILD_WRAPPER_BIN_DIR (built from steps.configure_paths.outputs.*, which come from inputs.installation-path) to $GITHUB_PATH. Lines 124 and 132 write SONAR_SCANNER_BIN and BUILD_WRAPPER_BIN (from steps.configure_paths.outputs.*) to $GITHUB_OUTPUT. A newline in any of these values can add extra env, path or output entries.

Locations:

- `action.yml:116`
- `action.yml:120`
- `action.yml:124`
- `action.yml:128`
- `action.yml:132`

### github-env-injection (severity: high)

Step 'Configure paths' sends the whole stdout of configure_paths.sh straight to $GITHUB_OUTPUT: `${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh >> $GITHUB_OUTPUT`. The script gets INSTALL_PATH (inputs.installation-path) and the steps.sonar-scanner-version outputs through env. That script isn't in this directory, so this assumes it builds its key=value output lines from those values, which matches how the later steps use them. Nothing strips newlines or uses a random heredoc delimiter before the write.

Locations:

- `action.yml:69`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/deprecated-c-cpp/action.yml b/deprecated-c-cpp/action.yml
index 15dbcf8..aaac670 100644
--- a/deprecated-c-cpp/action.yml
+++ b/deprecated-c-cpp/action.yml
@@ -24,6 +24,23 @@ outputs:
 runs:
   using: "composite"
   steps:
     # install packaged required for greadlink and sha256sum command on macOS
     - name: Install required packages for macOS
       if: runner.os == 'macOS'
@@ -66,12 +83,32 @@ runs:
         SONAR_SCANNER_SHA_MACOSX_X64: ${{ steps.sonar-scanner-version.outputs.sonar-scanner-sha-macosx-x64 }}
         SONAR_SCANNER_URL_MACOSX_AARCH64: ${{ steps.sonar-scanner-version.outputs.sonar-scanner-url-macosx-aarch64 }}
         SONAR_SCANNER_SHA_MACOSX_AARCH64: ${{ steps.sonar-scanner-version.outputs.sonar-scanner-sha-macosx-aarch64 }}
-      run: ${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh >> $GITHUB_OUTPUT
+      run: |
+        # Strip newlines from inputs that flow into GITHUB_OUTPUT via the script
+        INSTALL_PATH="$(printf '%s' "$INSTALL_PATH" | tr -d '\n\r')"
+        export INSTALL_PATH
+        for v in SONAR_SCANNER_VERSION SONAR_SCANNER_URL_WINDOWS_X64 SONAR_SCANNER_SHA_WINDOWS_X64 \
+                 SONAR_SCANNER_URL_LINUX_X64 SONAR_SCANNER_SHA_LINUX_X64 SONAR_SCANNER_URL_LINUX_AARCH64 \
+                 SONAR_SCANNER_SHA_LINUX_AARCH64 SONAR_SCANNER_URL_MACOSX_X64 SONAR_SCANNER_SHA_MACOSX_X64 \
+                 SONAR_SCANNER_URL_MACOSX_AARCH64 SONAR_SCANNER_SHA_MACOSX_AARCH64; do
+          safe="$(printf '%s' "${!v}" | tr -d '\n\r')"
+          export "$v=$safe"
+        done
+        raw="$("${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh")"
+        # Only forward well-formed key=value lines, with carriage returns removed
+        while IFS= read -r line; do
+          line="$(printf '%s' "$line" | tr -d '\n\r')"
+          case "$line" in
+            [A-Za-z0-9_-]*=*) printf '%s\n' "$line" >> "$GITHUB_OUTPUT" ;;
+            '') ;;
+            *) printf '%s\n' "$line" ;;
+          esac
+        done <<< "$raw"
 
     - name: Cache sonar-scanner installation
       id: cache-sonar-tools
       if: inputs.cache-binaries == 'true'
       uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       env:
         # The default value is 60mins. Reaching timeout is treated the same as a cache miss.
         SEGMENT_DOWNLOAD_TIMEOUT_MINS: 1
@@ -113,22 +150,27 @@ runs:
         source ${GITHUB_ACTION_PATH}/../scripts/utils.sh
 
         echo "::group::Action outputs"
-        echo "SONAR_HOST_URL=${SONAR_HOST_URL}" >> $GITHUB_ENV
-        echo "'SONAR_HOST_URL' environment variable set to '${SONAR_HOST_URL}'"
+        SAFE_SONAR_HOST_URL=$(printf '%s' "${SONAR_HOST_URL}" | tr -d '\n\r')
+        echo "SONAR_HOST_URL=${SAFE_SONAR_HOST_URL}" >> "$GITHUB_ENV"
+        echo "'SONAR_HOST_URL' environment variable set to '${SAFE_SONAR_HOST_URL}'"
 
         SONAR_SCANNER_BIN_DIR=$(realpath "${SONAR_SCANNER_DIR}/bin")
-        echo "${SONAR_SCANNER_BIN_DIR}" >> $GITHUB_PATH
-        echo "'${SONAR_SCANNER_BIN_DIR}' added to the path"
+        SAFE_SONAR_SCANNER_BIN_DIR=$(printf '%s' "${SONAR_SCANNER_BIN_DIR}" | tr -d '\n\r')
+        echo "${SAFE_SONAR_SCANNER_BIN_DIR}" >> "$GITHUB_PATH"
+        echo "'${SAFE_SONAR_SCANNER_BIN_DIR}' added to the path"
 
         SONAR_SCANNER_BIN=$(realpath "${SONAR_SCANNER_BIN}")
-        echo "sonar-scanner-binary=${SONAR_SCANNER_BIN}" >> $GITHUB_OUTPUT
-        echo "'sonar-scanner-binary' output set to '${SONAR_SCANNER_BIN}'"
+        SAFE_SONAR_SCANNER_BIN=$(printf '%s' "${SONAR_SCANNER_BIN}" | tr -d '\n\r')
+        echo "sonar-scanner-binary=${SAFE_SONAR_SCANNER_BIN}" >> "$GITHUB_OUTPUT"
+        echo "'sonar-scanner-binary' output set to '${SAFE_SONAR_SCANNER_BIN}'"
 
         BUILD_WRAPPER_BIN_DIR=$(realpath "${BUILD_WRAPPER_DIR}")
-        echo "${BUILD_WRAPPER_BIN_DIR}" >> $GITHUB_PATH
-        echo "'${BUILD_WRAPPER_BIN_DIR}' added to the path"
+        SAFE_BUILD_WRAPPER_BIN_DIR=$(printf '%s' "${BUILD_WRAPPER_BIN_DIR}" | tr -d '\n\r')
+        echo "${SAFE_BUILD_WRAPPER_BIN_DIR}" >> "$GITHUB_PATH"
+        echo 
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I fixed both github-env-injection findings in action.yml by putting back the previous harden's changes. Nothing was run or tested.

'Configure paths' step: newlines are now stripped from INSTALL_PATH and all the SONAR_SCANNER_* values before configure_paths.sh runs. The script's output is captured first. Only lines of the form key=value go to $GITHUB_OUTPUT, with any CR/LF removed. Any other line is printed to the log instead. If the script fails, the step still stops, as it did before.

'Setup action outputs' step: newlines are stripped from SONAR_HOST_URL, the two bin dirs and the two bin paths before they are written to GITHUB_ENV, GITHUB_PATH and GITHUB_OUTPUT. The file paths are now quoted.

I couldn't fully check the prior-fix patch because it was cut off. Its first hunk claims 17 added lines near the top of the steps block, but the visible part shows none of them, so I couldn't tell what that hunk added and didn't re-add it.

