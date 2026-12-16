<!-- markdownlint-disable -->

# Hardening Report: sbt--setup-sbt/v1.6.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **sbt--setup-sbt/v1.6.1** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Set up cache paths' writes values built from SBT_RUNNER_VERSION to $GITHUB_OUTPUT without sanitizing them first. SBT_RUNNER_VERSION is set from ${{ inputs.sbt-runner-version }} in the env block. The writes are sbt_toolpath on lines 27, 32 and 37, and sbt_cachekey on line 42, e.g. `echo "sbt_toolpath=$RUNNER_TOOL_CACHE/sbt/$SBT_RUNNER_VERSION" >> "$GITHUB_OUTPUT"`. If the input contains a newline, the caller can inject extra output keys, and later steps use these outputs as paths. Fix: run `safe=$(printf '%s' "$SBT_RUNNER_VERSION" | tr -d '\n\r')` before the writes and write `$safe` instead.

Locations:

- `action.yml:27`
- `action.yml:32`
- `action.yml:37`
- `action.yml:42`

### github-env-injection (severity: high)

Step 'Setup PATH' writes `$PWD` to $GITHUB_PATH after `cd "$SBT_TOOLPATH"`. SBT_TOOLPATH comes from steps.cache-paths.outputs.sbt_toolpath, which is built from inputs.sbt-runner-version, and an earlier step creates that directory with `mkdir -p "$SBT_TOOLPATH"`. So the PATH entry comes from workflow-controlled data and is written without the `printf '%s' ... | tr -d '\n\r'` step. A directory name with a newline in it would add extra PATH entries. The offending lines are `echo "$PWD\\sbt\\bin" >> "$GITHUB_PATH"` and `echo "$PWD/sbt/bin" >> "$GITHUB_PATH"`.

Locations:

- `action.yml:219`
- `action.yml:221`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

'Set up cache paths': SBT_RUNNER_VERSION is now stripped of newlines (printf '%s' | tr -d '\n\r') before any write to GITHUB_OUTPUT, which covers sbt_toolpath and sbt_cachekey. 'Setup PATH': $PWD is stripped the same way before it is written to GITHUB_PATH, on both Windows and non-Windows. Nothing else changed.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

The 'Set up cache paths' step now strips CR/LF from every inherited variable before it writes anything to $GITHUB_OUTPUT: RUNNER_TOOL_CACHE, RUNNER_TEMP, LOCALAPPDATA, HOME, RUNNER_OS, RUNNER_ARCH and JDK_VERSION, plus SBT_RUNNER_VERSION as before. Each one is cleaned in place with printf '%s' ... | tr -d '\n\r', so the echo lines that write the outputs are unchanged. On real runners these values contain no newlines, so the outputs come out the same as before. Nothing was run to test this.

