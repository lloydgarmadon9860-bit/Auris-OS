# Auris OS MDK 2.1

This public repository contains the integrated MDK 2.1 source in `auris-mdk-2.1-source.zip` and the modular Android build workflow.

The workflow builds ten SDK-compatible Android modules on the standard `ubuntu-latest` runner and runs their existing unit tests. APKs and reports are retained as a one-day Actions artifact.

`auris-update-recovery` uses hidden AOSP `RecoverySystem` APIs and is excluded from the public SDK build; it requires AOSP/Soong. Individual APKs are development modules, not a complete Auris OS image. No physical-device flashing is part of this project.
