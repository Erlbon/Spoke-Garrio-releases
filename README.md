# Spoke-Garrio releases

Spoke-Garrio is the chat engine of [Roda](https://github.com/Erlbon/Roda), a desktop for Windows. It signs in to your
WhatsApp, Facebook Messenger and Discord accounts, and Roda shows the chats in one window. It is experimental.

You do not start Spoke-Garrio yourself. This repository has only its releases, not its code.

> [!WARNING]
> Do not use an account that you cannot afford to lose. WhatsApp, Facebook and Discord do not allow programs like this
> one. They can close your account, and nothing in Garrio can bring it back.

## Download

You need 64-bit Windows and Roda 0.4.1637 or newer. Let Roda install it:

1. Open the Roda menu.
2. Under **Garrio**, choose **Get Spoke-Garrio...**.

Roda's Settings also have it, on the **Spokes** page, with its updates.

## Your logins and chats

Garrio keeps its data on your PC, in `%LOCALAPPDATA%\purple`. It sends your messages to the service you use, and nothing
to its maker.

- **Saved chats** are encrypted if you make a key. If you lose the key, nobody can open them.
- **The WhatsApp login** and the Messenger keys for encrypted chats are **not encrypted**.
- **Account names, phone numbers and the names of your chats** are **not encrypted**.

> [!WARNING]
> Do not give anyone a copy of that folder, and do not put it in a shared or online folder. With it, another person can
> use your WhatsApp account. If this happened, remove this PC on your phone, under **Linked devices**.

> [!WARNING]
> Know what stays before you choose **Remove** for an account. Your saved chats stay on your PC. A Discord login stays valid
> until you end it in Discord's own settings. **Sign out** for Discord only disconnects, and keeps the login on your PC.

## The files of a release

| File | What it is |
|---|---|
| `Spoke-Garrio-<version>-win-x64.zip` | The program |
| `Spoke-Garrio-<version>-source.zip` | Its source code |
| `Spoke-Garrio-<version>-whatsapp-plugin-source.zip` | The source code of the WhatsApp and Messenger plugin |
| `SHA256SUMS` | The checksums of the files |
| `part.json` | What Roda reads before it installs a release |

## Help and contact

Questions, bugs and ideas: [open an issue](https://github.com/Erlbon/Spoke-Garrio-releases/issues). Everybody can read
the issues. Do not post phone numbers, messages, keys or login files there.

For a security problem, do not open an issue. Use the [contact page](https://erlbon.github.io/contact/).

## Licence

The engine is GPL-2.0-or-later, see [LICENSE](LICENSE). The package as a whole is GPL-3.0, with parts under AGPL-3.0. The
licence texts are in the `licenses` folder of the package.
