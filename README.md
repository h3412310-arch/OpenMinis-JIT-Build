# OpenMinis dynamic JIT kernel preflight

Manual-only GitHub Actions builds pinned OpenMinis 1a71df0f381cefde80bf912b723de6f9831bc177 and iSH 0fd17a135e78b7a0cf08a4f5831217bbb76ed22f. Only deps/ish and its nested dependencies are initialized. Exactly two executable jit_emit option lines are changed to true.

This is NOT an IPA. Static libraries cannot be injected into an existing Minis 1.17 main executable. Integration requires rebuilding and relinking the host app. iOS dynamic executable-memory/JIT authorization is still required; a successful build does not grant it. Dynamic emission mode has no AOT assembly fallback and may be slower. No performance or on-device functionality claim is made.

Uses only standard macos-15-arm64 GitHub-hosted runner in this public repository; no paid large runner or third-party build service. Artifacts expire after 3 days.
