# Vendored MemOS runtime

Source: @memtensor/memos-cloud-dsh-plugin 0.1.3, lib/index.js.
Upstream: https://github.com/MemTensor/MemOS-Cloud-OpenClaw-Plugin/tree/main/packages/dsh
Original SHA-256: 92cb9ad1c6bae2371465f76223a4ab97fd98a46c1800beb559e546adf2591bd1

Panel 1.3.2 rebases the guarded hooks onto the stable lifecycle (global recall by default), including the new internal/config signature and cancellation-aware migration. The panel still supplies private Settings when native registration is absent.

The distributed upstream LICENSE is Apache-2.0 and is preserved in this directory.

The request hook receives the configured user ID separately from the effective user ID so the panel can treat an explicitly configured account email differently from an environment fallback.

1.2.9 additionally imports local memory-quality helpers for balanced candidate/final recall budgets and conservative removal of assistant acknowledgements already contained in the current user messages. Relevance filtering receives validated time/relevance metadata and explicit correction/deduplication rules. These changes do not alter upstream cloud data or host SDK files.
Changes: resolve dependencies through the installed upstream package, with a running-host-entry fallback for optional SDK peers; pass an operation-scoped fetch; inspect the current query and completed turn before truncation; expose client error types for fail-closed filtering; allow a private Settings provider for rc.5 without changing the host service; add six optional relevance-filter settings and filter projected recall before injection, respecting cancellation. Upstream lifecycle structure, serialization, retries, migration and response validation are retained. No global fetch, module path or SDK is patched. Temporary diagnostic file writes are not included in the release.
