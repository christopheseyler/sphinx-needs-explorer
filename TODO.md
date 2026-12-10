# TODO

Remaining operations for the **Sphinx-Needs Explorer** fork (`christopheseyler.sphinx-needs-explorer`).
Current state: version **0.5.0** is committed on `main`, and the
[v0.5.0 release](https://github.com/christopheseyler/sphinx-needs-explorer/releases/tag/v0.5.0) is on GitHub with
its `.vsix` file. The extension is **not yet on the VS Code Marketplace**.

## 1. Publish on the VS Code Marketplace

1. **Create the publisher** `christopheseyler` on <https://marketplace.visualstudio.com/manage>
   (sign in with a Microsoft account). The ID must match the `publisher` field of `package.json`.
2. **Create a Personal Access Token** in Azure DevOps (<https://dev.azure.com>, *User settings > Personal access
   tokens*):
   - Organization: **All accessible organizations**
   - Scopes: **Custom defined > Marketplace > Manage**
   - Keep the token in a password manager: it is shown only once.
3. **Log in and publish** from the repository root:

   ```
   npx @vscode/vsce login christopheseyler
   npx @vscode/vsce publish
   ```

   `vsce publish` runs `npm run compile` (the `vscode:prepublish` script), packages and uploads the version of
   `package.json`. To upload an existing package instead: `npx @vscode/vsce publish --packagePath sphinx-needs-explorer-0.5.0.vsix`.
4. **Check the Marketplace page**: icon, README (images are loaded from the GitHub `main` branch), links to the
   repository and issues.
5. Once published, update the Quick Start of the README if needed (install from the Marketplace).

For the next versions: bump `version` in `package.json`, add a `CHANGELOG.md` entry, commit, then
`npx @vscode/vsce publish` and a GitHub release with the `.vsix`.

## 2. Optional: publish on Open VSX

For VSCodium, Cursor, Gitpod and other editors that do not use the Microsoft Marketplace:

1. Sign in on <https://open-vsx.org> with GitHub, sign the Eclipse publisher agreement, create an access token.
2. Create the namespace and publish:

   ```
   npx ovsx create-namespace christopheseyler -p <token>
   npx ovsx publish sphinx-needs-explorer-0.5.0.vsix -p <token>
   ```

## 3. Inform the original authors

Send the drafted email to the useblocks authors to tell them about the fork (link to
<https://github.com/christopheseyler/sphinx-needs-explorer>, not affiliated, thanks for the original work).
Not sent yet.

## 4. Validate the links graph in VS Code

The 0.5.0 links graph was checked outside VS Code (webview rendered in a browser on a real `needs.json`), not yet
inside VS Code. To check after reloading the window:

- graph icon on a need in the **Explorer** and **Sphinx-Needs Current** views;
- *Sphinx-Needs: Show Links Graph of Need at Cursor* in the context menu of a `.rst` file;
- `maxDistance` −/+, zoom buttons and Ctrl+wheel, click on a need to open it, ◎ to center the graph on a need;
- light and dark themes;
- needs defined in included files (`.. include::`) open in the right file.

## 5. Improvements

- **Tests**: no automated test covers the links graph. `buildGraph` (in `client/src/needsGraph.ts`) can be tested
  without VS Code UI: levels, `maxDistance`, `more` counts, missing needs.
- **Graph colors**: the type colors are derived from the type name, not from `needs_types` in `conf.py` (the
  `needs.json` does not contain them). A setting to map types to colors could be added.
- **README images**: the animations still show the views of the original extension. Add screenshots of the Fields /
  Links sections, the filter and the links graph (`docs/_images/`).
- **Lint**: `npm run lint` reports Prettier errors caused by CRLF line endings on Windows (`core.autocrlf=true`).
  Either set `"endOfLine": "auto"` in `.prettierrc.json` or add a `.gitattributes` with `* text=auto eol=lf`.
- **Dependencies**: the toolchain is old (TypeScript 4.9, esbuild 0.15, `vscode` engine `^1.67.0`); update it and
  run `npm audit`.
- **CI**: the workflows inherited from the original project (`.github/workflows/`) have not run on the fork (no run
  in GitHub Actions). `release.yml` would automate the releases: on a `v*` tag it packages the `.vsix`, creates the
  GitHub release and publishes on the Marketplace. To use it, replace its condition
  `github.repository == 'useblocks/sphinx-needs-vscode'` with this repository, update Node 16, and add the
  Marketplace token as the `VSCE_TOKEN` secret of the repository. `docs.yml` and `vsce-nightly.yml` target the
  original project and can be removed.
