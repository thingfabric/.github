# Security policy

This policy applies to every ThingFabric repository that has no
`SECURITY.md` of its own. A repository's own policy takes precedence.

## Reporting a vulnerability

Report a vulnerability privately through GitHub's private vulnerability
reporting: go to the affected repository's **Security** tab and choose
**Report a vulnerability**. Do not open a public issue, pull request or
discussion for it.

Include the affected version, how you run it, what an attacker needs
(network position, credentials, a commissioned controller) and the steps to
reproduce. Never include tokens, pairing codes, passcodes or private keys in
a report; redact them from logs first.

A fix is released as a patch version, and the advisory is published with it.

## Supported versions

Only the newest release of each repository receives fixes.

## Scope

A vulnerability in a dependency belongs to that project. Report it there,
and also here when a ThingFabric project's use of the dependency makes it
exploitable.
