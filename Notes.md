# Cross-Platform Line Ending Policy (LF vs. CRLF)

## Background

ClipResponse is developed across Windows, macOS, Linux, and cloud development environments. GitHub Actions runs acceptance tests on Linux.

Windows traditionally uses CRLF (`\r\n`) line endings, while Linux and macOS use LF (`\n`). Although the source code appears identical, these differences can cause false failures in:

- Protected-code integrity checks.
- Source-code hashing and complexity analysis.
- Source-text assertions.
- Browser test classification checks.
- GitHub workflow validation.

These failures can cause unnecessary debugging, test modifications, and repeated PR acceptance runs.

## Repository Policy

LF shall be the standard line-ending format for source code, tests, documentation, and configuration files across all development environments.

The repository shall enforce this through `.gitattributes`, with explicit exceptions for files that genuinely require CRLF and appropriate protection for binary files.

## Testing Policy

- Local preflight and GitHub PR acceptance must produce consistent results regardless of the operating system.
- Text-based comparisons and logical source identities should tolerate line-ending differences where appropriate.
- Normalization must never conceal actual code changes or weaken protected-code integrity checks.
- Existing test approval requirements remain unchanged.
- Dedicated cross-platform regression tests should verify LF and CRLF compatibility.

## Objective

Eliminate operating-system-dependent false test failures at the repository level rather than repeatedly correcting individual tests.

Agents implementing application features should not need to handle line-ending differences independently.

This policy is pending implementation and verification.