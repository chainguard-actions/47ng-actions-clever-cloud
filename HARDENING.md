<!-- markdownlint-disable -->

# Hardening Report: 47ng--actions-clever-cloud/v2.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **47ng--actions-clever-cloud/v2.2.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action references a mutable image tag instead of a SHA digest: `image: docker://ghcr.io/47ng/actions-clever-cloud:2.2.0`. Pin it to a digest, e.g. `docker://ghcr.io/47ng/actions-clever-cloud@sha256:<digest> # 2.2.0`.

Locations:

- `action.yml:61`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 70b9ed9..6b8d8f1 100644
--- a/action.yml
+++ b/action.yml
@@ -60,4 +60,4 @@ outputs:
     description: Whether the deployment wait reached the configured timeout.
 runs:
   using: docker
-  image: docker://ghcr.io/47ng/actions-clever-cloud:2.2.0 # x-release-please-version
+  image: docker://ghcr.io/47ng/actions-clever-cloud:2.2.0@sha256:a7c6d3b17ed552a0322b0c22da90c06f576a00404be40666723afd9078617a37 # x-release-please-version

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/47ng/actions-clever-cloud:2.2.0@sha256:a7c6d3b17ed552a0322b0c22da90c06f576a00404be40666723afd9078617a37 (digest verified via registry lookup, matches prior harden), keeping docker:// scheme and inline tag.

