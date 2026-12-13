<!-- markdownlint-disable -->

# Hardening Report: sbt--setup-sbt/v1.6.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **sbt--setup-sbt/v1.6.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Set up cache paths' writes SBT_RUNNER_VERSION to $GITHUB_OUTPUT without stripping newlines first. SBT_RUNNER_VERSION comes from the input `${{ inputs.sbt-runner-version }}`. Affected lines include `echo "sbt_toolpath=$RUNNER_TOOL_CACHE/sbt/$SBT_RUNNER_VERSION" >> "$GITHUB_OUTPUT"` (all three OS branches) and `echo "sbt_cachekey=$RUNNER_OS-$RUNNER_ARCH-sbt-runner-$SBT_RUNNER_VERSION-..." >> "$GITHUB_OUTPUT"`. If the value contains a newline, the caller can add extra output keys, such as a different sbt_toolpath or sbt_downloadpath. Fix: set safe=$(printf '%s' "$SBT_RUNNER_VERSION" | tr -d '\n\r') and use $safe in these writes.

Locations:

- `action.yml:27`
- `action.yml:32`
- `action.yml:37`
- `action.yml:42`

### github-env-injection (severity: high)

Step 'Setup PATH' writes `$PWD/sbt/bin` (and `$PWD\\sbt\\bin` on Windows) to $GITHUB_PATH without stripping newlines. $PWD is set by `cd "$SBT_TOOLPATH"`. SBT_TOOLPATH comes from steps.cache-paths.outputs.sbt_toolpath, which contains the input sbt-runner-version. $GITHUB_PATH has no heredoc form, so a newline in the value adds an extra PATH entry. Fix: strip it first with printf '%s' "$PWD/sbt/bin" | tr -d '\n\r'.

Locations:

- `action.yml:245`
- `action.yml:247`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Set up cache paths' step, the script now removes newlines and carriage returns from SBT_RUNNER_VERSION (printf '%s' | tr -d '\n\r') before anything else runs. That covers all its writes to GITHUB_OUTPUT: sbt_toolpath on all three OS branches, and sbt_cachekey. In the 'Setup PATH' step, the value written to GITHUB_PATH ($PWD\sbt\bin on Windows, $PWD/sbt/bin elsewhere) has newlines and carriage returns removed the same way. The strip is a simple pipeline with no command substitution nested inside it, so errexit still works as before. Nothing else was changed. Not tested by running it.

