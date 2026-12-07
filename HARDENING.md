<!-- markdownlint-disable -->

# Hardening Report: 47ng--actions-clever-cloud/v2.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **47ng--actions-clever-cloud/v2.3.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag, not a SHA digest: `image: docker://ghcr.io/47ng/actions-clever-cloud:2.3.0`. Pin it to an immutable digest, e.g. `docker://ghcr.io/47ng/actions-clever-cloud@sha256:<digest> # 2.3.0`.

Locations:

- `action.yml:69`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index c8c7082..64d8911 100644
--- a/action.yml
+++ b/action.yml
@@ -66,4 +66,4 @@ outputs:
     description: Whether the deployment wait reached the configured timeout.
 runs:
   using: docker
-  image: docker://ghcr.io/47ng/actions-clever-cloud:2.3.0 # x-release-please-version
+  image: docker://ghcr.io/47ng/actions-clever-cloud:2.3.0@sha256:719e46d298198956b3f6738577880e6037c2b6127d981f632e2fffaa50cccbb8 # x-release-please-version

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://ghcr.io/47ng/actions-clever-cloud:2.3.0@sha256:719e46d298198956b3f6738577880e6037c2b6127d981f632e2fffaa50cccbb8. I kept the docker:// scheme and the tag inline, and left the x-release-please-version comment in place. The digest came from a registry lookup and matches the one the previous harden used.

