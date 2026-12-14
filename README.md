<p align="center">
  <img src="docs/luna.svg" width="82" height="82" alt="">
</p>

<h1 align="center">Luna Theme</h1>

<p align="center">
  A quieter workspace for T3 Code desktop.<br>
  A focused thread view, a compact composer, and settings that feel at home on a Mac.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#connect-to-t3">Connect to T3</a> ·
  <a href="#live-development">Live development</a> ·
  <a href="#update-luna">Update</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

<p align="center">
  <a href="https://github.com/masonxxyz/luna-theme/actions/workflows/ci.yml"><img alt="Build Luna" src="https://github.com/masonxxyz/luna-theme/actions/workflows/ci.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-7465ce"></a>
</p>

**Luna is an unofficial custom frontend.** It is independent of T3 Tools, Inc., which does not maintain, endorse, or sponsor this project.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/account-dark.png">
  <img src="docs/account-light.png" alt="Luna’s Account page with a profile card, sidebar navigation, display name, and connection settings" width="100%">
</picture>

[Light appearance](docs/account-light.png) · [Dark appearance](docs/account-dark.png) · Sample profile shown

## What changes

- **Sidebar** — A solid white selection in light mode and a shaded selection in dark mode. Your avatar opens Settings. Open Pull requests, Issues, and Usage from the footer and track update progress there.
- **Conversation** — A framed thread surface with a shared title bar and more room for messages. Scroll with the trackpad, mouse, or keyboard.
- **Composer** — The plus button and model picker sit together. Voice and send controls have distinct shapes and textured active states.
- **Environment panel** — A raised panel animates when toggled and stays put as you switch threads.
- **Settings** — Browse grouped preferences, edit your local profile, and reach providers, environments, and sharing from Account.

## Install

