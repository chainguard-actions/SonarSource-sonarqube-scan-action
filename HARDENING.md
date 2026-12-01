<!-- markdownlint-disable -->

# Hardening Report: SonarSource--sonarqube-scan-action/v8.5.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **SonarSource--sonarqube-scan-action/v8.5.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. deprecated-c-cpp/action.yml, step 'Configure paths': `run: ${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh >> $GITHUB_OUTPUT` sends the script's output straight to GITHUB_OUTPUT. That output contains values built from untrusted data: INSTALL_PATH (from inputs.installation-path), step outputs, and SONAR_HOST_URL, which the calling workflow sets and the composite action inherits. These include sonar-scanner-dir, sonar-scanner-bin, build-wrapper-url, build-wrapper-dir and build-wrapper-bin. None of them go through `printf '%s' ... | tr -d '\n\r'` first, so a newline in a value can inject extra outputs.

Locations:

- `scripts/configure_paths.sh:82`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed scripts/configure_paths.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/scripts/configure_paths.sh b/scripts/configure_paths.sh
index 82e6a5d..ac30e66 100755
--- a/scripts/configure_paths.sh
+++ b/scripts/configure_paths.sh
@@ -75,15 +75,21 @@ case ${OS} in
 esac
 
 
-echo "sonar-scanner-url=${SONAR_SCANNER_URL}"
-echo "sonar-scanner-sha=${SONAR_SCANNER_SHA}"
+# Write a key=value output line with CR/LF stripped from the value so that
+# untrusted data cannot inject additional outputs.
+write_output() {
+  printf '%s=%s\n' "$1" "$(printf '%s' "$2" | tr -d '\n\r')"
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

I put back the previous harden's fix in scripts/configure_paths.sh. The script's output goes straight into $GITHUB_OUTPUT, so I added a small write_output helper that removes newline and carriage-return characters (CR/LF) from each value before writing the key=value line. All seven outputs now go through it: sonar-scanner-url/sha/dir/bin and build-wrapper-url/dir/bin. A newline hidden in installation-path, SONAR_HOST_URL or the other inputs can no longer add extra outputs. Nothing else in the script changed, and the step in deprecated-c-cpp/action.yml that runs it is untouched. I haven't run the action to check the change.

