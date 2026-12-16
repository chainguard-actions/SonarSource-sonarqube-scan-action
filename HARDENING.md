<!-- markdownlint-disable -->

# Hardening Report: SonarSource--sonarqube-scan-action/v9.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **SonarSource--sonarqube-scan-action/v9.0.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Configure paths' step in deprecated-c-cpp/action.yml runs `${GITHUB_ACTION_PATH}/../scripts/configure_paths.sh >> $GITHUB_OUTPUT`. That script echoes key=value lines built from untrusted values without removing newlines: INSTALL_PATH (from inputs.installation-path) in sonar-scanner-dir/sonar-scanner-bin/build-wrapper-dir/build-wrapper-bin, SONAR_HOST_URL (inherited from the calling workflow) in build-wrapper-url, and step-output-derived SONAR_SCANNER_URL/SHA/VERSION. A newline in any of these values lets an attacker inject arbitrary step outputs, such as the build-wrapper download URL or SHA. The values should go through `printf '%s' ... | tr -d '\n\r'` before they are written.

Locations:

- `deprecated-c-cpp/action.yml:69`
- `scripts/configure_paths.sh:79`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

scripts/configure_paths.sh now writes each key=value line to $GITHUB_OUTPUT through a small write_output helper. The helper strips newlines and carriage returns from the value with printf '%s' | tr -d '\n\r', so a newline in the sonar-scanner URL, SHA or directory values can no longer inject extra outputs. The same goes for the build-wrapper URL, which is built from SONAR_HOST_URL, and the build-wrapper directory and binary paths. The output keys and values are otherwise the same as upstream's. In deprecated-c-cpp/action.yml, the 'Setup action outputs' step writes SONAR_HOST_URL to $GITHUB_ENV, two directories to $GITHUB_PATH and two binary paths to $GITHUB_OUTPUT. The finding didn't list these writes, but I sanitized them the same way. Each command output is captured on its own line before it is sanitized, so the step still stops if realpath fails. I also double-quoted the redirect targets. I haven't run the action or any tests after these changes.

