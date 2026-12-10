<!-- markdownlint-disable -->

# Hardening Report: aws-actions--aws-secretsmanager-get-secrets/v4.0.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **aws-actions--aws-secretsmanager-get-secrets/v4.0.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub expression is placed directly inside a run: script in the internal composite action, in step 'Determine role to assume': `if [ "${{ github.event_name }}" == "push" ]; then`. Fix: pass the value in through env (or use the built-in $GITHUB_EVENT_NAME) and quote it in the script.

Locations:

- `.github/actions/build/action.yml:20`

### unpinned-uses (severity: high)

The internal composite action references an action by a version tag, not a full commit SHA: `uses: aws-actions/configure-aws-credentials@v6`. Fix: pin it to a 40-character commit SHA and keep the tag as a comment.

Locations:

- `.github/actions/build/action.yml:28`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, unpinned-uses

**Notes:**

In .github/actions/build/action.yml: moved github.event_name into the step's env as EVENT_NAME and referenced it quoted in the script; pinned aws-actions/configure-aws-credentials@v6 to dc15517bef6b1d2dbba9c6871a971c61ecfbc08e # v6.

