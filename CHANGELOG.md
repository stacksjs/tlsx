# Changelog

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.19...v0.13.20)

## ✨ Features

- **acme**: answer dns-01 challenges at Cloudflare ([3a2ec19](https://github.com/stacksjs/tlsx/commit/3a2ec19)) _(by Chris <chrisbreuer93@gmail.com>)_

## 📝 Documentation

- the Linux trust store, CA export and the iOS second step ([1adad91](https://github.com/stacksjs/tlsx/commit/1adad91)) _(by Chris <chrisbreuer93@gmail.com>)_

## 💚 Continuous Integration

- name the Pantry publish token PANTRY_TOKEN ([feff6e7](https://github.com/stacksjs/tlsx/commit/feff6e7)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🔧 Chores

- release v0.13.20 ([201619a](https://github.com/stacksjs/tlsx/commit/201619a)) _(by Chris <chrisbreuer93@gmail.com>)_
- run bun-git-hooks and @stacksjs/logsmith, not the unrelated npm 'git-hooks' and 'logsmith' ([55fa540](https://github.com/stacksjs/tlsx/commit/55fa540)) _(by Chris <chrisbreuer93@gmail.com>)_
- release through @stacksjs/bumpx, not the unrelated npm 'bumpx' ([a3c6eb2](https://github.com/stacksjs/tlsx/commit/a3c6eb2)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.18...v0.13.19)

## 🐛 Bug Fixes

- **test**: stop the Linux trust tests depending on file order ([a503908](https://github.com/stacksjs/tlsx/commit/a503908)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🔧 Chores

- release v0.13.19 ([b2ee390](https://github.com/stacksjs/tlsx/commit/b2ee390)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.17...v0.13.18)

## ✨ Features

- **trust**: install the CA into the Linux system store, and export it ([279e0d7](https://github.com/stacksjs/tlsx/commit/279e0d7)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🔧 Chores

- release v0.13.18 ([0fa1485](https://github.com/stacksjs/tlsx/commit/0fa1485)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.16...v0.13.17)

## 🐛 Bug Fixes

- **cli**: repair the published binary broken in 0.13.16 ([4c8516f](https://github.com/stacksjs/tlsx/commit/4c8516f)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🔧 Chores

- release v0.13.17 ([8191b99](https://github.com/stacksjs/tlsx/commit/8191b99)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: bumpx 0.2.15, with the clean-tree guard ([a0d8c21](https://github.com/stacksjs/tlsx/commit/a0d8c21)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: declare the release tool instead of inheriting it ([110c381](https://github.com/stacksjs/tlsx/commit/110c381)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.15...v0.13.16)

## 🐛 Bug Fixes

- **cli**: report the real version, and build the release binaries ([2edc4ea](https://github.com/stacksjs/tlsx/commit/2edc4ea)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🧹 Chores

- release v0.13.16 ([559a6a6](https://github.com/stacksjs/tlsx/commit/559a6a6)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: update shivammathur/setup-php action to v2.37.1 [security] (#1734) ([04ed9bf](https://github.com/stacksjs/tlsx/commit/04ed9bf)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#1734](https://github.com/stacksjs/tlsx/issues/1734), [#1734](https://github.com/stacksjs/tlsx/issues/1734))

## Contributors

- _Chris <chrisbreuer93@gmail.com>_
- _[renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot])_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.14...v0.13.15)

## 🐛 Bug Fixes

- **acme**: renew a certificate in place instead of by its common name ([d1fc3bd](https://github.com/stacksjs/tlsx/commit/d1fc3bd)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🧹 Chores

- release v0.13.15 ([2f158df](https://github.com/stacksjs/tlsx/commit/2f158df)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.13...v0.13.14)

## 🐛 Bug Fixes

- **acme**: reuse one ACME account instead of registering per certificate ([e7fbc62](https://github.com/stacksjs/tlsx/commit/e7fbc62)) _(by Chris <chrisbreuer93@gmail.com>)_

## 📚 Documentation

- link the community as stacksjs.com/discord ([de8d3d8](https://github.com/stacksjs/tlsx/commit/de8d3d8)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🧹 Chores

- release v0.13.14 ([303ce50](https://github.com/stacksjs/tlsx/commit/303ce50)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.12...v0.13.13)

## 🐛 Bug Fixes

- **pkg**: star re-export config module to cure bundler facade desync ([0b47f09](https://github.com/stacksjs/tlsx/commit/0b47f09)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🧹 Chores

- release v0.13.13 ([cb92912](https://github.com/stacksjs/tlsx/commit/cb92912)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.11...v0.13.12)

## 🐛 Bug Fixes

- **acme**: bound every ACME HTTP request with a hard timeout ([ea6106b](https://github.com/stacksjs/tlsx/commit/ea6106b)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🧹 Chores

- release v0.13.12 ([96297c9](https://github.com/stacksjs/tlsx/commit/96297c9)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: declare bun ^1.3.14 in deps.yaml ([fa37fcb](https://github.com/stacksjs/tlsx/commit/fa37fcb)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.10...v0.13.11)

## ⚡ Performance Improvements

- **tlsx**: serve built JS from the bun export condition ([2a508d8](https://github.com/stacksjs/tlsx/commit/2a508d8)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🧹 Chores

- release v0.13.11 ([8d3d4e7](https://github.com/stacksjs/tlsx/commit/8d3d4e7)) _(by Chris <chrisbreuer93@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.9...v0.13.10)

## 🧪 Tests

- allow certificate stress test more time ([1bd3b6c](https://github.com/stacksjs/tlsx/commit/1bd3b6c)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🧹 Chores

- release v0.13.10 ([05dcd9d](https://github.com/stacksjs/tlsx/commit/05dcd9d)) _(by Chris <chrisbreuer93@gmail.com>)_
- **pkg**: publint clean — sideEffects:false + executable bin shebang ([f275b59](https://github.com/stacksjs/tlsx/commit/f275b59)) _(by Chris <chrisbreuer93@gmail.com>)_
- upgrade to TypeScript 7 ([24797c0](https://github.com/stacksjs/tlsx/commit/24797c0)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: refresh bun.lock to pick up pickier 0.1.37 ([f518b95](https://github.com/stacksjs/tlsx/commit/f518b95)) _(by glennmichael123 <gtorregosa@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_
- _glennmichael123 <gtorregosa@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.7...v0.13.8)

## 🚀 Features

- FileHttp01Store + --webroot for http-01 with an existing webserver ([f674ca7](https://github.com/stacksjs/tlsx/commit/f674ca7)) _(by Chris <chrisbreuer93@gmail.com>)_

### 🧹 Chores

- release v0.13.8 ([d194fb1](https://github.com/stacksjs/tlsx/commit/d194fb1)) _(by Chris <chrisbreuer93@gmail.com>)_

### Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.6...v0.13.7)

### 🚀 Features

- **cli**: tlsx acme issue/renew ([f3de7b6](https://github.com/stacksjs/tlsx/commit/f3de7b6)) _(by Chris <chrisbreuer93@gmail.com>)_
- **acme**: obtainCertificate orchestration + export ([e1e4cf8](https://github.com/stacksjs/tlsx/commit/e1e4cf8)) _(by Chris <chrisbreuer93@gmail.com>)_
- **acme**: RFC 8555 protocol client ([dc92a62](https://github.com/stacksjs/tlsx/commit/dc92a62)) _(by Chris <chrisbreuer93@gmail.com>)_
- **acme**: DNS-01 (Porkbun) + HTTP-01 challenge providers ([ed0496e](https://github.com/stacksjs/tlsx/commit/ed0496e)) _(by Chris <chrisbreuer93@gmail.com>)_
- **acme**: PKCS#10 CSR builder (P-256, SAN, wildcard) ([0142714](https://github.com/stacksjs/tlsx/commit/0142714)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#10](https://github.com/stacksjs/tlsx/issues/10), [#10](https://github.com/stacksjs/tlsx/issues/10))
- **acme**: base64url + ES256 JWS/JWK primitives ([2a6681c](https://github.com/stacksjs/tlsx/commit/2a6681c)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: add mkcert-style `install` / `uninstall` CA commands ([6516186](https://github.com/stacksjs/tlsx/commit/6516186)) _(by glennmichael123 <gtorregosa@gmail.com>)_

### 🐛 Bug Fixes

- **acme**: wait for dns-01 TXT propagation before validating ([21e9f30](https://github.com/stacksjs/tlsx/commit/21e9f30)) _(by Chris <chrisbreuer93@gmail.com>)_
- **cli**: register acme commands as acme:issue/acme:renew ([d86b347](https://github.com/stacksjs/tlsx/commit/d86b347)) _(by Chris <chrisbreuer93@gmail.com>)_
- **scripts**: stop double-generating CHANGELOG on release ([600fd32](https://github.com/stacksjs/tlsx/commit/600fd32)) _(by Glenn Michael Torregosa <gtorregosa@gmail.com>)_

### 🧪 Tests

- **acme**: unit tests + docs ([f751494](https://github.com/stacksjs/tlsx/commit/f751494)) _(by Chris <chrisbreuer93@gmail.com>)_

### 🧹 Chores

- release v0.13.7 ([b9561a3](https://github.com/stacksjs/tlsx/commit/b9561a3)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: refresh bun.lock to pick up @stacksjs/logsmith 0.2.3 ([0822a67](https://github.com/stacksjs/tlsx/commit/0822a67)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **deps**: refresh bun.lock to pick up buddy-bot 0.9.20 ([ef0e0c0](https://github.com/stacksjs/tlsx/commit/ef0e0c0)) _(by glennmichael123 <gtorregosa@gmail.com>)_

### Contributors

- _Chris <chrisbreuer93@gmail.com>_
- _Glenn Michael Torregosa <gtorregosa@gmail.com>_
- _glennmichael123 <gtorregosa@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.5...v0.13.6)

### 🐛 Bug Fixes

- **tlsx**: use clapp for cli runtime ([46f9179](https://github.com/stacksjs/tlsx/commit/46f9179)) _(by Chris <chrisbreuer93@gmail.com>)_

### 🧹 Chores

- release v0.13.6 ([28e76c4](https://github.com/stacksjs/tlsx/commit/28e76c4)) _(by Chris <chrisbreuer93@gmail.com>)_

### Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.5...HEAD)

### 🐛 Bug Fixes

- **tlsx**: use clapp for cli runtime ([46f9179](https://github.com/stacksjs/tlsx/commit/46f9179)) _(by Chris <chrisbreuer93@gmail.com>)_

### Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.4...v0.13.5)

### 🐛 Bug Fixes

- **tlsx**: restore publish dependencies ([7ed896d](https://github.com/stacksjs/tlsx/commit/7ed896d)) _(by Chris <chrisbreuer93@gmail.com>)_

### 🧹 Chores

- release v0.13.5 ([51fbd03](https://github.com/stacksjs/tlsx/commit/51fbd03)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: rely on release workflow publishing ([13a3b0b](https://github.com/stacksjs/tlsx/commit/13a3b0b)) _(by Chris <chrisbreuer93@gmail.com>)_

### Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.4...HEAD)

### 🐛 Bug Fixes

- **tlsx**: restore publish dependencies ([7ed896d](https://github.com/stacksjs/tlsx/commit/7ed896d)) _(by Chris <chrisbreuer93@gmail.com>)_

### 🧹 Chores

- **tlsx**: rely on release workflow publishing ([13a3b0b](https://github.com/stacksjs/tlsx/commit/13a3b0b)) _(by Chris <chrisbreuer93@gmail.com>)_

### Contributors

- _Chris <chrisbreuer93@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.3...v0.13.4)

### 🐛 Bug Fixes

- **tlsx**: redact sensitive debug metadata ([ab7a1b7](https://github.com/stacksjs/tlsx/commit/ab7a1b7)) _(by Chris <chrisbreuer93@gmail.com>)_
- **lint**: typo \`pickiers\` → \`pickier\` in bun-plugin scripts ([93daddb](https://github.com/stacksjs/tlsx/commit/93daddb)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **changelog**: demote h3 sections to h2 ([4661b47](https://github.com/stacksjs/tlsx/commit/4661b47)) _(by glennmichael123 <gtorregosa@gmail.com>)_

### 🤖 Continuous Integration

- drop publish:commit step for nonexistent vite-plugin package ([4f09f6b](https://github.com/stacksjs/tlsx/commit/4f09f6b)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- drop redundant setup-bun (pantry installs bun via deps.yaml) ([1e6a52a](https://github.com/stacksjs/tlsx/commit/1e6a52a)) _(by glennmichael123 <gtorregosa@gmail.com>)_

### 🧹 Chores

- release v0.13.4 ([29a0c31](https://github.com/stacksjs/tlsx/commit/29a0c31)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: update better-dx tooling ([01edb64](https://github.com/stacksjs/tlsx/commit/01edb64)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: configure pickier git hooks ([65fd62c](https://github.com/stacksjs/tlsx/commit/65fd62c)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: run pickier in git hooks ([53c7d94](https://github.com/stacksjs/tlsx/commit/53c7d94)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: ignore generated typecheck output ([ce6e45d](https://github.com/stacksjs/tlsx/commit/ce6e45d)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: consume dtsx through better-dx ([2983149](https://github.com/stacksjs/tlsx/commit/2983149)) _(by Chris <chrisbreuer93@gmail.com>)_
- refresh bun.lock to pick up bun-plugin-dtsx@0.9.18 ([a085fd0](https://github.com/stacksjs/tlsx/commit/a085fd0)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- refresh bun.lock and apply pickier --fix ([7063285](https://github.com/stacksjs/tlsx/commit/7063285)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- refresh bun.lock ([ecc7a6f](https://github.com/stacksjs/tlsx/commit/ecc7a6f)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- refresh bun.lock to pick up latest pickier ([17a4992](https://github.com/stacksjs/tlsx/commit/17a4992)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- remove stale workspaces field from leaf package.json ([ffe9bb4](https://github.com/stacksjs/tlsx/commit/ffe9bb4)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([5f17c1c](https://github.com/stacksjs/tlsx/commit/5f17c1c)) _(by glennmichael123 <gtorregosa@gmail.com>)_

### Contributors

- _Chris <chrisbreuer93@gmail.com>_
- _glennmichael123 <gtorregosa@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.3...HEAD)

## 🐛 Bug Fixes

- **tlsx**: redact sensitive debug metadata ([ab7a1b7](https://github.com/stacksjs/tlsx/commit/ab7a1b7)) _(by Chris <chrisbreuer93@gmail.com>)_
- **lint**: typo \`pickiers\` → \`pickier\` in bun-plugin scripts ([93daddb](https://github.com/stacksjs/tlsx/commit/93daddb)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **changelog**: demote h3 sections to h2 ([4661b47](https://github.com/stacksjs/tlsx/commit/4661b47)) _(by glennmichael123 <gtorregosa@gmail.com>)_

### 🤖 Continuous Integration

- drop publish:commit step for nonexistent vite-plugin package ([4f09f6b](https://github.com/stacksjs/tlsx/commit/4f09f6b)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- drop redundant setup-bun (pantry installs bun via deps.yaml) ([1e6a52a](https://github.com/stacksjs/tlsx/commit/1e6a52a)) _(by glennmichael123 <gtorregosa@gmail.com>)_

### 🧹 Chores

- **tlsx**: update better-dx tooling ([01edb64](https://github.com/stacksjs/tlsx/commit/01edb64)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: configure pickier git hooks ([65fd62c](https://github.com/stacksjs/tlsx/commit/65fd62c)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: run pickier in git hooks ([53c7d94](https://github.com/stacksjs/tlsx/commit/53c7d94)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: ignore generated typecheck output ([ce6e45d](https://github.com/stacksjs/tlsx/commit/ce6e45d)) _(by Chris <chrisbreuer93@gmail.com>)_
- **tlsx**: consume dtsx through better-dx ([2983149](https://github.com/stacksjs/tlsx/commit/2983149)) _(by Chris <chrisbreuer93@gmail.com>)_
- refresh bun.lock to pick up bun-plugin-dtsx@0.9.18 ([a085fd0](https://github.com/stacksjs/tlsx/commit/a085fd0)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- refresh bun.lock and apply pickier --fix ([7063285](https://github.com/stacksjs/tlsx/commit/7063285)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- refresh bun.lock ([ecc7a6f](https://github.com/stacksjs/tlsx/commit/ecc7a6f)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- refresh bun.lock to pick up latest pickier ([17a4992](https://github.com/stacksjs/tlsx/commit/17a4992)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- remove stale workspaces field from leaf package.json ([ffe9bb4](https://github.com/stacksjs/tlsx/commit/ffe9bb4)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([5f17c1c](https://github.com/stacksjs/tlsx/commit/5f17c1c)) _(by glennmichael123 <gtorregosa@gmail.com>)_

### Contributors

- _Chris <chrisbreuer93@gmail.com>_
- _glennmichael123 <gtorregosa@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.2...v0.13.3)

## 🐛 Bug Fixes

- add setup-bun to publish-commit job ([6f23f40](https://github.com/stacksjs/tlsx/commit/6f23f40)) _(by glennmichael123 <gtorregosa@gmail.com>)_

## 🧹 Chores

- release v0.13.3 ([b31182c](https://github.com/stacksjs/tlsx/commit/b31182c)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([e597517](https://github.com/stacksjs/tlsx/commit/e597517)) _(by Chris <chrisbreuer93@gmail.com>)_
- minor adjustments ([6a9061f](https://github.com/stacksjs/tlsx/commit/6a9061f)) _(by Chris <chrisbreuer93@gmail.com>)_
- fresh install to pick up dtsx 0.9.14 and bunfig 0.15.9 ([47eff01](https://github.com/stacksjs/tlsx/commit/47eff01)) _(by glennmichael123 <gtorregosa@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_
- _glennmichael123 <gtorregosa@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.2...HEAD)

## 🐛 Bug Fixes

- add setup-bun to publish-commit job ([6f23f40](https://github.com/stacksjs/tlsx/commit/6f23f40)) _(by glennmichael123 <gtorregosa@gmail.com>)_

## 🧹 Chores

- wip ([e597517](https://github.com/stacksjs/tlsx/commit/e597517)) _(by Chris <chrisbreuer93@gmail.com>)_
- minor adjustments ([6a9061f](https://github.com/stacksjs/tlsx/commit/6a9061f)) _(by Chris <chrisbreuer93@gmail.com>)_
- fresh install to pick up dtsx 0.9.14 and bunfig 0.15.9 ([47eff01](https://github.com/stacksjs/tlsx/commit/47eff01)) _(by glennmichael123 <gtorregosa@gmail.com>)_

## Contributors

- _Chris <chrisbreuer93@gmail.com>_
- _glennmichael123 <gtorregosa@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.13.1...v0.13.2)

## 🐛 Bug Fixes

- **tlsx**: add cac as explicit dependency ([cdf33d6](https://github.com/stacksjs/tlsx/commit/cdf33d6))
- chain pantry publish:commit calls for single-arg CLI ([664ea19](https://github.com/stacksjs/tlsx/commit/664ea19))

## 🧹 Chores

- release v0.13.2 ([be19418](https://github.com/stacksjs/tlsx/commit/be19418))
- fresh install to pick up pickier 0.1.21 ([aa64cb2](https://github.com/stacksjs/tlsx/commit/aa64cb2))
- fix lint errors ([6dfbe52](https://github.com/stacksjs/tlsx/commit/6dfbe52))
- update vscode config ([24e10de](https://github.com/stacksjs/tlsx/commit/24e10de))
- update vscode config ([944f0a3](https://github.com/stacksjs/tlsx/commit/944f0a3))
- update dependencies ([840c388](https://github.com/stacksjs/tlsx/commit/840c388))
- repo cleanup and modernization ([b718ad8](https://github.com/stacksjs/tlsx/commit/b718ad8))
- repo cleanup and modernization ([4cc7af2](https://github.com/stacksjs/tlsx/commit/4cc7af2))
- remove redundant docs/.vitepress ([d0b3376](https://github.com/stacksjs/tlsx/commit/d0b3376))
- remove .zed and .cursor folders ([95907b2](https://github.com/stacksjs/tlsx/commit/95907b2))

## 📄 Miscellaneous

- Merge remote-tracking branch 'origin/main' ([077be63](https://github.com/stacksjs/tlsx/commit/077be63))

## Contributors

- Chris <chrisbreuer93@gmail.com>
- glennmichael123 <gtorregosa@gmail.com>

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.12.0...v0.13.0)

## 🧹 Chores

- release v0.13.0 ([fa88a16](https://github.com/stacksjs/tlsx/commit/fa88a16)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([eaebc81](https://github.com/stacksjs/tlsx/commit/eaebc81)) _(by glennmichael123 <gtorregosa@gmail.com>)_

## Contributors

- _glennmichael123 <gtorregosa@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.12.0...HEAD)

## 🧹 Chores

- wip ([eaebc81](https://github.com/stacksjs/tlsx/commit/eaebc81)) _(by glennmichael123 <gtorregosa@gmail.com>)_

## Contributors

- _glennmichael123 <gtorregosa@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.11.0...v0.12.0)

## 🚀 Features

- add function to cleanup the trust store ([a521b2d](https://github.com/stacksjs/tlsx/commit/a521b2d)) _(by Chris <chrisbreuer93@gmail.com>)_
- allow for using env vars ([0952b1c](https://github.com/stacksjs/tlsx/commit/0952b1c)) _(by Chris <chrisbreuer93@gmail.com>)_
- add vite plugin ([b035e7b](https://github.com/stacksjs/tlsx/commit/b035e7b)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🧹 Chores

- release v0.12.0 ([d53af85](https://github.com/stacksjs/tlsx/commit/d53af85)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([b63671c](https://github.com/stacksjs/tlsx/commit/b63671c)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([40aebe6](https://github.com/stacksjs/tlsx/commit/40aebe6)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([f873408](https://github.com/stacksjs/tlsx/commit/f873408)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([00c6e90](https://github.com/stacksjs/tlsx/commit/00c6e90)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([0f111f7](https://github.com/stacksjs/tlsx/commit/0f111f7)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([2f127b6](https://github.com/stacksjs/tlsx/commit/2f127b6)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([dc636bd](https://github.com/stacksjs/tlsx/commit/dc636bd)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([4dbc7fd](https://github.com/stacksjs/tlsx/commit/4dbc7fd)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([eb541dd](https://github.com/stacksjs/tlsx/commit/eb541dd)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **deps**: update actions/checkout action to v6 (#59) ([72d8961](https://github.com/stacksjs/tlsx/commit/72d8961)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#59](https://github.com/stacksjs/tlsx/issues/59), [#59](https://github.com/stacksjs/tlsx/issues/59))
- **deps**: update actions/cache action to v5 (#252) ([29c61d9](https://github.com/stacksjs/tlsx/commit/29c61d9)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#252](https://github.com/stacksjs/tlsx/issues/252), [#252](https://github.com/stacksjs/tlsx/issues/252))
- wip ([566f90b](https://github.com/stacksjs/tlsx/commit/566f90b)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([78f184e](https://github.com/stacksjs/tlsx/commit/78f184e)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([95a823a](https://github.com/stacksjs/tlsx/commit/95a823a)) _(by Chris <chrisbreuer93@gmail.com>)_
- update cover and og-image ([c8dbbc2](https://github.com/stacksjs/tlsx/commit/c8dbbc2)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- **deps**: update dependency actions/checkout to v5.0.0 (#52) ([813cda3](https://github.com/stacksjs/tlsx/commit/813cda3)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#52](https://github.com/stacksjs/tlsx/issues/52), [#52](https://github.com/stacksjs/tlsx/issues/52))
- **deps**: update all non-major dependencies (#53) ([8915410](https://github.com/stacksjs/tlsx/commit/8915410)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#53](https://github.com/stacksjs/tlsx/issues/53), [#53](https://github.com/stacksjs/tlsx/issues/53))
- **deps**: update dependency typescript to ^5.9.3 (#54) ([ec2ab2c](https://github.com/stacksjs/tlsx/commit/ec2ab2c)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#54](https://github.com/stacksjs/tlsx/issues/54), [#54](https://github.com/stacksjs/tlsx/issues/54))
- **deps**: update dependency vite to 7.1.7 (#48) ([7dfb106](https://github.com/stacksjs/tlsx/commit/7dfb106)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#48](https://github.com/stacksjs/tlsx/issues/48), [#48](https://github.com/stacksjs/tlsx/issues/48))
- **deps**: update dependency bunfig to 0.15.0 (#47) ([61bdf8e](https://github.com/stacksjs/tlsx/commit/61bdf8e)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#47](https://github.com/stacksjs/tlsx/issues/47), [#47](https://github.com/stacksjs/tlsx/issues/47))
- **deps**: update dependency actions/checkout to v5.0.0 (#46) ([dfcada2](https://github.com/stacksjs/tlsx/commit/dfcada2)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#46](https://github.com/stacksjs/tlsx/issues/46), [#46](https://github.com/stacksjs/tlsx/issues/46))
- **deps**: update all non-major dependencies (#43) ([1b927a9](https://github.com/stacksjs/tlsx/commit/1b927a9)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#43](https://github.com/stacksjs/tlsx/issues/43), [#43](https://github.com/stacksjs/tlsx/issues/43))
- **deps**: update dependency buddy-bot to 0.9.7 (#51) ([bb39ae1](https://github.com/stacksjs/tlsx/commit/bb39ae1)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#51](https://github.com/stacksjs/tlsx/issues/51), [#51](https://github.com/stacksjs/tlsx/issues/51))
- update tooling ([5fb9c61](https://github.com/stacksjs/tlsx/commit/5fb9c61)) _(by Adelino Ngomacha <adelinob335@gmail.com>)_
- **deps**: update dependency @types/bun to ^1.2.15 (#42) ([77cddaa](https://github.com/stacksjs/tlsx/commit/77cddaa)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#42](https://github.com/stacksjs/tlsx/issues/42), [#42](https://github.com/stacksjs/tlsx/issues/42))
- remove unused scripts ([7bf530b](https://github.com/stacksjs/tlsx/commit/7bf530b)) _(by Chris <chrisbreuer93@gmail.com>)_
- update deps ([e951625](https://github.com/stacksjs/tlsx/commit/e951625)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_
- adjust readme ([822f0e0](https://github.com/stacksjs/tlsx/commit/822f0e0)) _(by Chris <chrisbreuer93@gmail.com>)_
- lint ([8227caf](https://github.com/stacksjs/tlsx/commit/8227caf)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([1e3793a](https://github.com/stacksjs/tlsx/commit/1e3793a)) _(by Chris <chrisbreuer93@gmail.com>)_
- several minor updates ([fbe3200](https://github.com/stacksjs/tlsx/commit/fbe3200)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: update peerdependency vite to v6 (#41) ([821e579](https://github.com/stacksjs/tlsx/commit/821e579)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#41](https://github.com/stacksjs/tlsx/issues/41), [#41](https://github.com/stacksjs/tlsx/issues/41))
- use constants ([c124897](https://github.com/stacksjs/tlsx/commit/c124897)) _(by Chris <chrisbreuer93@gmail.com>)_
- improve platform handling ([8592948](https://github.com/stacksjs/tlsx/commit/8592948)) _(by Chris <chrisbreuer93@gmail.com>)_
- refactor certificate file ([1bc36f5](https://github.com/stacksjs/tlsx/commit/1bc36f5)) _(by Chris <chrisbreuer93@gmail.com>)_
- minor updates ([6a1cdef](https://github.com/stacksjs/tlsx/commit/6a1cdef)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust build ([67fe1e7](https://github.com/stacksjs/tlsx/commit/67fe1e7)) _(by Chris <chrisbreuer93@gmail.com>)_
- add publish script ([0049f66](https://github.com/stacksjs/tlsx/commit/0049f66)) _(by Chris <chrisbreuer93@gmail.com>)_
- resolve type issues ([637a75c](https://github.com/stacksjs/tlsx/commit/637a75c)) _(by Chris <chrisbreuer93@gmail.com>)_
- add context7 mcp option ([72cddd9](https://github.com/stacksjs/tlsx/commit/72cddd9)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust workflows ([6db5998](https://github.com/stacksjs/tlsx/commit/6db5998)) _(by Chris <chrisbreuer93@gmail.com>)_
- lint ([709fdd8](https://github.com/stacksjs/tlsx/commit/709fdd8)) _(by Chris <chrisbreuer93@gmail.com>)_

## 📄 Miscellaneous

- Merge pull request #1408 from stacksjs/renovate/all-minor-patch ([69a6501](https://github.com/stacksjs/tlsx/commit/69a6501)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#1408](https://github.com/stacksjs/tlsx/issues/1408), [#1408](https://github.com/stacksjs/tlsx/issues/1408))
- Merge pull request #49 from stacksjs/buddy-bot/update-non-major-updates-1756303582808 ([cc4e5f1](https://github.com/stacksjs/tlsx/commit/cc4e5f1)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#49](https://github.com/stacksjs/tlsx/issues/49), [#49](https://github.com/stacksjs/tlsx/issues/49))

## Contributors

- _Adelino Ngomacha <adelinob335@gmail.com>_
- _Chris <chrisbreuer93@gmail.com>_
- _[renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot])_
- _cab-mikee <mike.cabz32@gmail.com>_
- _glennmichael123 <gtorregosa@gmail.com>_

[Compare changes](https://github.com/stacksjs/tlsx/compare/v0.11.0...HEAD)

## 🚀 Features

- add function to cleanup the trust store ([a521b2d](https://github.com/stacksjs/tlsx/commit/a521b2d)) _(by Chris <chrisbreuer93@gmail.com>)_
- allow for using env vars ([0952b1c](https://github.com/stacksjs/tlsx/commit/0952b1c)) _(by Chris <chrisbreuer93@gmail.com>)_
- add vite plugin ([b035e7b](https://github.com/stacksjs/tlsx/commit/b035e7b)) _(by Chris <chrisbreuer93@gmail.com>)_

## 🧹 Chores

- wip ([b63671c](https://github.com/stacksjs/tlsx/commit/b63671c)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([40aebe6](https://github.com/stacksjs/tlsx/commit/40aebe6)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([f873408](https://github.com/stacksjs/tlsx/commit/f873408)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([00c6e90](https://github.com/stacksjs/tlsx/commit/00c6e90)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([0f111f7](https://github.com/stacksjs/tlsx/commit/0f111f7)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([2f127b6](https://github.com/stacksjs/tlsx/commit/2f127b6)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([dc636bd](https://github.com/stacksjs/tlsx/commit/dc636bd)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([4dbc7fd](https://github.com/stacksjs/tlsx/commit/4dbc7fd)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- wip ([eb541dd](https://github.com/stacksjs/tlsx/commit/eb541dd)) _(by glennmichael123 <gtorregosa@gmail.com>)_
- **deps**: update actions/checkout action to v6 (#59) ([72d8961](https://github.com/stacksjs/tlsx/commit/72d8961)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#59](https://github.com/stacksjs/tlsx/issues/59), [#59](https://github.com/stacksjs/tlsx/issues/59))
- **deps**: update actions/cache action to v5 (#252) ([29c61d9](https://github.com/stacksjs/tlsx/commit/29c61d9)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#252](https://github.com/stacksjs/tlsx/issues/252), [#252](https://github.com/stacksjs/tlsx/issues/252))
- wip ([566f90b](https://github.com/stacksjs/tlsx/commit/566f90b)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([78f184e](https://github.com/stacksjs/tlsx/commit/78f184e)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([95a823a](https://github.com/stacksjs/tlsx/commit/95a823a)) _(by Chris <chrisbreuer93@gmail.com>)_
- update cover and og-image ([c8dbbc2](https://github.com/stacksjs/tlsx/commit/c8dbbc2)) _(by cab-mikee <mike.cabz32@gmail.com>)_
- **deps**: update dependency actions/checkout to v5.0.0 (#52) ([813cda3](https://github.com/stacksjs/tlsx/commit/813cda3)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#52](https://github.com/stacksjs/tlsx/issues/52), [#52](https://github.com/stacksjs/tlsx/issues/52))
- **deps**: update all non-major dependencies (#53) ([8915410](https://github.com/stacksjs/tlsx/commit/8915410)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#53](https://github.com/stacksjs/tlsx/issues/53), [#53](https://github.com/stacksjs/tlsx/issues/53))
- **deps**: update dependency typescript to ^5.9.3 (#54) ([ec2ab2c](https://github.com/stacksjs/tlsx/commit/ec2ab2c)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#54](https://github.com/stacksjs/tlsx/issues/54), [#54](https://github.com/stacksjs/tlsx/issues/54))
- **deps**: update dependency vite to 7.1.7 (#48) ([7dfb106](https://github.com/stacksjs/tlsx/commit/7dfb106)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#48](https://github.com/stacksjs/tlsx/issues/48), [#48](https://github.com/stacksjs/tlsx/issues/48))
- **deps**: update dependency bunfig to 0.15.0 (#47) ([61bdf8e](https://github.com/stacksjs/tlsx/commit/61bdf8e)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#47](https://github.com/stacksjs/tlsx/issues/47), [#47](https://github.com/stacksjs/tlsx/issues/47))
- **deps**: update dependency actions/checkout to v5.0.0 (#46) ([dfcada2](https://github.com/stacksjs/tlsx/commit/dfcada2)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#46](https://github.com/stacksjs/tlsx/issues/46), [#46](https://github.com/stacksjs/tlsx/issues/46))
- **deps**: update all non-major dependencies (#43) ([1b927a9](https://github.com/stacksjs/tlsx/commit/1b927a9)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#43](https://github.com/stacksjs/tlsx/issues/43), [#43](https://github.com/stacksjs/tlsx/issues/43))
- **deps**: update dependency buddy-bot to 0.9.7 (#51) ([bb39ae1](https://github.com/stacksjs/tlsx/commit/bb39ae1)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#51](https://github.com/stacksjs/tlsx/issues/51), [#51](https://github.com/stacksjs/tlsx/issues/51))
- update tooling ([5fb9c61](https://github.com/stacksjs/tlsx/commit/5fb9c61)) _(by Adelino Ngomacha <adelinob335@gmail.com>)_
- **deps**: update dependency @types/bun to ^1.2.15 (#42) ([77cddaa](https://github.com/stacksjs/tlsx/commit/77cddaa)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#42](https://github.com/stacksjs/tlsx/issues/42), [#42](https://github.com/stacksjs/tlsx/issues/42))
- remove unused scripts ([7bf530b](https://github.com/stacksjs/tlsx/commit/7bf530b)) _(by Chris <chrisbreuer93@gmail.com>)_
- update deps ([e951625](https://github.com/stacksjs/tlsx/commit/e951625)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_
- adjust readme ([822f0e0](https://github.com/stacksjs/tlsx/commit/822f0e0)) _(by Chris <chrisbreuer93@gmail.com>)_
- lint ([8227caf](https://github.com/stacksjs/tlsx/commit/8227caf)) _(by Chris <chrisbreuer93@gmail.com>)_
- wip ([1e3793a](https://github.com/stacksjs/tlsx/commit/1e3793a)) _(by Chris <chrisbreuer93@gmail.com>)_
- several minor updates ([fbe3200](https://github.com/stacksjs/tlsx/commit/fbe3200)) _(by Chris <chrisbreuer93@gmail.com>)_
- **deps**: update peerdependency vite to v6 (#41) ([821e579](https://github.com/stacksjs/tlsx/commit/821e579)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#41](https://github.com/stacksjs/tlsx/issues/41), [#41](https://github.com/stacksjs/tlsx/issues/41))
- use constants ([c124897](https://github.com/stacksjs/tlsx/commit/c124897)) _(by Chris <chrisbreuer93@gmail.com>)_
- improve platform handling ([8592948](https://github.com/stacksjs/tlsx/commit/8592948)) _(by Chris <chrisbreuer93@gmail.com>)_
- refactor certificate file ([1bc36f5](https://github.com/stacksjs/tlsx/commit/1bc36f5)) _(by Chris <chrisbreuer93@gmail.com>)_
- minor updates ([6a1cdef](https://github.com/stacksjs/tlsx/commit/6a1cdef)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust build ([67fe1e7](https://github.com/stacksjs/tlsx/commit/67fe1e7)) _(by Chris <chrisbreuer93@gmail.com>)_
- add publish script ([0049f66](https://github.com/stacksjs/tlsx/commit/0049f66)) _(by Chris <chrisbreuer93@gmail.com>)_
- resolve type issues ([637a75c](https://github.com/stacksjs/tlsx/commit/637a75c)) _(by Chris <chrisbreuer93@gmail.com>)_
- add context7 mcp option ([72cddd9](https://github.com/stacksjs/tlsx/commit/72cddd9)) _(by Chris <chrisbreuer93@gmail.com>)_
- adjust workflows ([6db5998](https://github.com/stacksjs/tlsx/commit/6db5998)) _(by Chris <chrisbreuer93@gmail.com>)_
- lint ([709fdd8](https://github.com/stacksjs/tlsx/commit/709fdd8)) _(by Chris <chrisbreuer93@gmail.com>)_

## 📄 Miscellaneous

- Merge pull request #1408 from stacksjs/renovate/all-minor-patch ([69a6501](https://github.com/stacksjs/tlsx/commit/69a6501)) _(by [renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot]))_ ([#1408](https://github.com/stacksjs/tlsx/issues/1408), [#1408](https://github.com/stacksjs/tlsx/issues/1408))
- Merge pull request #49 from stacksjs/buddy-bot/update-non-major-updates-1756303582808 ([cc4e5f1](https://github.com/stacksjs/tlsx/commit/cc4e5f1)) _(by Chris <chrisbreuer93@gmail.com>)_ ([#49](https://github.com/stacksjs/tlsx/issues/49), [#49](https://github.com/stacksjs/tlsx/issues/49))

## Contributors

- _Adelino Ngomacha <adelinob335@gmail.com>_
- _Chris <chrisbreuer93@gmail.com>_
- _[renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>](https://github.com/renovate[bot])_
- _cab-mikee <mike.cabz32@gmail.com>_
- _glennmichael123 <gtorregosa@gmail.com>_

## v0.10.0...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.10.0...main)

## 🚀 Enhancements

- Add bun plugin ([ea9ba9f](https://github.com/stacksjs/tlsx/commit/ea9ba9f))

## 📖 Documentation

- Several updates ([9f2cf5b](https://github.com/stacksjs/tlsx/commit/9f2cf5b))
- Minor improvements ([ad4fe66](https://github.com/stacksjs/tlsx/commit/ad4fe66))
- More updates ([8fba663](https://github.com/stacksjs/tlsx/commit/8fba663))
- Add analytics ([5f3086b](https://github.com/stacksjs/tlsx/commit/5f3086b))
- Added clean urls ([65464d2](https://github.com/stacksjs/tlsx/commit/65464d2))
- Enhance docs ([b09f954](https://github.com/stacksjs/tlsx/commit/b09f954))
- Enhance tags ([40195ab](https://github.com/stacksjs/tlsx/commit/40195ab))
- Adjust install section ([7f02601](https://github.com/stacksjs/tlsx/commit/7f02601))
- Updates on config page ([efda9ec](https://github.com/stacksjs/tlsx/commit/efda9ec))
- Adjust code theme ([4c25f12](https://github.com/stacksjs/tlsx/commit/4c25f12))
- Update showcase ([00f97c1](https://github.com/stacksjs/tlsx/commit/00f97c1))
- Improve showcase ([9de086c](https://github.com/stacksjs/tlsx/commit/9de086c))
- Improve showcase ([a8b0baa](https://github.com/stacksjs/tlsx/commit/a8b0baa))
- Improve sponsor ([6a3eed0](https://github.com/stacksjs/tlsx/commit/6a3eed0))
- Add features and advanced sections ([f2ed949](https://github.com/stacksjs/tlsx/commit/f2ed949))
- Adjust config ([0ad0e00](https://github.com/stacksjs/tlsx/commit/0ad0e00))

## 🏡 Chore

- Update readme ([4880929](https://github.com/stacksjs/tlsx/commit/4880929))
- Add bunfig ([d46942c](https://github.com/stacksjs/tlsx/commit/d46942c))
- Update deps ([eee6655](https://github.com/stacksjs/tlsx/commit/eee6655))
- Use text lockfile ([b3f5905](https://github.com/stacksjs/tlsx/commit/b3f5905))
- Update renovate config ([17983a0](https://github.com/stacksjs/tlsx/commit/17983a0))
- Remove redundant examples ([57bf2e4](https://github.com/stacksjs/tlsx/commit/57bf2e4))
- Enhance sponsor ([ed1f81f](https://github.com/stacksjs/tlsx/commit/ed1f81f))
- Update readme ([2905dc9](https://github.com/stacksjs/tlsx/commit/2905dc9))
- Add github funding info ([6b7f18b](https://github.com/stacksjs/tlsx/commit/6b7f18b))
- Enhance sponsor ([6250275](https://github.com/stacksjs/tlsx/commit/6250275))
- Enhance funding and remove bun.lockb ([54daa9b](https://github.com/stacksjs/tlsx/commit/54daa9b))
- Update deps ([e7d6f17](https://github.com/stacksjs/tlsx/commit/e7d6f17))
- Add word to dictionary ([7c46c85](https://github.com/stacksjs/tlsx/commit/7c46c85))
- Add types docblocks ([32101cc](https://github.com/stacksjs/tlsx/commit/32101cc))
- Add tests ([982596c](https://github.com/stacksjs/tlsx/commit/982596c))
- Minor updates ([19593a0](https://github.com/stacksjs/tlsx/commit/19593a0))
- Add stargazer and zip ([00c8532](https://github.com/stacksjs/tlsx/commit/00c8532))
- Use workspaces ([bd8250b](https://github.com/stacksjs/tlsx/commit/bd8250b))
- Meta updates ([745246d](https://github.com/stacksjs/tlsx/commit/745246d))
- Adjust cover path ([0762987](https://github.com/stacksjs/tlsx/commit/0762987))
- Update deps ([9b6d18d](https://github.com/stacksjs/tlsx/commit/9b6d18d))
- Add types export ([04873b7](https://github.com/stacksjs/tlsx/commit/04873b7))

## ❤️ Contributors

- Chris ([@chrisbbreuer](https://github.com/chrisbbreuer))
- Cab-mikee ([@cab-mikee](https://github.com/cab-mikee))

## v0.9.0...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.9.0...main)

## 🚀 Enhancements

- Allow creating cert for multiple domains ([182414b](https://github.com/stacksjs/tlsx/commit/182414b))

## 🏡 Chore

- Lint changes ([24af332](https://github.com/stacksjs/tlsx/commit/24af332))
- Enhance team css ([9bc4103](https://github.com/stacksjs/tlsx/commit/9bc4103))
- Enhance css ([61dcc6b](https://github.com/stacksjs/tlsx/commit/61dcc6b))
- Enhance team description ([f6b5e9f](https://github.com/stacksjs/tlsx/commit/f6b5e9f))
- Use text lock file ([d640aad](https://github.com/stacksjs/tlsx/commit/d640aad))
- Update unocss ([b05cbd3](https://github.com/stacksjs/tlsx/commit/b05cbd3))
- Update bun ([6454ed8](https://github.com/stacksjs/tlsx/commit/6454ed8))
- Lint ([01239c4](https://github.com/stacksjs/tlsx/commit/01239c4))
- Several command improvements ([b0849dd](https://github.com/stacksjs/tlsx/commit/b0849dd))
- Add example ([25ca3ea](https://github.com/stacksjs/tlsx/commit/25ca3ea))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))
- Cab-mikee ([@cab-mikee](http://github.com/cab-mikee))

## v0.8.5...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.8.5...main)

## 🏡 Chore

- Doc updates ([48d20a1](https://github.com/stacksjs/tlsx/commit/48d20a1))
- Use tlsx links ([ee3c538](https://github.com/stacksjs/tlsx/commit/ee3c538))
- Adjust docs ([ba4c6a3](https://github.com/stacksjs/tlsx/commit/ba4c6a3))
- Adjust indentation ([136445f](https://github.com/stacksjs/tlsx/commit/136445f))
- Adjust docs ([b7a7eff](https://github.com/stacksjs/tlsx/commit/b7a7eff))
- Add default docs theme ([ef6e72e](https://github.com/stacksjs/tlsx/commit/ef6e72e))
- Build for node as well ([b15ba40](https://github.com/stacksjs/tlsx/commit/b15ba40))
- Use bun text lock file ([1a68aa2](https://github.com/stacksjs/tlsx/commit/1a68aa2))
- Enhance docs ([4f9a15a](https://github.com/stacksjs/tlsx/commit/4f9a15a))
- Rearrange dependencies ([a429348](https://github.com/stacksjs/tlsx/commit/a429348))
- Minor adjustments ([31ada27](https://github.com/stacksjs/tlsx/commit/31ada27))
- Add params jsdocs ([af38d30](https://github.com/stacksjs/tlsx/commit/af38d30))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.8.4...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.8.4...main)

## 🩹 Fixes

- Adjust paths after splitting ([7102a68](https://github.com/stacksjs/tlsx/commit/7102a68))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.8.3...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.8.3...main)

## 🏡 Chore

- Use bun instead of bunx ([004201f](https://github.com/stacksjs/tlsx/commit/004201f))
- Update bun version ([595d8ff](https://github.com/stacksjs/tlsx/commit/595d8ff))
- Adjust vitepress config ([6c05a1c](https://github.com/stacksjs/tlsx/commit/6c05a1c))
- Add minification and splitting to build ([92ce125](https://github.com/stacksjs/tlsx/commit/92ce125))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.8.2...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.8.2...main)

## 🩹 Fixes

- Ensure caCertPath is properly defined ([c2f6545](https://github.com/stacksjs/tlsx/commit/c2f6545))

## 🏡 Chore

- Ensure default basePath is defined ([ed0d76a](https://github.com/stacksjs/tlsx/commit/ed0d76a))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.8.1...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.8.1...main)

## 🩹 Fixes

- Ensure certPath & certKeyPath are properly defined ([553dc9b](https://github.com/stacksjs/tlsx/commit/553dc9b))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.8.0...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.8.0...main)

## 🏡 Chore

- Export default config ([ab6f0aa](https://github.com/stacksjs/tlsx/commit/ab6f0aa))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.7.6...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.7.6...main)

## 🚀 Enhancements

- Add `basePath` option ([562e339](https://github.com/stacksjs/tlsx/commit/562e339))

## 🏡 Chore

- Rename to rootCA ([36b0d80](https://github.com/stacksjs/tlsx/commit/36b0d80))
- Update generateCertificate name ([a334711](https://github.com/stacksjs/tlsx/commit/a334711))
- Make hostCertCN optional ([3c1cb49](https://github.com/stacksjs/tlsx/commit/3c1cb49))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.7.5...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.7.5...main)

## 🏡 Chore

- Add number type ([1d19e8c](https://github.com/stacksjs/tlsx/commit/1d19e8c))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.7.4...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.7.4...main)

## 🏡 Chore

- Make subjectAltNames nullable ([c527087](https://github.com/stacksjs/tlsx/commit/c527087))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.7.3...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.7.3...main)

## 🏡 Chore

- Ensure rootCAObject is nullable ([e2de06f](https://github.com/stacksjs/tlsx/commit/e2de06f))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.7.2...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.7.2...main)

## 🩹 Fixes

- Use nullable types ([1334809](https://github.com/stacksjs/tlsx/commit/1334809))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.7.1...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.7.1...main)

## 🏡 Chore

- Improve types ([3674dfe](https://github.com/stacksjs/tlsx/commit/3674dfe))
- Adjust default config ([d27b2bf](https://github.com/stacksjs/tlsx/commit/d27b2bf))

## ❤️ Contributors

- Chris <chrisbreuer93@gmail.com>

## v0.7.0...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.7.0...main)

## 🏡 Chore

- Update TlsConfig type ([47dc3cb](https://github.com/stacksjs/tlsx/commit/47dc3cb))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.6.0...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.6.0...main)

## 🚀 Enhancements

- Allow for more configurations ([0e92763](https://github.com/stacksjs/tlsx/commit/0e92763))

## 🏡 Chore

- Adjust readme ([a55cb5c](https://github.com/stacksjs/tlsx/commit/a55cb5c))
- Lint ([f6aef6d](https://github.com/stacksjs/tlsx/commit/f6aef6d))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.5.6...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.5.6...main)

## 🏡 Chore

- Improve dynamic usage of config and options ([6b1d90a](https://github.com/stacksjs/tlsx/commit/6b1d90a))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.5.5...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.5.5...main)

## 🏡 Chore

- Add missing verbose type ([76ab785](https://github.com/stacksjs/tlsx/commit/76ab785))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.5.4...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.5.4...main)

## 🏡 Chore

- Improve storeCert debug log ([0b7682e](https://github.com/stacksjs/tlsx/commit/0b7682e))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.5.3...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.5.3...main)

## 🩹 Fixes

- Remove AddCertOption ([3b9aed2](https://github.com/stacksjs/tlsx/commit/3b9aed2))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.5.2...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.5.2...main)

## 🏡 Chore

- Improve logging ([39aa7bf](https://github.com/stacksjs/tlsx/commit/39aa7bf))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.5.1...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.5.1...main)

## 🩹 Fixes

- Use tlsx debug prefix ([6796d0a](https://github.com/stacksjs/tlsx/commit/6796d0a))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.5.0...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.5.0...main)

## 🏡 Chore

- Update readme ([dc7bafe](https://github.com/stacksjs/tlsx/commit/dc7bafe))
- Ensure verbose output is configurable ([b225a04](https://github.com/stacksjs/tlsx/commit/b225a04))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.4.3...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.4.3...main)

## 🚀 Enhancements

- Add debug logs ([27b5da2](https://github.com/stacksjs/tlsx/commit/27b5da2))

## 🏡 Chore

- Adjust vscode settings ([03066d2](https://github.com/stacksjs/tlsx/commit/03066d2))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.4.2...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.4.2...main)

## 🚀 Enhancements

- Dummy feature test ([8298433](https://github.com/stacksjs/tlsx/commit/8298433))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.4.1...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.4.1...main)

## 🏡 Chore

- Remove unused scripts ([d3c5b41](https://github.com/stacksjs/tlsx/commit/d3c5b41))
- Adjust prepublish script ([acbe75d](https://github.com/stacksjs/tlsx/commit/acbe75d))
- Remove `body_path` ([96c65a0](https://github.com/stacksjs/tlsx/commit/96c65a0))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.4.0...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.4.0...main)

## 🏡 Chore

- Adjust links ([07e45ca](https://github.com/stacksjs/tlsx/commit/07e45ca))
- Remove postcompile ([8e8315e](https://github.com/stacksjs/tlsx/commit/8e8315e))
- Adjust bin logic ([bcf4781](https://github.com/stacksjs/tlsx/commit/bcf4781))
- Adjust package.json ([332ef74](https://github.com/stacksjs/tlsx/commit/332ef74))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.3.3...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.3.3...main)

## 🚀 Enhancements

- Compile & release bin for all OS ([338502a](https://github.com/stacksjs/tlsx/commit/338502a))

## 🏡 Chore

- Lint ([461ff31](https://github.com/stacksjs/tlsx/commit/461ff31))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.3.2...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.3.2...main)

## 🏡 Chore

- Add bunfig ([2935d40](https://github.com/stacksjs/tlsx/commit/2935d40))
- Use devdeps ([9eaf06a](https://github.com/stacksjs/tlsx/commit/9eaf06a))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.3.1...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.3.1...main)

## 🩹 Fixes

- Export name ([9ae58ce](https://github.com/stacksjs/tlsx/commit/9ae58ce))

## 🏡 Chore

- Remove unused calls ([5f8b22d](https://github.com/stacksjs/tlsx/commit/5f8b22d))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.3.0...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.3.0...main)

## 🏡 Chore

- Add Cert interface ([f96689a](https://github.com/stacksjs/tlsx/commit/f96689a))
- Minor updates ([f4bc353](https://github.com/stacksjs/tlsx/commit/f4bc353))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.2.0...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.2.0...main)

## 🏡 Chore

- Lint ([2c50c25](https://github.com/stacksjs/tlsx/commit/2c50c25))
- Update cert generation ([8e9e8e1](https://github.com/stacksjs/tlsx/commit/8e9e8e1))
- Adjust default validityDays ([ed67220](https://github.com/stacksjs/tlsx/commit/ed67220))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.1.3...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.1.3...main)

## 🚀 Enhancements

- Add caCertPath, certPath and keyPath ([62a4fa3](https://github.com/stacksjs/tlsx/commit/62a4fa3))

## 🏡 Chore

- Remove due to prepublishOnly ([12991d6](https://github.com/stacksjs/tlsx/commit/12991d6))
- Lint ([705f5c6](https://github.com/stacksjs/tlsx/commit/705f5c6))
- Use `bun publish` ([13a370f](https://github.com/stacksjs/tlsx/commit/13a370f))
- Move build.ts file ([37ebeb7](https://github.com/stacksjs/tlsx/commit/37ebeb7))
- Use eslint ([3604896](https://github.com/stacksjs/tlsx/commit/3604896))
- Housecleaning ([14f0503](https://github.com/stacksjs/tlsx/commit/14f0503))
- Config adjustments ([eee5ca4](https://github.com/stacksjs/tlsx/commit/eee5ca4))
- Several updates ([611d755](https://github.com/stacksjs/tlsx/commit/611d755))
- Add social links ([38eb2f1](https://github.com/stacksjs/tlsx/commit/38eb2f1))
- Make use of config ([bea49da](https://github.com/stacksjs/tlsx/commit/bea49da))
- Several improvements ([174ff4e](https://github.com/stacksjs/tlsx/commit/174ff4e))

## ❤️ Contributors

- Chris ([@chrisbbreuer](http://github.com/chrisbbreuer))

## v0.1.2...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.1.2...main)

## 🩹 Fixes

- Remove bu ([19ec3d1](https://github.com/stacksjs/tlsx/commit/19ec3d1))

## ❤️ Contributors

- Chris <chrisbreuer93@gmail.com>

## v0.1.1...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.1.1...main)

## 🏡 Chore

- Adjust post-compile ([8099adf](https://github.com/stacksjs/tlsx/commit/8099adf))

## ❤️ Contributors

- Chris <chrisbreuer93@gmail.com>

## v0.1.0...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.1.0...main)

## 🏡 Chore

- Adjust compile script ([8d43394](https://github.com/stacksjs/tlsx/commit/8d43394))

## ❤️ Contributors

- Chris <chrisbreuer93@gmail.com>

## v0.0.4...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.0.4...main)

## 🏡 Chore

- Wip ([37ba2a4](https://github.com/stacksjs/tlsx/commit/37ba2a4))
- Wip ([e804cdd](https://github.com/stacksjs/tlsx/commit/e804cdd))
- Wip ([6108d5b](https://github.com/stacksjs/tlsx/commit/6108d5b))
- Several fixes ([20c6683](https://github.com/stacksjs/tlsx/commit/20c6683))
- Wip ([9bf44e9](https://github.com/stacksjs/tlsx/commit/9bf44e9))
- Wip ([d667b1b](https://github.com/stacksjs/tlsx/commit/d667b1b))
- Wip ([01ed0db](https://github.com/stacksjs/tlsx/commit/01ed0db))
- Generate CA Cert add save CA to System Trust ([dfe9138](https://github.com/stacksjs/tlsx/commit/dfe9138))
- Add support for FireFox ([abd6af0](https://github.com/stacksjs/tlsx/commit/abd6af0))
- Fix CRT Creation ([e90c08d](https://github.com/stacksjs/tlsx/commit/e90c08d))
- Add ssl to docs ([37e974c](https://github.com/stacksjs/tlsx/commit/37e974c))
- Add ssl to docs ([2645708](https://github.com/stacksjs/tlsx/commit/2645708))
- Change Docs Title ([dd3a048](https://github.com/stacksjs/tlsx/commit/dd3a048))
- Resolves several issues ([6f7217b](https://github.com/stacksjs/tlsx/commit/6f7217b))
- Wip ([428921b](https://github.com/stacksjs/tlsx/commit/428921b))
- Wip ([67b6a7c](https://github.com/stacksjs/tlsx/commit/67b6a7c))
- Wip ([c57b8b7](https://github.com/stacksjs/tlsx/commit/c57b8b7))
- Wip ([3363f1d](https://github.com/stacksjs/tlsx/commit/3363f1d))
- Wip ([b09543d](https://github.com/stacksjs/tlsx/commit/b09543d))
- Wip ([289b5df](https://github.com/stacksjs/tlsx/commit/289b5df))
- Wip ([9807e78](https://github.com/stacksjs/tlsx/commit/9807e78))
- Wip ([88f11a7](https://github.com/stacksjs/tlsx/commit/88f11a7))
- Wip ([c5bce74](https://github.com/stacksjs/tlsx/commit/c5bce74))
- Wip ([97961e2](https://github.com/stacksjs/tlsx/commit/97961e2))
- Wip ([8e15a42](https://github.com/stacksjs/tlsx/commit/8e15a42))
- Wip ([233ad0b](https://github.com/stacksjs/tlsx/commit/233ad0b))
- Lint ([cc7beda](https://github.com/stacksjs/tlsx/commit/cc7beda))
- Fix ([4f90688](https://github.com/stacksjs/tlsx/commit/4f90688))
- Fix ([ff62c0e](https://github.com/stacksjs/tlsx/commit/ff62c0e))
- Remove all old CA in all browsers ([1d93d76](https://github.com/stacksjs/tlsx/commit/1d93d76))
- Remove unused import ([961e491](https://github.com/stacksjs/tlsx/commit/961e491))
- Fix ([02e4d39](https://github.com/stacksjs/tlsx/commit/02e4d39))
- Tune code ([8a7e0db](https://github.com/stacksjs/tlsx/commit/8a7e0db))
- Config add ([fa2175c](https://github.com/stacksjs/tlsx/commit/fa2175c))
- Config add ([2afe541](https://github.com/stacksjs/tlsx/commit/2afe541))
- Update dep ([aa84f9a](https://github.com/stacksjs/tlsx/commit/aa84f9a))
- Load config to cert from config file ([98b5e33](https://github.com/stacksjs/tlsx/commit/98b5e33))
- Updates ([048e2cf](https://github.com/stacksjs/tlsx/commit/048e2cf))
- More updates ([1c665df](https://github.com/stacksjs/tlsx/commit/1c665df))
- Use `@stacksjs/biome-config` ([41fe368](https://github.com/stacksjs/tlsx/commit/41fe368))
- Add utilities ([87efa32](https://github.com/stacksjs/tlsx/commit/87efa32))
- Fix auto lint and formatting ([06d9ba4](https://github.com/stacksjs/tlsx/commit/06d9ba4))
- Allow for `certPemOrPath` ([ae79658](https://github.com/stacksjs/tlsx/commit/ae79658))
- More `certPemOrPath` updates ([823525a](https://github.com/stacksjs/tlsx/commit/823525a))
- Move CertDetails ([659a638](https://github.com/stacksjs/tlsx/commit/659a638))
- Several updates ([eca65e4](https://github.com/stacksjs/tlsx/commit/eca65e4))
- More improvements ([3e243a6](https://github.com/stacksjs/tlsx/commit/3e243a6))
- Wip ([4e70d2f](https://github.com/stacksjs/tlsx/commit/4e70d2f))
- Wip ([18fdd92](https://github.com/stacksjs/tlsx/commit/18fdd92))
- Wip ([6713f3d](https://github.com/stacksjs/tlsx/commit/6713f3d))
- Wip ([b526938](https://github.com/stacksjs/tlsx/commit/b526938))
- Wip ([4d16e32](https://github.com/stacksjs/tlsx/commit/4d16e32))

## ✅ Tests

- Fix eslint errors ([ce1ef5e](https://github.com/stacksjs/tlsx/commit/ce1ef5e))

## ❤️ Contributors

- Chris <chrisbreuer93@gmail.com>
- Shicosoft <shicoweb@gmail.com>
- Mohamed Sherif <shicoweb@gmail.com>

## v0.0.3...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.0.3...main)

## 🏡 Chore

- Wip ([662f301](https://github.com/stacksjs/tlsx/commit/662f301))

## ❤️ Contributors

- Chris <chrisbreuer93@gmail.com>

## v0.0.2...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.0.2...main)

## 🏡 Chore

- Wip ([e9d2b37](https://github.com/stacksjs/tlsx/commit/e9d2b37))

## ❤️ Contributors

- Chris <chrisbreuer93@gmail.com>

## v0.0.1...main

[compare changes](https://github.com/stacksjs/tlsx/compare/v0.0.1...main)

## 🏡 Chore

- Wip ([b51ae09](https://github.com/stacksjs/tlsx/commit/b51ae09))

## ❤️ Contributors

- Chris <chrisbreuer93@gmail.com>

## ...main

## 🏡 Chore

- Wip ([b032de5](https://github.com/stacksjs/tlsx/commit/b032de5))
- Wip ([0bf0741](https://github.com/stacksjs/tlsx/commit/0bf0741))
- Wip ([05699f6](https://github.com/stacksjs/tlsx/commit/05699f6))
- Wip ([93f7aac](https://github.com/stacksjs/tlsx/commit/93f7aac))
- Wip ([5fff03a](https://github.com/stacksjs/tlsx/commit/5fff03a))
- Wip ([3d46d13](https://github.com/stacksjs/tlsx/commit/3d46d13))
- Wip ([6a160d4](https://github.com/stacksjs/tlsx/commit/6a160d4))

## ❤️ Contributors

- Chris <chrisbreuer93@gmail.com>
