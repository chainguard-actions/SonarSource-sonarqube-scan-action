<!-- markdownlint-disable -->

# Hardening Report: SonarSource--sonarqube-scan-action--deprecated-c-cpp/v8.5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **SonarSource--sonarqube-scan-action--deprecated-c-cpp/v8.5.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Setup action outputs' step writes values controlled by the workflow to special environment files without first stripping newlines (printf '%s' ... | tr -d '\n\r'). (1) Line 116: `echo "SONAR_HOST_URL=${SONAR_HOST_URL}" >> $GITHUB_ENV`. SONAR_HOST_URL is inherited from the calling workflow's environment, so this is case (e). (2) Lines 120 and 128 write `${SONAR_SCANNER_BIN_DIR}` and `${BUILD_WRAPPER_BIN_DIR}` to $GITHUB_PATH. (3) Lines 124 and 132 write `sonar-scanner-binary=${SONAR_SCANNER_BIN}` and `build-wrapper-binary=${BUILD_WRAPPER_BIN}` to $GITHUB_OUTPUT. All four values in (2) and (3) come from steps.configure_paths.outputs.*, which are built from inputs.installation-path. A value containing a newline could add extra env, PATH or output entries.

Locations:

- `action.yml:116`
- `action.yml:120`
- `action.yml:124`
- `action.yml:128`
- `action.yml:132`

### github-env-injection (severity: high)

The 'Configure paths' step runs `${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh >> $GITHUB_OUTPUT`. The script's output is built from the untrusted INSTALL_PATH (inputs.installation-path) and from steps.sonar-scanner-version.outputs.*, and it goes straight into $GITHUB_OUTPUT. Newlines are not stripped and no random heredoc delimiter is used, so a newline in the input could add extra output entries.

Locations:

- `action.yml:69`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/deprecated-c-cpp/action.yml b/deprecated-c-cpp/action.yml
index 15dbcf8..cd3eae5 100644
--- a/deprecated-c-cpp/action.yml
+++ b/deprecated-c-cpp/action.yml
@@ -24,6 +24,23 @@ outputs:
 runs:
   using: "composite"
   steps:
     # install packaged required for greadlink and sha256sum command on macOS
     - name: Install required packages for macOS
       if: runner.os == 'macOS'
@@ -71,7 +88,7 @@ runs:
     - name: Cache sonar-scanner installation
       id: cache-sonar-tools
       if: inputs.cache-binaries == 'true'
       uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
       env:
         # The default value is 60mins. Reaching timeout is treated the same as a cache miss.
         SEGMENT_DOWNLOAD_TIMEOUT_MINS: 1
@@ -113,22 +130,27 @@ runs:
         source ${GITHUB_ACTION_PATH}/../scripts/utils.sh
 
         echo "::group::Action outputs"
-        echo "SONAR_HOST_URL=${SONAR_HOST_URL}" >> $GITHUB_ENV
-        echo "'SONAR_HOST_URL' environment variable set to '${SONAR_HOST_URL}'"
+        SAFE_SONAR_HOST_URL=$(printf '%s' "${SONAR_HOST_URL}" | tr -d '\n\r')
+        echo "SONAR_HOST_URL=${SAFE_SONAR_HOST_URL}" >> "$GITHUB_ENV"
+        echo "'SONAR_HOST_URL' environment variable set to '${SAFE_SONAR_HOST_URL}'"
 
         SONAR_SCANNER_BIN_DIR=$(realpath "${SONAR_SCANNER_DIR}/bin")
-        echo "${SONAR_SCANNER_BIN_DIR}" >> $GITHUB_PATH
+        SONAR_SCANNER_BIN_DIR=$(printf '%s' "${SONAR_SCANNER_BIN_DIR}" | tr -d '\n\r')
+        echo "${SONAR_SCANNER_BIN_DIR}" >> "$GITHUB_PATH"
         echo "'${SONAR_SCANNER_BIN_DIR}' added to the path"
 
         SONAR_SCANNER_BIN=$(realpath "${SONAR_SCANNER_BIN}")
-        echo "sonar-scanner-binary=${SONAR_SCANNER_BIN}" >> $GITHUB_OUTPUT
+        SONAR_SCANNER_BIN=$(printf '%s' "${SONAR_SCANNER_BIN}" | tr -d '\n\r')
+        echo "sonar-scanner-binary=${SONAR_SCANNER_BIN}" >> "$GITHUB_OUTPUT"
         echo "'sonar-scanner-binary' output set to '${SONAR_SCANNER_BIN}'"
 
         BUILD_WRAPPER_BIN_DIR=$(realpath "${BUILD_WRAPPER_DIR}")
-        echo "${BUILD_WRAPPER_BIN_DIR}" >> $GITHUB_PATH
+        BUILD_WRAPPER_BIN_DIR=$(printf '%s' "${BUILD_WRAPPER_BIN_DIR}" | tr -d '\n\r')
+        echo "${BUILD_WRAPPER_BIN_DIR}" >> "$GITHUB_PATH"
         echo "'${BUILD_WRAPPER_BIN_DIR}' added to the path"
 
         BUILD_WRAPPER_BIN=$(realpath "${BUILD_WRAPPER_BIN}")
-        echo "build-wrapper-binary=${BUILD_WRAPPER_BIN}" >> $GITHUB_OUTPUT
+        BUILD_WRAPPER_BIN=$(printf '%s' "${BUILD_WRAPPER_BIN}" | tr -d '\n\r')
+        echo "build-wrapper-binary=${BUILD_WRAPPER_BIN}" >> "$GITHUB_OUTPUT"
         echo "'build-wrapper-binary' output set to '${BUILD_WRAPPER_BIN}'"
         echo "::endgroup::"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I fixed both github-env-injection findings and re-applied the previous patch in action.yml. Nothing has been run or tested.

- **Setup action outputs step:** each value written to GITHUB_ENV, GITHUB_PATH or GITHUB_OUTPUT now goes through printf '%s' | tr -d '\n\r' first. The `realpath` call still runs on its own line, so a failure there still stops the step. The redirect targets are now quoted. This is the same change as the previous patch (prior-fix).
- **Configure paths step:** configure_paths.sh is not in the action directory I was given, so I couldn't change the script itself. Instead, the step now stops with an error if inputs.installation-path or any sonar-scanner-version output contains a newline or carriage return. Only after that check does it run the script into "$GITHUB_OUTPUT". Any normal installation path still works.

