<!-- markdownlint-disable -->

# Hardening Report: SonarSource--sonarqube-scan-action--deprecated-c-cpp/v9.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **SonarSource--sonarqube-scan-action--deprecated-c-cpp/v9.0.0** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Setup action outputs' step in action.yml writes values the caller controls to special environment files without first running printf '%s' ... | tr -d '\n\r' on them. (1) Line 116: echo "SONAR_HOST_URL=${SONAR_HOST_URL}" >> $GITHUB_ENV. SONAR_HOST_URL is inherited from the calling workflow, so a value containing a newline can inject extra environment variables. (2) Lines 120 and 128: echo "${SONAR_SCANNER_BIN_DIR}" >> $GITHUB_PATH and echo "${BUILD_WRAPPER_BIN_DIR}" >> $GITHUB_PATH. Both values come from steps.configure_paths outputs, which are built from inputs.installation-path. (3) Lines 124 and 132: sonar-scanner-binary=${SONAR_SCANNER_BIN} and build-wrapper-binary=${BUILD_WRAPPER_BIN} are written to $GITHUB_OUTPUT. These also come from step outputs built from the input. Fix: strip newlines with printf '%s' "$VAR" | tr -d '\n\r' right before each write.

Locations:

- `action.yml:116`
- `action.yml:120`
- `action.yml:124`
- `action.yml:128`
- `action.yml:132`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Setup action outputs' step, SONAR_HOST_URL, the two bin directories written to GITHUB_PATH and the two binary paths written to GITHUB_OUTPUT now have newlines and carriage returns removed (printf '%s' | tr -d '\n\r') just before each write. Each realpath call stays on its own line, so a failing realpath still stops the step. The file paths are now double-quoted. Nothing was run to test this.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the 'Configure paths' step (action.yml), each env value passed to configure_paths.sh (INSTALL_PATH, OS/ARCH, and all SONAR_SCANNER_* version/URL/SHA values) is now stripped of CR/LF with printf '%s' | tr -d '\n\r' and re-exported before the script runs. A newline injected through installation-path or the version outputs therefore can't add extra entries to $GITHUB_OUTPUT. If the script fails, the step still fails as before. The script isn't in the analysed directory, so the sanitizing is done in the step rather than inside the script. Not run or tested.

