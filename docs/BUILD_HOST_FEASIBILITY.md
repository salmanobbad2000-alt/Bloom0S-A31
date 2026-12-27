# Build Host Feasibility

Date: 2026-12-27
Project: BloomOS-A31 / OP4C7D
Purpose: establish the minimum infrastructure gate before attempting an Android 12L build.

## Official Android build requirements

The Android Open Source Project build-environment documentation specifies:

- 64-bit x86 Linux workstation.
- At least 400 GB of free disk space for checkout and build output.
- At least 64 GB RAM.
- Ubuntu 18.04 or later for Android 11 and newer, or another supported 64-bit Linux distribution meeting the documented requirements.

Reference: https://source.android.com/docs/setup/start/requirements

These are upstream AOSP workstation requirements. They are a planning baseline, not a guarantee that this device tree or vendor image will build successfully.

## Standard GitHub-hosted runner comparison

GitHub's current standard Linux runner documentation lists the standard `ubuntu-latest` runner as 4 CPUs, 16 GB RAM, and 14 GB SSD storage. This is far below the documented AOSP build host requirements, especially for storage and memory.

References:
- https://docs.github.com/en/actions/reference/runners/github-hosted-runners
- https://docs.github.com/en/actions/reference/limits

Conclusion: a normal GitHub-hosted Actions runner is not a suitable host for a complete Android 12L source checkout and ROM build. GitHub Actions can still be used for lightweight repository checks, manifest/XML validation, and documentation checks.

## Project status and safe next gate

- No cloud build provider has been selected.
- No paid service has been enabled or purchased.
- No build workflow has been created or started.
- The repository currently contains source audits and pinned manifest information; it does not contain a built ROM.
- Do not attempt a full build until a suitable Linux x86_64 environment and adequate persistent storage are confirmed.
- Before any build, verify the exact available RAM, free disk space, CPU architecture, Linux distribution, and storage persistence.
- A successful source build would still require separate compatibility, security, and device validation. It must not be treated as proof that the result is safe or ready to install.

## Current result

**Build-host feasibility: BLOCKED pending a suitable Linux x86_64 environment.**

This document records infrastructure requirements only. It does not authorize device modification, flashing, repartitioning, or installation.
