# Security Policy

Thank you for helping keep NSL.SH, Yundera and the people who use them safe.

## Trust model: who can access a box?

Full, verifiable answer, with every claim numbered (C1 to C9) and how to check it on a box or in this code:
https://docusaurus-yunderateam.nsl.sh/docs/trust-and-access

Summary:

- **C1, C2:** Yundera has no SSH access to a box unless its owner turns on **Support access** (auth-console > Access). Turning it off removes the key immediately. Every login is listed in Access > Recent logins.
- **C3:** The provisioning key is rotated during installation. Yundera does not keep it.
- **C4:** Offsite backups are encrypted on the box before upload. The password stays on the box.
- **C5:** App data, files and passwords are not stored on Yundera servers.
- **C6, C7:** **Yundera Login** (sign-in with a Yundera account) and nightly updates are optional and can be turned off by the owner.
- **C8 (known limit):** managed Yundera servers run on machines rented by Yundera (currently Contabo, Germany, EU). Whoever controls the hosting account could power the server off and read its disk. Full disk encryption with an owner-held key is on the roadmap. Apps with their own encryption (Vaultwarden, Seafile encrypted libraries) stay protected.
- **C9:** The owner can leave at any time: Migration moves the whole box to any Ubuntu server, and the full stack is open source and self-hostable.

If you find that the code or a box contradicts one of these claims, report it as a vulnerability (see below) and quote the claim ID.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.** Report it privately, by either:

1. **GitHub private reporting (preferred):** open the repository's **Security** tab and click **Report a vulnerability**.
2. **Email:** contact@yundera.com, with the subject line starting with `[SECURITY]`.

Please include:

- the component and version (or commit) affected
- what an attacker can do, and the conditions needed
- steps to reproduce, or a proof of concept
- any suggested fix, if you have one

You can write in English or French.

## What happens next

| Step | Our target |
| --- | --- |
| We acknowledge your report | within 3 working days |
| We confirm the issue and its severity | within 7 days |
| Fix released, for critical and high severity | within 30 days |
| Fix released, for medium and low severity | in the next regular release |

We keep you informed along the way and agree a disclosure date with you. Once the fix is out, we publish a GitHub security advisory and credit you, unless you prefer to stay anonymous. If no fix is possible within 90 days, we will still disclose the issue together, with the best mitigation available.

## Supported versions

| Component | Receives security fixes |
| --- | --- |
| NSL.SH box template (`mesh-router-template-root`) | the `stable` channel; boxes on automatic updates get fixes with the nightly self-check |
| Maison, Files and other box components | the latest release |
| NSL.SH routing service (gateway, backend, nameserver) | the running service at nsl.sh, patched by us |
| Yundera managed servers | all of them, patched by us without action on your side, unless the owner turned nightly updates off |

If you disabled automatic updates (`MESH_AUTO_UPDATE=false`, or the nightly schedule set to `disabled` in Admin Panel > Health), re-run the installer or run the update manually to get a fix.

## Scope

**In scope:** every repository in the [Yundera organization](https://github.com/Yundera), the nsl.sh routing service, the way our App Store packages and configures apps (for example an app exposed without the login gate, or a default secret shared between boxes), and any mismatch between the code and the claims in our [trust model](https://docusaurus-yunderateam.nsl.sh/docs/trust-and-access).

**Out of scope:**

- vulnerabilities in the apps themselves (Immich, Nextcloud, Jellyfin and others): please report those to their own maintainers. Tell us too if our packaging makes the problem worse.
- denial of service by sheer traffic volume, spam, and social engineering of our team
- reports from automated scanners with no demonstrated impact
- the known limit C8 (hosting account access to the disk), which is documented and on the roadmap

## Testing safely

Test only against a box you own, or our demo at demo.nsl.sh. Do not access other users' data, degrade the shared nsl.sh service, or keep any data you come across. If you act in good faith and follow this policy, we will not take legal action against you, and we will treat your research as authorized.
