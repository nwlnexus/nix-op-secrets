# nix-op-secrets

Part of **olympus-suite**. Suite-wide rules and the repo map come from the `olympus-suite` plugin (olympus-private marketplace); this file holds only this repo's own rules.

Nix flake modules (`hmModules.default`, `darwinModules.default`) that write 1Password secrets to disk at activation time. Layout: `modules/`, `lib/`, `scripts/`, `tests/`, `docs/`.

- Test loop for any change to `lib/`, `modules/` or the activation script: `nix flake check` (hermetic, mocked `op`, about 5 s). The Parallels VM test (`scripts/test-vm.sh`) is opt-in and Mac-only.
- Templates live in the world-readable Nix store: they may contain only `op://` references, never literal secret values.
- Per-secret `account` without a matching `serviceAccountTokenCommand` drops the module-level token by design; do not change that without updating the README's Auth section.
- This repo is public: no real vault or item names, tokens, hostnames or addresses in docs, tests, commits or PRs. Use obvious placeholders.
- The owner merges PRs in this repo.
