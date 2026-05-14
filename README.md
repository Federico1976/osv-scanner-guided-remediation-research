# OSV-Scanner Guided Remediation Security Research

## Overview

This repository contains a security research case study focused on the guided remediation workflow of Google OSV-Scanner / OSV-SCALIBR.

The research analyzed how npm lockfile regeneration is performed across different remediation modes, with a specific focus on whether npm lifecycle scripts are consistently disabled when operating on potentially untrusted projects.

The issue was reported through the Google OSS VRP and was closed as a duplicate of an already known bug.

## Research Goal

The goal of this research was to evaluate whether automated and interactive vulnerability remediation workflows maintain the same security hardening when handling untrusted source code.

Security tools often operate on third-party repositories, pull requests, or dependency manifests. For this reason, remediation workflows should be treated as part of the attack surface.

## Affected Area

Project analyzed:

- OSV-Scanner
- OSV-SCALIBR
- Guided remediation
- npm package-lock relock workflow
- Interactive / TUI remediation mode

Relevant component:

```text
guidedremediation/internal/tui/model/state_relock_result.go

Compared safe path:

guidedremediation/guidedremediation.go
Technical Summary

The non-interactive npm relock path uses npm install with --ignore-scripts.

Example:

npm install --package-lock-only --ignore-scripts

Fallback path:

npm install --package-lock-only --legacy-peer-deps --ignore-scripts

This prevents npm lifecycle scripts such as:

preinstall
install
postinstall

from executing during lockfile regeneration.

However, the interactive / TUI relock path performed the equivalent operation without --ignore-scripts.

Example:

npm install --package-lock-only

Fallback path:

npm install --package-lock-only --legacy-peer-deps

This created inconsistent security behavior between two official remediation modes.

Security Impact

The impact falls under developer tooling RCE / supply-chain risk.

A realistic attack scenario could involve:

An attacker submits a malicious npm project or pull request.
The project contains npm lifecycle scripts in package.json.
A maintainer or security engineer runs OSV-Scanner interactive guided remediation.
The user selects the relock workflow.
OSV-Scanner invokes npm without --ignore-scripts.
The attacker-controlled lifecycle script executes locally.

Potential impact includes:

arbitrary command execution on a developer workstation;
exfiltration of environment variables;
theft of GitHub, npm, SSH, or cloud credentials;
modification of the working tree;
tampering with generated remediation output;
lateral movement from a compromised developer environment;
compromise of CI-like environments if interactive remediation is used there.
Why This Matters

The issue is not simply that npm can execute lifecycle scripts. That behavior is already known.

The security-relevant point is the inconsistency:

Non-interactive remediation: hardened with --ignore-scripts
Interactive remediation: equivalent relock operation without --ignore-scripts

Users could reasonably expect both official remediation modes to provide the same safety guarantees for the same npm relock operation.