These commands target **macOS or Linux with Bash and Git**. The tested desktop version is [`0.1.17-nightly.20261214.6195`](https://github.com/pingdotgg/t3code/tree/939a15fda5bc66202e942b5b9e6638cb445ea568). Compare it with **About T3 Code** before installing. Other versions may expect different desktop or server APIs.

> [!IMPORTANT]
> A custom frontend runs with desktop privileges and can access conversations, connected environments, and commands. Review [the installer](luna) and [the source changes](luna.patch) before trusting them. Save any unsent drafts before switching. Read [T3’s custom frontend guide](https://t3.codes/docs/custom-frontends) for details.

### 1. Install the build tools

Check for Git and [Vite+](https://viteplus.dev/guide/).

```sh
git --version
vp --version
```

If Git is missing on macOS, run `xcode-select --install` and complete the prompt. If `vp` is missing, use the Vite+ installer below and reopen your terminal.

```sh
curl -fsSL https://vite.plus | bash
```

### 2. Clone and build

These examples use `~/code/luna`. If you already have a checkout, keep it where it is and run the commands from that folder.

```sh
mkdir -p "$HOME/code"
git clone https://github.com/masonxxyz/luna-theme.git "$HOME/code/luna"
cd "$HOME/code/luna"
./luna install
```

The installer fetches one upstream release, verifies its commit, applies Luna, installs locked dependencies, and builds the web frontend. The first install downloads the upstream workspace and can take several minutes. It uses the desktop app’s existing server and connection settings.

The last line prints the absolute folder to give T3. To print it again from the Luna folder, run `printf '%s/dist\n' "$PWD"`.

## Connect to T3

| Workflow | Paste into **View → Use Custom Frontend…** | Keep a terminal open? |
| --- | --- | --- |
| Everyday use | The absolute path printed by `./luna install`, ending in `/luna/dist` | No |
| Live editing | `http://127.0.0.1:5733/` after starting `./luna dev` | Yes |

### Everyday use

1. In the Luna folder, copy the build path. On macOS, run the following command.

   ```sh
   printf '%s/dist' "$PWD" | pbcopy
   ```

2. Open the desktop app and choose **View → Use Custom Frontend…**. On Linux, press **Alt** if the menu is hidden.
3. Paste the absolute path or choose **Browse…** and select the `dist` folder containing `index.html`. Select the folder itself. A GitHub repository URL, a Pages site, and an individual HTML file will not work here.
4. Check the path in the confirmation and choose **Trust and Use** if you trust this build.
5. After the window reloads, look for the profile button at the bottom left and the plus button beside the model picker. Close the terminal. Keep the build folder in place.

T3 remembers the folder on this device and watches for a new build. Moving the folder requires selecting its new path again.

### Personalize your workspace

Click the profile button at the lower left, then click your name at the top of Settings. With a local profile, enter a display name and choose a photo. Luna saves a small thumbnail on this device. Without a photo, it shows initials or a profile symbol. Signed-in users can open **Manage account** from the same page.

Use **Settings → Appearance** to change the theme. Under **Settings → General → Sidebar → Navigation entries**, choose which of **Pull requests**, **Issues**, and **Usage** appear beside your profile. Pull requests and Issues appear when supported by a connected environment.

## Live development

After installation, start the local frontend if you want to see source edits immediately.

```sh
cd "$HOME/code/luna"
./luna dev
```

Wait for the **Local** line. Paste this URL into **View → Use Custom Frontend…** and confirm the source.

```text
http://127.0.0.1:5733/
```

Keep that terminal open. Edit `t3code/apps/web/src/` to see changes. The development server listens on this computer only. It uses T3’s Vite plugin, which a general static file server lacks.

When finished, press **Ctrl+C**, run `./luna build`, then choose the printed folder in **Use Custom Frontend…** to return to everyday use.

## Update Luna

Check [the changelog](CHANGELOG.md) and the installed desktop version first. From an unmodified Luna checkout, review and apply the latest changes.

```sh
cd "$HOME/code/luna"
git fetch origin
git diff HEAD..origin/main -- luna luna.patch
git merge --ff-only origin/main
./luna install
```

Press **q** to exit the diff viewer. The installer keeps the current build available until the replacement succeeds. If the upstream version changed, keep the old source directory as a backup and rerun installation.

```sh
mv t3code "t3code-backup-$(date +%Y%m%d-%H%M%S)"
./luna install
```

If you edit Luna yourself, follow the [contributor workflow](CONTRIBUTING.md) to export and save your changes **before** updating. The desktop updater updates the host app. Update Luna separately when a compatible revision is available.

## Switch back or uninstall

**View → Restore Bundled Frontend** returns to the built-in interface, even if Luna cannot load. On the load error screen, choose **Use bundled frontend**. Stop any dev server with **Ctrl+C**. To uninstall, move the Luna directory to the Trash after saving any source edits you want to keep. Leave your desktop app’s data directory alone.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| `vp: command not found` | Reopen the terminal after installing Vite+ and run `vp --version`. |
| T3 rejects the folder | Run `cd "$HOME/code/luna" && test -s dist/index.html && printf '%s/dist\n' "$PWD"`. If nothing prints, rerun `./luna install`. |
| Port 5733 is busy | Run `LUNA_PORT=5734 ./luna dev` and use `http://127.0.0.1:5734/`. |
| Live edits stop appearing | Restart `./luna dev` in the same checkout. Check the **Local** URL and reselect it if needed. |
| Edits do not appear in folder mode | Run `./luna build`. If the app was using a different folder, select the path printed by the build. |
| A desktop update breaks Luna | Restore the bundled frontend, compare versions, then install a matching Luna revision. |
| Installer reports local edits | Preserve the checkout and inspect `git -C t3code status --short`. See [Contributing](CONTRIBUTING.md) before replacing any files. |

Still stuck? [Report a bug](https://github.com/masonxxyz/luna-theme/issues/new/choose) with the desktop version and a redacted reproduction. [Report security issues privately](SECURITY.md).

## Source and license

Luna ships a reviewable source patch against [the upstream T3 Code project](https://github.com/pingdotgg/t3code). The generated checkout, installed dependencies, and build output stay on your machine. See [CONTRIBUTING.md](CONTRIBUTING.md) for the source map and development workflow.

Copyright © 2026 Cognify Design LLC. [MIT licensed](LICENSE). Upstream copyrights are retained. T3 Code and T3 Connect are trademarks of T3 Tools, Inc. See the [upstream branding policy](https://github.com/pingdotgg/t3code/blob/939a15fda5bc66202e942b5b9e6638cb445ea568/TRADEMARK.md).
