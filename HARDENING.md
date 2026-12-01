<!-- markdownlint-disable -->

# Hardening Report: SonarSource--sonarqube-scan-action/v8.5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **SonarSource--sonarqube-scan-action/v8.5.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. deprecated-c-cpp/action.yml, step 'Configure paths': the line `run: ${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh >> $GITHUB_OUTPUT` sends the script's whole stdout to $GITHUB_OUTPUT. The script echoes values built from untrusted sources without `printf '%s' ... | tr -d '\n\r'`: INSTALL_PATH (from inputs.installation-path) in sonar-scanner-dir, sonar-scanner-bin, build-wrapper-dir and build-wrapper-bin; SONAR_HOST_URL (inherited from the calling workflow's environment) in build-wrapper-url; and the steps.*.outputs-derived SONAR_SCANNER_URL_*/SHA_* values. If any of these contains a newline, the caller can inject extra step outputs.

Locations:

- `scripts/configure_paths.sh:82`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed scripts/configure_paths.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/scripts/configure_paths.sh b/scripts/configure_paths.sh
index 82e6a5d..52d4b56 100755
--- a/scripts/configure_paths.sh
+++ b/scripts/configure_paths.sh
@@ -75,15 +75,22 @@ case ${OS} in
 esac
 
 
-echo "sonar-scanner-url=${SONAR_SCANNER_URL}"
-echo "sonar-scanner-sha=${SONAR_SCANNER_SHA}"
+# Strip CR/LF so values cannot inject extra step outputs.
+emit_output() {
+  local name="$1" value
+  value=$(printf '%s' "$2" | tr -d '\n\r')
+  printf '%s=%s\n' "$name" "$value"
+}
+
+emit_output "sonar-scanner-url" "${SONAR_SCANNER_URL}"
+emit_output "sonar-scanner-sha" "${SONAR_SCANNER_SHA}"
 
 SONAR_SCANNER_DIR="${INSTALL_PATH}/sonar-scanner-${SONAR_SCANNER_VERSION}-${SONAR_SCANNER_SUFFIX}"
-echo "sonar-scanner-dir=${SONAR_SCANNER_DIR}"
-echo "sonar-scanner-bin=${SONAR_SCANNER_DIR}/bin/${SONAR_SCANNER_NAME}"
+emit_output "sonar-scanner-dir" "${SONAR_SCANNER_DIR}"
+emit_output "sonar-scanner-bin" "${SONAR_SCANNER_DIR}/bin/${SONAR_SCANNER_NAME}"
 
 BUILD_WRAPPER_DIR="${INSTALL_PATH}/build-wrapper-${BUILD_WRAPPER_SUFFIX}"
-echo "build-wrapper-url=${SONAR_HOST_URL%/}/static/cpp/build-wrapper-${BUILD_WRAPPER_SUFFIX}.zip"
-echo "build-wrapper-dir=${BUILD_WRAPPER_DIR}"
-echo "build-wrapper-bin=${BUILD_WRAPPER_DIR}/${BUILD_WRAPPER_NAME}"
+emit_output "build-wrapper-url" "${SONAR_HOST_URL%/}/static/cpp/build-wrapper-${BUILD_WRAPPER_SUFFIX}.zip"
+emit_output "build-wrapper-dir" "${BUILD_WRAPPER_DIR}"
+emit_output "build-wrapper-bin" "${BUILD_WRAPPER_DIR}/${BUILD_WRAPPER_NAME}"
 

```

Locations:

- `scripts/configure_paths.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

Put the previous harden's fix back into scripts/configure_paths.sh. A new emit_output helper removes CR/LF from each value (printf '%s' | tr -d '\n\r') and then prints name=value. All eight outputs now go through it, so a newline in installation-path, SONAR_HOST_URL or the scanner URL/SHA values can no longer add extra step outputs. Output names and how the values are built are unchanged. I didn't touch deprecated-c-cpp/action.yml, which writes the script's output to $GITHUB_OUTPUT, and I haven't run the script.

