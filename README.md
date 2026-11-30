# dsh-tarball

Local offline build of `@deepseek-ai/dsh` (`dsh` CLI) and its workspace/vendored dependencies (`@deepseek-ai/dsh-*` and `@deepseek-ai/cordis*`), with all DeepSeek server URLs replaced by `https://localhost:<port>` endpoints.

## Contents

- `dsh-npm-packages.zip` (~60.6 MB):
  - `npm-vendor/` — 17 vendored dependency tarballs + `publish-order.txt`
  - `npm-dsh/` — 420 `@deepseek-ai/dsh*` tarballs + `publish-order.txt`

## Setup on the Target Machine

1. **Download and unzip `dsh-npm-packages.zip`:**
   - **PowerShell:**
     ```powershell
     Expand-Archive -Path dsh-npm-packages.zip -DestinationPath .
     ```
   - **macOS / Linux:**
     ```sh
     unzip dsh-npm-packages.zip
     ```

2. **Install the packages locally:**

   ### Option A: Direct `npm install` (no local registry needed)
   Create a directory for the CLI and install all local tarballs together so internal workspace dependencies resolve from the `.tgz` files:
   ```sh
   mkdir dsh-local && cd dsh-local
   npm init -y
   npm install ../npm-vendor/*.tgz ../npm-dsh/*.tgz --omit=optional
   ```
   Run the CLI with:
   ```sh
   npx dsh --help
   ```
   *(Or install globally with `npm install -g ./npm-vendor/*.tgz ./npm-dsh/*.tgz --omit=optional`.)*

   > **Note:** `--omit=optional` skips foreign-platform native optional packages. Third-party dependencies (e.g. `commander`, `zod`) still require access to npm or an existing npm cache.

   ### Option B: Publish to a local npm registry (e.g. Verdaccio)
   If you want `npm install -g @deepseek-ai/dsh` to work anywhere on the target machine, start a local registry (e.g. `http://localhost:4873`) and publish `npm-vendor` first, then `npm-dsh` in order:

   **PowerShell:**
   ```powershell
   Get-Content npm-vendor/publish-order.txt | ForEach-Object { npm publish "npm-vendor/$_" --registry http://localhost:4873 }
   Get-Content npm-dsh/publish-order.txt    | ForEach-Object { npm publish "npm-dsh/$_"    --registry http://localhost:4873 }
   npm install -g @deepseek-ai/dsh --registry http://localhost:4873
   ```

   **macOS / Linux:**
   ```sh
   while read -r pkg; do npm publish "npm-vendor/$pkg" --registry http://localhost:4873; done < npm-vendor/publish-order.txt
   while read -r pkg; do npm publish "npm-dsh/$pkg"    --registry http://localhost:4873; done < npm-dsh/publish-order.txt
   npm install -g @deepseek-ai/dsh --registry http://localhost:4873
   ```
