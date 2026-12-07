<!-- markdownlint-disable -->

# Hardening Report: 47ng--actions-clever-cloud/v2.1.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **47ng--actions-clever-cloud/v2.1.5** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action whose runs.image uses a mutable tag rather than a SHA digest: `image: docker://ghcr.io/47ng/actions-clever-cloud:2.1.5`. Pin it to an immutable digest, e.g. `docker://ghcr.io/47ng/actions-clever-cloud@sha256:<digest> # 2.1.5`.

Locations:

- `action.yml:60`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index f835199..109d4d5 100644
--- a/action.yml
+++ b/action.yml
@@ -57,4 +57,4 @@ inputs:
       If not set, the Clever Cloud CLI default (error) will be used.
 runs:
   using: docker
-  image: docker://ghcr.io/47ng/actions-clever-cloud:2.1.5 # x-release-please-version
+  image: docker://ghcr.io/47ng/actions-clever-cloud:2.1.5@sha256:7815cc180fa1762efa1f7a2d62a860d87a37fe7d2e8aa9b31dc0b56b6107f2b7 # x-release-please-version

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/47ng/actions-clever-cloud:2.1.5@sha256:7815cc180fa1762efa1f7a2d62a860d87a37fe7d2e8aa9b31dc0b56b6107f2b7. The docker:// scheme, the inline tag and the release-please comment are unchanged. The digest came from a registry lookup and matches the one the previous harden used.

