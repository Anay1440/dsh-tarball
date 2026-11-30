# dsh-tarball

Local offline build of `@deepseek-ai/dsh` (`dsh` CLI) and its workspace/vendored dependencies (`@deepseek-ai/dsh-*` and `@deepseek-ai/cordis*`), with all DeepSeek server URLs replaced by `https://localhost:<port>` endpoints.

## Contents

- `dsh-npm-packages.zip` (~60.6 MB):
  - `npm-vendor/` — 17 vendored dependency tarballs + `publish-order.txt`
  - `npm-dsh/` — 420 `@deepseek-ai/dsh*` tarballs + `publish-order.txt`

## Setup on the Target Machine

1. **If you already have a global `dsh` installed, uninstall it first** so it doesn't shadow or conflict with the local build:
   ```sh
   npm uninstall -g @deepseek-ai/dsh
   ```
   *(If originally installed with `pnpm`, run `pnpm remove -g @deepseek-ai/dsh`. Verify no shim remains with `where.exe dsh` on Windows or `which -a dsh` on macOS/Linux.)*

2. **Download and unzip `dsh-npm-packages.zip`:**
   - **PowerShell:**
     ```powershell
     Expand-Archive -Path dsh-npm-packages.zip -DestinationPath .
     ```
   - **macOS / Linux:**
     ```sh
     unzip dsh-npm-packages.zip
     ```

3. **Install the packages:**

   ### Option A: Direct local install (no registry needed)
   Create a directory next to `npm-vendor` and `npm-dsh`, generate a `package.json` pointing to all local tarballs (works on Windows PowerShell, macOS, and Linux without wildcard or command-line length limits), and install:
   ```sh
   mkdir dsh-local && cd dsh-local
   node -e "const fs=require('fs'),p=require('path'),u=require('url'),{execFileSync}=require('child_process');const deps={},opt={};const ok=(l,v)=>!l||(!l.some(x=>x.startsWith('!'))?l.includes(v):!l.includes('!'+v));for(const d of ['../npm-vendor','../npm-dsh'])for(const f of fs.readdirSync(d))if(f.endsWith('.tgz')){const m=JSON.parse(execFileSync('tar',['-xOzf',p.join(d,f),'package/package.json'],{encoding:'utf8'}));(ok(m.os,process.platform)&&ok(m.cpu,process.arch)?deps:opt)[m.name]=u.pathToFileURL(p.resolve(d,f)).href;}fs.writeFileSync('package.json',JSON.stringify({name:'dsh-local',version:'0.0.0',private:true,dependencies:deps,optionalDependencies:opt},null,2));"
   npm install --cache ./.npm-cache --no-audit --no-fund --package-lock=false --ignore-scripts
   ```
   Run the CLI with:
   ```sh
   npx dsh --help
   npx dsh web
   ```
   *(Foreign-platform `@deepseek-ai/*` tarballs are placed in `optionalDependencies` so npm skips them by `os`/`cpu`, while keeping platform-matching optional native bindings like `node-addon-require-builtin-win32-x64-msvc`. Third-party dependencies like `commander` and `zod` still require access to npm or an existing npm cache.)*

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
