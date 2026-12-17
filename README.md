<div align="center">

<img src="snap/gui/nimbra.png" alt="Nimbra logo" width="128" />

# Nimbra

**A keyboard-first desktop email client.**

[![nimbra](https://snapcraft.io/nimbra/badge.svg)](https://snapcraft.io/nimbra)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Nimbra](https://nimbra.me), a native email client for Gmail, Outlook and IMAP.

</div>

---

## Getting Started

<a href="https://snapcraft.io/nimbra"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install nimbra
sudo snap connect nimbra:password-manager-service
```

Open Nimbra from your application menu and add your account. Nimbra stores sign-ins in your desktop keyring. You can turn off anonymous usage counts in **Settings → Privacy**.

## Configure

There are no `snap set` options.

## Limitations

- Accounts need the desktop keyring through `password-manager-service`, which is not connected automatically.

## Build

This snap uses the [official Linux releases](https://github.com/nimbra-mail/desktop/releases) to preserve the upstream sign-in configuration for Google and Microsoft.

```bash
git clone https://github.com/sidalit/nimbra-snap.git
cd nimbra-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/nimbra-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/nimbra-mail/desktop/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/nimbra-snap/blob/main/LICENSE).
