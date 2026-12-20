# Security Policy

## Supported Versions

Security reports are accepted for the latest version on the `main` branch. Other versions may not receive security fixes; please upgrade to the latest version before reporting an issue when practical.

| Version | Supported |
| --- | --- |
| Latest `main` | Yes |
| Older versions | No guarantee |

## Reporting a Vulnerability

Please report suspected vulnerabilities privately using GitHub's **Report a vulnerability** feature on this repository's **Security** tab. Do not open a public issue or pull request for an unpatched vulnerability.

Include the affected version or commit, relevant configuration and environment, a clear description of the impact, and reproduction steps or a proof of concept that uses only systems you own or are explicitly authorized to test. Remove credentials, private keys, host details, and other sensitive information from reports and logs. Do not include live targets or data from third parties.

The maintainer will review the report and may follow up through GitHub. Please allow time for investigation and coordinated disclosure; no fixed response or resolution time is guaranteed.

## Safe and Authorized Use

CORVUS provides command-and-control capabilities and supports network transports including TCP, HTTP, TLS, HTTPS, and mutual TLS. Use it only in isolated labs or engagements with explicit authorization and a clearly defined scope. Protect server and agent credentials, certificates, and private keys; restrict network access to the controller; and securely remove test data and infrastructure when an exercise is complete. Encrypted transport does not replace authorization or network isolation.