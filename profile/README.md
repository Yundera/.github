## Yundera: your own server online, in one click

**Yundera (by Aptero) is a managed Personal Cloud Server: your own server online, with Nextcloud, Immich, Jellyfin and 90+ open-source apps installed in one click on your own domain, with automatic HTTPS. No hardware, no setup, no maintenance. Choose your server plan, 7-day free trial.**

> **Open-source server, paid managed hosting.** Everything that runs on your server is open source (MIT / Apache-2.0). The platform that provisions and operates servers is proprietary. [Full licensing details](https://github.com/Yundera/yundera-root#licensing)

**[Website](https://yundera.com) · [Pricing](https://yundera.com/pricing) · [Demo](https://app.yundera.com/demo) · [Docs](https://docusaurus-yunderateam.nsl.sh/docs/) · [Can Yundera access my data?](https://docusaurus-yunderateam.nsl.sh/docs/trust-and-access) · [Discord](https://discord.gg/f2qQUJBHY6)**

<p align="left">
  <img src="https://yundera.com/web/image/2023-b9ca9f4c/image.png" width="800" alt="Maison, the Yundera dashboard: install open-source apps in one click on your own server" />
</p>

---

### Why we built it

As self-hosters, we were tired of fixing broken updates, applying manual fixes and chasing regressions. Ask yourself:

- That Immich or Nextcloud instance you set up: when did you last update it?
- Those Docker containers running critical services: are they still on last year's versions?
- That backup system you configured: when did you last check that it actually restores?
- Those SSL certificates you set up by hand: are they about to expire?

Self-hosting gives freedom, but maintenance quietly becomes a burden. So we built an open-source Personal Cloud Server stack that makes self-hosting reliable, in two ways to use it:

| | **NSL.SH** | **Yundera** |
|---|---|---|
| **What** | The open-source stack, on your own machine | The same stack, on a server we provide and maintain |
| **Hardware** | Yours: mini PC, Raspberry Pi, NAS, VPS | None |
| **You get** | A subdomain per app (`app-you.nsl.sh`) with HTTPS, even behind CGNAT, no port to open, no DNS to configure. Plus Maison, the App Store, single sign-on with 2FA and nightly self-updates | Everything in NSL.SH, plus a dedicated server, encrypted nightly offsite backups, and maintenance done for you |
| **Price** | Free (MIT) | €19.99/month, 7-day free trial |
| **Start** | [nsl.sh](https://nsl.sh) · [GitHub: NSL-SH](https://github.com/NSL-SH) | [yundera.com](https://yundera.com) |

Think of Yundera as a virtual NAS in one click. If you already self-host, it lets you forget about broken updates and manual fixes. If you are new, it is a safe start: apps you know are maintained, with no domain to configure and no server administration to learn.

---

### What people use it for

- **Your own Google Drive / Dropbox** with Nextcloud or Seafile
- **Your own Google Photos** with Immich
- **Your own Netflix** with Jellyfin, without buying a NAS
- **Your own password manager** with Vaultwarden
- Websites, business tools, docs, automation (n8n) and **self-hosted AI agents and MCP servers**

---

### Trust you can verify

In normal operation, Yundera cannot access your data: no standing SSH access, support access only when you switch it on (every login recorded), and backups encrypted with a password that never leaves your server. The one limit we can't remove yet, physical access to the rented disk, is stated plainly. Every claim has an ID and a way to check it, by hand or with an AI assistant: **[Can Yundera access my data?](https://docusaurus-yunderateam.nsl.sh/docs/trust-and-access)**

You can leave at any time: Migration moves your whole server, apps and data to any Ubuntu machine.

Found a vulnerability? See our [security policy](https://github.com/Yundera/.github/blob/main/SECURITY.md).

---

### How the stack fits together

| Layer | What it does | Repository | License |
|---|---|---|---|
| Routing | Free subdomains, HTTPS, tunnel through CGNAT | [NSL-SH/mesh-router-root](https://github.com/NSL-SH/mesh-router-root) | MIT |
| Box template | Installs and self-updates everything below | [mesh-router-template-root](https://github.com/Yundera/mesh-router-template-root) | MIT |
| Sign-in | Single sign-on (Dex + Authelia) with 2FA, one login for every app | [mesh-router-template-root](https://github.com/Yundera/mesh-router-template-root) | MIT |
| Dashboard | Maison: home screen, App Store, backups, domains, resource history | [NSL-SH/Maison](https://github.com/NSL-SH/Maison) | MIT |
| App login | AppShield: SSO, password or token login in front of every app | [NSL-SH/AppShield](https://github.com/NSL-SH/AppShield) | MIT |
| Files | Web file manager: uploads, previews, text editing | [NSL-SH/files](https://github.com/NSL-SH/files) | MIT |
| Apps | Curated App Store, configurations reviewed and kept up to date | [AppStore](https://github.com/Yundera/AppStore) | Apache-2.0 |

Architecture, all packages and licensing: **[yundera-root](https://github.com/Yundera/yundera-root)**.

---

### Contributing

- **Maintain apps and get rewarded:** [Creator Program](https://yundera.com/creator-program)
- **Add an app:** [Contributing to the App Store](https://docusaurus-yunderateam.nsl.sh/docs/developer-guide/overview/)
- **Report bugs** on [Discord](https://discord.gg/f2qQUJBHY6) or in any repository's Issues
- Submit pull requests, review app configurations, and share feedback from real use
- Join our **monthly self-hosting meetups in Paris**

### Resources

- 📚 [Documentation](https://docusaurus-yunderateam.nsl.sh/docs/)
- ✍️ [Blog and tutorials](https://yundera.com/blog/tutorial-1)
- 📰 [Tech News Digest](https://ghost-yunderalabs.nsl.sh)
- 💬 [Discord](https://discord.gg/f2qQUJBHY6)

---

### Our philosophy

- Self-hosting should be accessible, not reserved for experts
- Open-source tools are powerful when they are easy to use
- Trust should be verifiable, not assumed
- Owning your data means owning your freedom

Yundera is made by **Aptero SAS**, a French company in Paris and Seoul. Thanks for stopping by. If you like self-hosting, you are in the right place 🙂
