# bASICs VM Nix Build

NixOS system definition for the bASICs EDA desktop VM.

This repository owns the reproducible VM build: tools, PDKs, desktop configuration,
managed examples/templates/docs wiring, and validation scripts. Course content is
pulled from the pinned `basics-content` flake input.


## Build

```bash
./scripts/build-vm x86_64
```

Outputs are written to `out/` by the local scripts and should not be committed.

## Update course content

```bash
./scripts/update-content
```

This updates the locked `basics-content` input.
