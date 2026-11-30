# dsh-tarball

Completely local/offline build of `@deepseek-ai/dsh` (`dsh` CLI) with all DeepSeek server URLs replaced by `https://localhost:<port>` endpoints.

## Contents

1. **Portable Windows x64 Bundle (Zero `npm install`, Zero Internet / Registry):**
   - `dsh-win32-x64.zip.part1` through `dsh-win32-x64.zip.part7` (~526 MB combined)
   - Pre-installed `node_modules` for **Windows x64** (Node.js `^24.22.3 || >=26.13.1`).
2. **Raw Tarballs (for other platforms or local Verdaccio registries):**
   - `dsh-npm-packages.zip` (~60.6 MB) containing `npm-vendor/` (17 tarballs) and `npm-dsh/` (420 tarballs).

---

## Quick Start: Portable Windows x64 (No `npm install` Needed)

Use this when the target machine is **Windows x64** with **no internet** and **npm registry disabled**:

1. **Recombine the split zip** (in Command Prompt or PowerShell):
   ```powershell
   cmd /c copy /b dsh-win32-x64.zip.part1+dsh-win32-x64.zip.part2+dsh-win32-x64.zip.part3+dsh-win32-x64.zip.part4+dsh-win32-x64.zip.part5+dsh-win32-x64.zip.part6+dsh-win32-x64.zip.part7 dsh-win32-x64.zip
   ```

2. **Extract `dsh-win32-x64.zip`:**
   ```powershell
   Expand-Archive -Path dsh-win32-x64.zip -DestinationPath .
   cd dsh-win32-x64
   ```

3. **Run directly (no `npm install`):**
   ```powershell
   .\node_modules\.bin\dsh --help
   .\node_modules\.bin\dsh web
   ```
   *(Optionally add the `node_modules\.bin` folder to your Windows `PATH` so you can run `dsh` from anywhere. If you had a previous global `dsh` installed, remove it first with `npm uninstall -g @deepseek-ai/dsh`.)*

---

## Alternative: Installing from `dsh-npm-packages.zip` (macOS / Linux / Custom Registry)

If you are on **macOS** or **Linux** (or want to publish to a local Verdaccio registry):

1. **Unzip `dsh-npm-packages.zip`:**
   ```sh
   unzip dsh-npm-packages.zip
   ```

2. **Option A — Direct install (requires an internal registry/Artifactory for third-party deps):**
   ```sh
   mkdir dsh-local && cd dsh-local
   node -e "const fs=require('fs'),p=require('path'),u=require('url'),{execFileSync}=require('child_process');const deps={},opt={};const ok=(l,v)=>!l||(!l.some(x=>x.startsWith('!'))?l.includes(v):!l.includes('!'+v));for(const d of ['../npm-vendor','../npm-dsh'])for(const f of fs.readdirSync(d))if(f.endsWith('.tgz')){const m=JSON.parse(execFileSync('tar',['-xOzf',p.join(d,f),'package/package.json'],{encoding:'utf8'}));(ok(m.os,process.platform)&&ok(m.cpu,process.arch)?deps:opt)[m.name]=u.pathToFileURL(p.resolve(d,f)).href;}fs.writeFileSync('package.json',JSON.stringify({name:'dsh-local',version:'0.0.0',private:true,dependencies:deps,optionalDependencies:opt},null,2));"
   npm install --cache ./.npm-cache --no-audit --no-fund --package-lock=false --ignore-scripts
   npx dsh web
   ```

3. **Option B — Publish to a local registry (e.g. Verdaccio on `http://localhost:4873`):**
   ```sh
   while read -r pkg; do npm publish "npm-vendor/$pkg" --registry http://localhost:4873; done < npm-vendor/publish-order.txt
   while read -r pkg; do npm publish "npm-dsh/$pkg"    --registry http://localhost:4873; done < npm-dsh/publish-order.txt
   npm install -g @deepseek-ai/dsh --registry http://localhost:4873
   ```
