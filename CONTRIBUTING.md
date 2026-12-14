# Contributing to Luna Theme

Start with the [install guide](README.md#install). Fork this repository on GitHub if you need a place to push your changes. Use the clone URL of your fork.

## How the source works

The root repository tracks the installer, documentation, and `luna.patch`. The installer checks out a pinned T3 release inside the ignored `t3code/` folder and applies the patch there. The nested checkout has its own Git index. **Run Luna commands from the outer directory.** Never push the nested checkout to upstream.

| Change | Starting point under `t3code/apps/web/src/` |
| --- | --- |
| Sidebar and footer | `components/sidebar/SidebarChrome.tsx`, `SidebarThreadRow.tsx` |
| Composer | `components/chat/ComposerControlsBar.tsx`, `ComposerPrimaryActions.tsx` |
| Environment panel | `components/chat/ThreadDetailsCard.tsx` |
| Account and settings | `components/ProfileAvatar.tsx`, `components/settings/`, `routes/_chat.settings.tsx` |
| Shared appearance | `index.css` |

## Make and test a change

1. Run `./luna dev` and connect the desktop app to the URL it prints.
2. Edit the files inside `t3code/apps/web/`. Use the existing theme tokens, keyboard controls, and reduced-motion preferences. Check both appearances with a narrow sidebar.
3. For a new file, tell the inner Git index to include it with `git -C t3code add -N -- apps/web/src/path/to/file.tsx`. Keep secrets and local configuration out of this directory.
4. Run the commands below. The upstream checks include Chromium browser tests. If Chromium is missing, follow the browser installation instructions in the test output.

```sh
git -C t3code status --short
./luna check
./luna build
./luna export
git diff --stat
git diff -- luna.patch
```

The export captures tracked changes and files marked with intent to add under `apps/web`. It replaces the whole patch. Review additions and deletions before committing in the outer repository. Include a short explanation and screenshots with sample data for visual changes.

## Updating the upstream pin

Use the tag matching **About T3 Code** and verify the full upstream commit. Keep a copy of the previous checkout. Update both `tag` and `commit` in `luna` and the README. Apply the patch to a fresh checkout and reconcile changed APIs, retaining upstream fixes. Run the checks and repeat the installation from a clean directory before proposing an update.

## Community

Be respectful, keep criticism focused on the change, and respect other people's privacy. For security issues, follow [SECURITY.md](SECURITY.md).
