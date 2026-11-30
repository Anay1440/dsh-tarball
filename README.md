# dsh-tarball

Completely local/offline build of `@deepseek-ai/dsh` (`dsh` CLI) with all DeepSeek server URLs replaced by `https://localhost:<port>` endpoints.

## Repository Structure

- **`windows/`** — Pre-installed portable bundle for **Windows x64** (`dsh-win32-x64.zip.part1`–`part7`, ~526 MB combined). Zero `npm install`, zero internet, zero npm registry needed.
- **`mac/`** — Pre-installed portable bundle for **macOS Apple Silicon (`darwin-arm64`)** (`dsh-darwin-arm64.zip.part1`–`part6`, ~494 MB combined). Zero `npm install`, zero internet, zero npm registry needed.
- **`dsh-npm-packages.zip`** — Raw `.tgz` tarballs (~60.6 MB) for Linux, Intel Mac, or publishing to a local Verdaccio registry.

*(Requires Node.js `^24.22.3 || >=26.13.1` on the target machine.)*

---

## Windows x64 Setup (Offline / No `npm install`)

If you already have an older global `dsh` installed, remove it first:
```powershell
npm uninstall -g @deepseek-ai/dsh
```

1. **Recombine and extract** (from the `windows/` folder):
   ```powershell
   cd windows
   cmd /c copy /b dsh-win32-x64.zip.part1+dsh-win32-x64.zip.part2+dsh-win32-x64.zip.part3+dsh-win32-x64.zip.part4+dsh-win32-x64.zip.part5+dsh-win32-x64.zip.part6+dsh-win32-x64.zip.part7 dsh-win32-x64.zip
   Expand-Archive -Path dsh-win32-x64.zip -DestinationPath . -Force
   cd dsh-win32-x64
   ```

2. **Run directly:**
   ```powershell
   .\node_modules\.bin\dsh --help
   .\node_modules\.bin\dsh web
   ```
   *(Optionally add `node_modules\.bin` to your Windows `PATH` so you can run `dsh` from anywhere.)*

---

## macOS Apple Silicon (`darwin-arm64`) Setup (Offline / No `npm install`)

If you already have an older global `dsh` installed, remove it first:
```sh
npm uninstall -g @deepseek-ai/dsh
```

1. **Recombine and extract** (from the `mac/` folder):
   ```sh
   cd mac
   cat dsh-darwin-arm64.zip.part* > dsh-darwin-arm64.zip
   unzip dsh-darwin-arm64.zip
   cd dsh-darwin-arm64
   ```

2. **Ensure executable permissions and run:**
   ```sh
   chmod +x node_modules/.bin/*
   ./node_modules/.bin/dsh --help
   ./node_modules/.bin/dsh web
   ```
   *(If macOS Gatekeeper blocks any downloaded native `.node` binary, allow it in **System Settings → Privacy & Security** or run `xattr -dr com.apple.quarantine .` inside `dsh-darwin-arm64`.)*

---

## Alternative: Installing from `dsh-npm-packages.zip` (Linux / Intel Mac / Local Registry)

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
