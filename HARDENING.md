<!-- markdownlint-disable -->

# Hardening Report: SonarSource--sonarqube-scan-action/v8.4.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **SonarSource--sonarqube-scan-action/v8.4.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Step 'Configure paths' runs `${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh >> $GITHUB_OUTPUT`. The script echoes values built from INSTALL_PATH (from inputs.installation-path), the inherited SONAR_HOST_URL env var (build-wrapper-url), and earlier step outputs (sonar-scanner-url/sha), for example `echo "sonar-scanner-dir=${INSTALL_PATH}/..."` and `echo "build-wrapper-url=${SONAR_HOST_URL%/}/static/..."`. None of these values goes through `printf '%s' ... | tr -d '\n\r'` first, so a newline in any of them can inject extra step outputs.

Locations:

- `scripts/configure_paths.sh:82`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed scripts/configure_paths.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/scripts/configure_paths.sh b/scripts/configure_paths.sh
index 82e6a5d..aabd90e 100755
--- a/scripts/configure_paths.sh
+++ b/scripts/configure_paths.sh
@@ -75,15 +75,24 @@ case ${OS} in
 esac
 
 
-echo "sonar-scanner-url=${SONAR_SCANNER_URL}"
-echo "sonar-scanner-sha=${SONAR_SCANNER_SHA}"
+# Write a key=value output line, stripping CR/LF from the value to prevent
+# injection of additional outputs.
+write_output() {
+  local key="$1"
+  local value
+  value=$(printf '%s' "$2" | tr -d '\n\r')
+  printf '%s=%s\n' "$key" "$value"
+}
+
+write_output "sonar-scanner-url" "${SONAR_SCANNER_URL}"
+write_output "sonar-scanner-sha" "${SONAR_SCANNER_SHA}"
 
 SONAR_SCANNER_DIR="${INSTALL_PATH}/sonar-scanner-${SONAR_SCANNER_VERSION}-${SONAR_SCANNER_SUFFIX}"
-echo "sonar-scanner-dir=${SONAR_SCANNER_DIR}"
-echo "sonar-scanner-bin=${SONAR_SCANNER_DIR}/bin/${SONAR_SCANNER_NAME}"
+write_output "sonar-scanner-dir" "${SONAR_SCANNER_DIR}"
+write_output "sonar-scanner-bin" "${SONAR_SCANNER_DIR}/bin/${SONAR_SCANNER_NAME}"
 
 BUILD_WRAPPER_DIR="${INSTALL_PATH}/build-wrapper-${BUILD_WRAPPER_SUFFIX}"
-echo "build-wrapper-url=${SONAR_HOST_URL%/}/static/cpp/build-wrapper-${BUILD_WRAPPER_SUFFIX}.zip"
-echo "build-wrapper-dir=${BUILD_WRAPPER_DIR}"
-echo "build-wrapper-bin=${BUILD_WRAPPER_DIR}/${BUILD_WRAPPER_NAME}"
+write_output "build-wrapper-url" "${SONAR_HOST_URL%/}/static/cpp/build-wrapper-${BUILD_WRAPPER_SUFFIX}.zip"
+write_output "build-wrapper-dir" "${BUILD_WRAPPER_DIR}"
+write_output "build-wrapper-bin" "${BUILD_WRAPPER_DIR}/${BUILD_WRAPPER_NAME}"
 

```

Locations:

- `scripts/configure_paths.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

Put the previous harden's fix back in scripts/configure_paths.sh. The script now has a write_output helper that removes CR and LF from each value before printing a key=value line. The 'Configure paths' step sends those lines to $GITHUB_OUTPUT. All seven outputs go through the helper: sonar-scanner-url, sonar-scanner-sha, sonar-scanner-dir, sonar-scanner-bin, build-wrapper-url, build-wrapper-dir and build-wrapper-bin. The output names and value formats are unchanged. Nothing was run to test it.

