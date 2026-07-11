# Security Policy

ASSMBLR GbR takes the security of the Smart Office Status Lamp and its "Blaze"
PC software seriously. We appreciate coordinated disclosure of vulnerabilities
and will not take legal action against good-faith security research (see
Safe Harbor below).

## Scope

- **Blaze** PC software (Windows, macOS) including its update mechanism
- **Lamp firmware** and the USB/serial update path
- Release artifacts published in
  [A55MBLR/Blaze-Releases](https://github.com/A55MBLR/Blaze-Releases)

## How to report a vulnerability

**Preferred channel:** GitHub Private Vulnerability Reporting —
[Report a vulnerability](https://github.com/A55MBLR/Blaze-Releases/security/advisories/new)
in the public `Blaze-Releases` repository. Reports are visible only to the
maintainers.

**Alternative channel (no GitHub account needed):**
`info.assmblr@gmail.com`

Please include: affected component and version, reproduction steps or PoC,
and impact assessment if available. Please do **not** open public issues for
security problems.

## What to expect (our commitments)

| Step | Target |
|------|--------|
| Acknowledgement of your report | within 3 business days |
| Initial assessment / severity triage | within 7 days |
| Status updates | at least every 14 days until resolution |
| Fix & free security update | severity-based targets: Critical/High 14 days, Medium 30 days, Low 90 days |
| Coordinated public disclosure | within 90 days of the report, or earlier once a fix is released — coordinated with the reporter |

Security updates are provided **free of charge** for all supported versions
during the declared support period. Fixed vulnerabilities are disclosed via
GitHub Security Advisories and the release notes in `Blaze-Releases`, with
credit to the reporter (opt-in).

## Supported versions

| Version | Supported |
|---------|-----------|
| Latest release (per channel: `win-x64-stable`, `osx-arm64-stable`) | ✅ |
| Older releases | ❌ — please update to the latest release |

## Safe Harbor

We consider good-faith security research conducted in accordance with this
policy to be authorized. We will not pursue legal action for research that:
stays within the scope above, avoids privacy violations and service
disruption, does not exfiltrate more data than necessary to demonstrate the
issue, and gives us reasonable time to remediate before public disclosure.
