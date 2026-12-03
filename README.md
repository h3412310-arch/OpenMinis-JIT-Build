# OpenMinis-JIT-Build — FROZEN

Status: FROZEN. Preparation and source/workflow draft only. Per the latest user instruction, do not compile, dispatch, rerun, or resume this project without new explicit authorization.

The executable workflow was renamed to .github/workflows/jit-kernel-preflight.yml.disabled. GitHub Actions does not execute this disabled-extension draft. There are no push, pull_request, scheduled or active workflow_dispatch triggers on main.

Historical run 47008951320 was requested before the instruction changed and was CANCELLED on 2026-12-03. It was waiting for a runner before cancellation; no successful build or artifact is claimed. Preserve this history. Repository is not archived and content is retained.

Draft pins OpenMinis 1a71df0f381cefde80bf912b723de6f9831bc177 and iSH 0fd17a135e78b7a0cf08a4f5831217bbb76ed22f. Only deps/ish subtree is initialized. Exactly two executable jit_emit option lines are changed to true; release device arm64 kernel build and Meson option verification are described in the draft, NOT executed as part of freezing.

This is NOT an IPA. Static libraries cannot be injected into an existing Minis 1.17 main executable. A future integration requires rebuilding and relinking the host app. iOS dynamic execution/JIT authorization is still required. Dynamic emission has no AOT assembly fallback and may be slower. No on-device validation or performance claim.

Draft uses only standard macos-15-arm64 in a public repository, not paid large runners or third-party services. No billing settings were changed. No further monitoring or automatic retry is authorized.
