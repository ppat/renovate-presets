# Changelog

## [1.1.1](https://github.com/ppat/renovate-presets/compare/v1.1.0...v1.1.1) (2026-12-30)


### 🚀 Enhancements + Bug Fixes

* **renovate-presets:** never mark a chore or internal-* major as breaking ([#189](https://github.com/ppat/renovate-presets/issues/189)) ([50db712](https://github.com/ppat/renovate-presets/commit/50db712842cb671b7888179baeb362451ab4ede2))
* **renovate-presets:** treat the alpine/k8s image as a kubectl version ([#188](https://github.com/ppat/renovate-presets/issues/188)) ([4ed51aa](https://github.com/ppat/renovate-presets/commit/4ed51aaab847f0370a01ca0cb4a47e7cff6fce24))

## [1.1.0](https://github.com/ppat/renovate-presets/compare/v1.0.1...v1.1.0) (2026-11-12)


### ✨ Features

* **renovate-presets:** github-actions bumps + pre-commit bumps should always use chore and never have breaking markers ([#179](https://github.com/ppat/renovate-presets/issues/179)) ([56cf0be](https://github.com/ppat/renovate-presets/commit/56cf0be482c8ed4171b3da7174fe880697168ec5))


### 🚀 Enhancements + Bug Fixes

* **renovate-presets:** group each language runtime in one branch across managers ([#177](https://github.com/ppat/renovate-presets/issues/177)) ([a9a2009](https://github.com/ppat/renovate-presets/commit/a9a20096c03129e07a8d3132c58d345c75a07060))

## [1.0.1](https://github.com/ppat/renovate-presets/compare/v1.0.0...v1.0.1) (2026-11-02)


### 🚀 Enhancements + Bug Fixes

* **renovate-presets:** various updates to dev-tools and github-actions presets ([#170](https://github.com/ppat/renovate-presets/issues/170)) ([153cf0d](https://github.com/ppat/renovate-presets/commit/153cf0d5a735f35e7f92878f96adabe277d1e833))

## [1.0.0](https://github.com/ppat/renovate-presets/compare/v0.3.0...v1.0.0) (2026-08-20)


### ⚠ BREAKING CHANGES

* **renovate-presets:** every major dependency update now carries '!' and will be treated as a breaking change by release-please. Repos on 0.x with bump-minor-pre-major get a minor; repos past 1.0 get a major. A repo where some majors cannot reach its consumers should strip the marker and re-add it only for the paths that ship -- see the README section added here for the pattern.
* **renovate-presets:** every repo extending these presets must add 'internal-dependencies' to its commitlint scope-enum before bumping its pin, or Renovate's own pull requests will fail commit-message lint and dependency updates will stop. 'dev-tools' can be dropped from the enum at the same time. Repos pinned to an earlier tag are unaffected until they move.

### Miscellaneous

* **github-actions:** update ppat/github-workflows (v4.4.0 -&gt; v5.0.0) ([#138](https://github.com/ppat/renovate-presets/issues/138)) ([9488a51](https://github.com/ppat/renovate-presets/commit/9488a51f110b9e04fcc8f724353588ec6ec71d04))


### 🛠 Improvements

* add CLAUDE.md covering blast radius, verification and the packageRules traps ([#147](https://github.com/ppat/renovate-presets/issues/147)) ([84b464f](https://github.com/ppat/renovate-presets/commit/84b464f36dfa7097d3978f6828d02e93fe242dca))


### ✨ Features

* **renovate-presets:** mark major updates breaking with '!' instead of an unparseable body ([#148](https://github.com/ppat/renovate-presets/issues/148)) ([6975695](https://github.com/ppat/renovate-presets/commit/6975695196dd3fb463a78da149c2ef0fac1b7813))
* **renovate-presets:** rename the dev-tools commit scope to internal-dependencies ([#142](https://github.com/ppat/renovate-presets/issues/142)) ([c1c4f58](https://github.com/ppat/renovate-presets/commit/c1c4f589d5404d95184e64eb7f339d3ce89a9445))


### 🚀 Enhancements + Bug Fixes

* **github-actions:** drop a groupName that renovate deletes before it can apply ([#143](https://github.com/ppat/renovate-presets/issues/143)) ([be3a1fb](https://github.com/ppat/renovate-presets/commit/be3a1fb384a081cb50838aee2c1f180cc8bd89fb))
* **renovate-presets:** drop the inert BREAKING CHANGE body and align the kubernetes rules with their descriptions ([#149](https://github.com/ppat/renovate-presets/issues/149)) ([eafcc4e](https://github.com/ppat/renovate-presets/commit/eafcc4e0c588ef6aa45ec208bbe2626010c5d8a7))

## [0.3.0](https://github.com/ppat/renovate-presets/compare/v0.2.1...v0.3.0) (2026-08-20)


### Miscellaneous

* **dev-tools:** update davidanson/markdownlint-cli2 (non-major) ([#135](https://github.com/ppat/renovate-presets/issues/135)) ([dbf32ec](https://github.com/ppat/renovate-presets/commit/dbf32ec1a8770f343a0a40dd9a72764878ef1892))
* **github-actions:** update ppat/github-workflows (v3.3.1 -&gt; v4.0.0) ([#133](https://github.com/ppat/renovate-presets/issues/133)) ([2a7c2a1](https://github.com/ppat/renovate-presets/commit/2a7c2a1190e54be822a830e7daa8e208e09a9f0b))
* **github-actions:** update ppat/github-workflows (v4.0.0 -&gt; v4.2.0) ([#136](https://github.com/ppat/renovate-presets/issues/136)) ([3693fbe](https://github.com/ppat/renovate-presets/commit/3693fbe9bf9cc2acf1161aa42ee30c45dd42cd33))
* **github-actions:** update ppat/github-workflows (v4.2.0 -&gt; v4.4.0) ([#137](https://github.com/ppat/renovate-presets/issues/137)) ([aa277e7](https://github.com/ppat/renovate-presets/commit/aa277e79f7d9e0b8926c7150c7f0461096019883))


### ✨ Features

* **dev-tools:** add bun to dev-tools manager list ([#140](https://github.com/ppat/renovate-presets/issues/140)) ([6ecce70](https://github.com/ppat/renovate-presets/commit/6ecce70c9487e0135acbb9942bdf423e319ca3eb))

## [0.2.1](https://github.com/ppat/renovate-presets/compare/v0.2.0...v0.2.1) (2026-07-03)


### 🚀 Enhancements + Bug Fixes

* **renovate-presets:** explicitly set min release age to 0 days on self developed github actions/workflows ([#131](https://github.com/ppat/renovate-presets/issues/131)) ([7e6bba7](https://github.com/ppat/renovate-presets/commit/7e6bba76acc7f889eca82c29361dcc192d82b5b5))

## [0.2.0](https://github.com/ppat/renovate-presets/compare/v0.1.1...v0.2.0) (2026-07-03)


### Miscellaneous

* **dev-tools:** update alessandrojcm/commitlint-pre-commit-hook (non-major) ([#127](https://github.com/ppat/renovate-presets/issues/127)) ([06302ce](https://github.com/ppat/renovate-presets/commit/06302ce0dd80b1f9226ee2fe0484edeedcf190ba))
* **dev-tools:** update davidanson/markdownlint-cli2 (non-major) ([#124](https://github.com/ppat/renovate-presets/issues/124)) ([a493014](https://github.com/ppat/renovate-presets/commit/a4930142259467b74819492c642b17ee231b03d8))
* **dev-tools:** update davidanson/markdownlint-cli2 (non-major) ([#126](https://github.com/ppat/renovate-presets/issues/126)) ([6f709ab](https://github.com/ppat/renovate-presets/commit/6f709aba32dc58f394836518ea6f9561d510dd25))
* **github-actions:** update ppat/github-workflows (v3.2.0 -&gt; v3.3.0) ([#128](https://github.com/ppat/renovate-presets/issues/128)) ([91b9a8e](https://github.com/ppat/renovate-presets/commit/91b9a8e9ca0d564dedaf4f65565ac5e2eab94a55))
* **github-actions:** update ppat/github-workflows (v3.3.0 -&gt; v3.3.1) ([#129](https://github.com/ppat/renovate-presets/issues/129)) ([b917a11](https://github.com/ppat/renovate-presets/commit/b917a11ca3ab9a9813f5d7b65dbf696efa3c6e6e))


### ✨ Features

* **renovate-presets:** distinguish between github-actions preset for github-actions provider & github-actions users ([#130](https://github.com/ppat/renovate-presets/issues/130)) ([5894845](https://github.com/ppat/renovate-presets/commit/5894845bdbec9ef2ab0b9abd1c22c12816cecb9d))

## [0.1.1](https://github.com/ppat/renovate-presets/compare/v0.1.0...v0.1.1) (2026-03-16)


### Miscellaneous

* **dev-tools:** update davidanson/markdownlint-cli2 (non-major) ([#119](https://github.com/ppat/renovate-presets/issues/119)) ([cac1388](https://github.com/ppat/renovate-presets/commit/cac1388d02728fec7005e3cf62391eb7e3bc924a))
* **dev-tools:** update davidanson/markdownlint-cli2 (non-major) ([#121](https://github.com/ppat/renovate-presets/issues/121)) ([ed0cad4](https://github.com/ppat/renovate-presets/commit/ed0cad45f4994590b4027176b1647ca94dac50e5))
* **dev-tools:** update pre-commit packages (non-major) ([#123](https://github.com/ppat/renovate-presets/issues/123)) ([370668f](https://github.com/ppat/renovate-presets/commit/370668f9657a16063f86723dc5d42708d3dbdd3d))
* **github-actions:** update ppat/github-workflows (v2.1.1 -&gt; v2.2.0) ([#115](https://github.com/ppat/renovate-presets/issues/115)) ([0f4af45](https://github.com/ppat/renovate-presets/commit/0f4af45b62e1d5ef27da71445572f160c8fbd577))
* **github-actions:** update ppat/github-workflows (v2.2.0 -&gt; v3.0.0) ([#117](https://github.com/ppat/renovate-presets/issues/117)) ([5ebcad7](https://github.com/ppat/renovate-presets/commit/5ebcad7122e5da99a464a5c2f64da699df3f48ef))
* **github-actions:** update ppat/github-workflows (v3.0.0 -&gt; v3.0.1) ([#118](https://github.com/ppat/renovate-presets/issues/118)) ([0e68eb2](https://github.com/ppat/renovate-presets/commit/0e68eb2679252f2ebdb79679806f46e08f88b915))
* **github-actions:** update ppat/github-workflows (v3.0.1 -&gt; v3.1.0) ([#120](https://github.com/ppat/renovate-presets/issues/120)) ([eaccf45](https://github.com/ppat/renovate-presets/commit/eaccf453e01b6a9daf6ee1d1d01123c9ad69fe8e))
* **github-actions:** update ppat/github-workflows (v3.1.0 -&gt; v3.2.0) ([#122](https://github.com/ppat/renovate-presets/issues/122)) ([787af26](https://github.com/ppat/renovate-presets/commit/787af26ccac96e16908a28718e16ba56843b23a3))

## [0.1.0](https://github.com/ppat/renovate-presets/compare/v0.0.4...v0.1.0) (2025-10-17)


### Miscellaneous

* **dev-tools:** update alessandrojcm/commitlint-pre-commit-hook (non-major) ([#112](https://github.com/ppat/renovate-presets/issues/112)) ([4a58b8d](https://github.com/ppat/renovate-presets/commit/4a58b8d7159f41978e17be3d849f6ffc15812653))
* **dev-tools:** update pre-commit/pre-commit-hooks (major) ([#110](https://github.com/ppat/renovate-presets/issues/110)) ([e827590](https://github.com/ppat/renovate-presets/commit/e827590f6f557898e0aaffb3fed327b6e9e79f5a))
* **github-actions:** update ppat/github-workflows (v2.0.1 -&gt; v2.0.3) ([#108](https://github.com/ppat/renovate-presets/issues/108)) ([9cde770](https://github.com/ppat/renovate-presets/commit/9cde770b91e051bb2f9083f68bec3655ab09118e))
* **github-actions:** update ppat/github-workflows (v2.0.3 -&gt; v2.1.1) ([#111](https://github.com/ppat/renovate-presets/issues/111)) ([e09b1b0](https://github.com/ppat/renovate-presets/commit/e09b1b06de7e5eb6b7cc82745915d585330a8127))
* update release-please cfg ([27ea686](https://github.com/ppat/renovate-presets/commit/27ea6869dfe58186772b7da2878dc0be74858db6))


### ✨ Features

* update dev-tools preset to handle mise updates ([#113](https://github.com/ppat/renovate-presets/issues/113)) ([e1f3410](https://github.com/ppat/renovate-presets/commit/e1f34106dd915e851338b8fd77e0f53018a2276b))
* update kubernetes preset to group flux updates ([#114](https://github.com/ppat/renovate-presets/issues/114)) ([2e97baf](https://github.com/ppat/renovate-presets/commit/2e97baf2803dcaa48dcf7e932a044b1d82982550))

## [0.0.4](https://github.com/ppat/renovate-presets/compare/v0.0.3...v0.0.4) (2025-08-24)


### Miscellaneous

* **github-actions:** update ppat/github-workflows (v2.0.0 -&gt; v2.0.1) ([#107](https://github.com/ppat/renovate-presets/issues/107)) ([2576d50](https://github.com/ppat/renovate-presets/commit/2576d504c25cc435730c1ddb219d0db27001fb44))


### ✨ Features

* renovate should update ppat github actions w/ out enforcing minimum release age ([#105](https://github.com/ppat/renovate-presets/issues/105)) ([59b7315](https://github.com/ppat/renovate-presets/commit/59b7315cb422d5aa0db19008c1729f8b3d140d0e))

## [0.0.3](https://github.com/ppat/renovate-presets/compare/v0.0.2...v0.0.3) (2025-07-28)


### Miscellaneous

* **dev-tools:** add markdown lint config ([#101](https://github.com/ppat/renovate-presets/issues/101)) ([44779e4](https://github.com/ppat/renovate-presets/commit/44779e453922ef963fe2b62667439f2029cb696d))
* **dev-tools:** update sirosen/texthooks (non-major) ([#103](https://github.com/ppat/renovate-presets/issues/103)) ([535c9d7](https://github.com/ppat/renovate-presets/commit/535c9d71bc51806931949f81c141bbecc42a9074))
* **github-actions:** update ppat/github-workflows (v0.1.0 -&gt; v0.1.1) ([#98](https://github.com/ppat/renovate-presets/issues/98)) ([b45d437](https://github.com/ppat/renovate-presets/commit/b45d437903473751509934c2d65c1c2ea0118172))
* **github-actions:** update ppat/github-workflows (v0.1.1 -&gt; v1.0.0) ([#102](https://github.com/ppat/renovate-presets/issues/102)) ([d0293f1](https://github.com/ppat/renovate-presets/commit/d0293f1bb9fbf33a84d1762829af05dd72f6f50e))
* **github-actions:** update renovatebot/github-action (v42.0.1 -&gt; v42.0.4) ([#93](https://github.com/ppat/renovate-presets/issues/93)) ([ea579da](https://github.com/ppat/renovate-presets/commit/ea579da6ad1f0605b5408924ecfdae16a01f2bbb))


### 🚀 Enhancements + Bug Fixes

* **renovate-presets:** do not tag reviewer and do not separate minor/patch for kubernetes ([#100](https://github.com/ppat/renovate-presets/issues/100)) ([253bef3](https://github.com/ppat/renovate-presets/commit/253bef3a23e8a18f76191ec18f52763895fc51f2))

## [0.0.2](https://github.com/ppat/renovate-presets/compare/v0.0.1...v0.0.2) (2025-07-05)


### 🚀 Enhancements + Bug Fixes

* **renovate-presets:** enable pinning digests in github-actions preset ([d099d9c](https://github.com/ppat/renovate-presets/commit/d099d9ca6f85cbeff0cbe0d9757f65d12e0d7ee9))

## 0.0.1 (2025-07-05)


### ⚠ BREAKING CHANGES

* re-organize renovate presets ([#70](https://github.com/ppat/renovate-presets/issues/70))

### Miscellaneous

* **dev-tools:** update adrienverge/yamllint (non-major) ([#81](https://github.com/ppat/renovate-presets/issues/81)) ([f7ff50e](https://github.com/ppat/renovate-presets/commit/f7ff50eeb0615ea9b6a630f900cf93001b33dd0d))
* **dev-tools:** update adrienverge/yamllint (non-major) ([#87](https://github.com/ppat/renovate-presets/issues/87)) ([daa3a23](https://github.com/ppat/renovate-presets/commit/daa3a23db4492465e96875512da05ab54b1a2378))
* **dev-tools:** update alessandrojcm/commitlint-pre-commit-hook (non-major) ([#77](https://github.com/ppat/renovate-presets/issues/77)) ([9240ef9](https://github.com/ppat/renovate-presets/commit/9240ef9f7c00dd0177ccf98d35d9e6afcd8c8b9e))
* **dev-tools:** update alessandrojcm/commitlint-pre-commit-hook (v9.18.0 -&gt; v9.19.0) ([#53](https://github.com/ppat/renovate-presets/issues/53)) ([6bb12a4](https://github.com/ppat/renovate-presets/commit/6bb12a4c37ad68d41b7087ebede6038bbe871d91))
* **dev-tools:** update alessandrojcm/commitlint-pre-commit-hook (v9.19.0 -&gt; v9.20.0) ([#61](https://github.com/ppat/renovate-presets/issues/61)) ([f16975b](https://github.com/ppat/renovate-presets/commit/f16975b5e9a987f50534ea9d85c743b47690f3d0))
* **dev-tools:** update dev-tools-npm-non-major ([#43](https://github.com/ppat/renovate-presets/issues/43)) ([5bd5a06](https://github.com/ppat/renovate-presets/commit/5bd5a06f14d86b875659d84fc1e462c8012bfd0d))
* **dev-tools:** update dev-tools-npm-non-major ([#58](https://github.com/ppat/renovate-presets/issues/58)) ([eb8af87](https://github.com/ppat/renovate-presets/commit/eb8af87d5714361918d4a28105e6d650442bf0d4))
* **dev-tools:** update dev-tools-npm-non-major ([#62](https://github.com/ppat/renovate-presets/issues/62)) ([e5a7dd5](https://github.com/ppat/renovate-presets/commit/e5a7dd5440d8012f289c4c1dffcca7599d798fca))
* **dev-tools:** update dev-tools-npm-non-major (19.4.0 -&gt; 19.4.1) ([#14](https://github.com/ppat/renovate-presets/issues/14)) ([243958f](https://github.com/ppat/renovate-presets/commit/243958f75f6abc30419e44d05bbc764d888060d3))
* **dev-tools:** update dev-tools-npm-non-major (19.4.1 -&gt; 19.5.0) ([#21](https://github.com/ppat/renovate-presets/issues/21)) ([e355da6](https://github.com/ppat/renovate-presets/commit/e355da68b2e027bd3f3f7c36dff4f92d30b4b805))
* **dev-tools:** update lockfile npm ([#55](https://github.com/ppat/renovate-presets/issues/55)) ([a6613b5](https://github.com/ppat/renovate-presets/commit/a6613b556468623566a56c2fbd4d59128e5dc122))
* **dev-tools:** update lockfile npm ([#63](https://github.com/ppat/renovate-presets/issues/63)) ([dd2e6da](https://github.com/ppat/renovate-presets/commit/dd2e6dac0f8d3a3dbd5ff6600a63ff248655a27d))
* **dev-tools:** update lockfile npm ([#66](https://github.com/ppat/renovate-presets/issues/66)) ([3977186](https://github.com/ppat/renovate-presets/commit/397718687b2b9988487b2d295a27a282f7f84e9f))
* **dev-tools:** update lockfile poetry ([#64](https://github.com/ppat/renovate-presets/issues/64)) ([72dad23](https://github.com/ppat/renovate-presets/commit/72dad230faa0d3b1f78afddad670e7b00940ae84))
* **dev-tools:** update poetry (major) (3.8.0 -&gt; 4.0.1) ([#38](https://github.com/ppat/renovate-presets/issues/38)) ([d74531c](https://github.com/ppat/renovate-presets/commit/d74531c0bb8e9a30999c5285c881284096673b45))
* **dev-tools:** update pre-commit (major) (v4.6.0 -&gt; v5.0.0) ([#39](https://github.com/ppat/renovate-presets/issues/39)) ([75cfade](https://github.com/ppat/renovate-presets/commit/75cfade5bb6ffe29bfb415e4521e1bf64e5a5e0d))
* **dev-tools:** update pre-commit (non-major) (v9.16.0 -&gt; v9.17.0) ([#15](https://github.com/ppat/renovate-presets/issues/15)) ([b0be722](https://github.com/ppat/renovate-presets/commit/b0be72299115092d5a6c68043387c2d71db97286))
* **dev-tools:** update pre-commit (non-major) (v9.17.0 -&gt; v9.18.0) ([#22](https://github.com/ppat/renovate-presets/issues/22)) ([218a7d5](https://github.com/ppat/renovate-presets/commit/218a7d599b4d4430ff699bd7314718b1e5489349))
* **dev-tools:** update pre-commit packages (non-major) ([#80](https://github.com/ppat/renovate-presets/issues/80)) ([309d87c](https://github.com/ppat/renovate-presets/commit/309d87c8231ce222c8ab05b9db7d200266542242))
* **dev-tools:** update renovate (37.440.7 -&gt; 39.9.1) ([#44](https://github.com/ppat/renovate-presets/issues/44)) ([9ed39dd](https://github.com/ppat/renovate-presets/commit/9ed39dd7b698ac3c9b11d5041c26c7b0a8f8aa28))
* **dev-tools:** update renovate (39.57.1 -&gt; 39.57.4) ([#57](https://github.com/ppat/renovate-presets/issues/57)) ([2294845](https://github.com/ppat/renovate-presets/commit/229484557e9de77883ed48a9ba62997270ca0739))
* **dev-tools:** update renovate (39.58.1 -&gt; 39.69.2) ([#60](https://github.com/ppat/renovate-presets/issues/60)) ([492e3ee](https://github.com/ppat/renovate-presets/commit/492e3ee831fa9f2bfa159d7d3fccb0a918f64058))
* **dev-tools:** update renovate (39.82.6 -&gt; 39.82.7) ([#65](https://github.com/ppat/renovate-presets/issues/65)) ([30bd3d3](https://github.com/ppat/renovate-presets/commit/30bd3d3ccf3982cb1317fd1aca962995e8df7522))
* **dev-tools:** update renovate (39.82.7 -&gt; 39.82.9) ([#67](https://github.com/ppat/renovate-presets/issues/67)) ([9ecd968](https://github.com/ppat/renovate-presets/commit/9ecd968afeb9ab660679ea7e1c1e67d24dfee853))
* **dev-tools:** update renovate (39.9.1 -&gt; 39.57.1) ([#56](https://github.com/ppat/renovate-presets/issues/56)) ([548e77b](https://github.com/ppat/renovate-presets/commit/548e77bb354d8414205bfb1a2a88a8b5e1ba460c))
* **github-actions:** update digest actions/cache (2cdf405 -&gt; 3624ceb) ([#20](https://github.com/ppat/renovate-presets/issues/20)) ([7455a2e](https://github.com/ppat/renovate-presets/commit/7455a2edbc7043e8abe74047a7f2401ff9812cab))
* **github-actions:** update digest actions/cache (3624ceb -&gt; 6849a64) ([#23](https://github.com/ppat/renovate-presets/issues/23)) ([a1a1822](https://github.com/ppat/renovate-presets/commit/a1a1822d51cc3c3dbcd9a9c04296fa02e0116b7b))
* **github-actions:** update digest actions/cache (6849a64 -&gt; 1bd1e32) ([#47](https://github.com/ppat/renovate-presets/issues/47)) ([3a740a3](https://github.com/ppat/renovate-presets/commit/3a740a365e4c4f669aa70809d6bc22742de14c4d))
* **github-actions:** update digest actions/checkout (eef6144 -&gt; 11bd719) ([#24](https://github.com/ppat/renovate-presets/issues/24)) ([c557eaf](https://github.com/ppat/renovate-presets/commit/c557eaf367a6810083c75beda900f08e42e5e7ea))
* **github-actions:** update digest github-actions-versions-non-major ([#19](https://github.com/ppat/renovate-presets/issues/19)) ([08f93ee](https://github.com/ppat/renovate-presets/commit/08f93ee76e30c71e7aa74e209a8fa9ba8b5ea6fd))
* **github-actions:** update digest github-actions-versions-non-major ([#26](https://github.com/ppat/renovate-presets/issues/26)) ([aa32094](https://github.com/ppat/renovate-presets/commit/aa320940fe79abfe9600d7ffa3df62206804e2ca))
* **github-actions:** update digest tj-actions/changed-files ([#75](https://github.com/ppat/renovate-presets/issues/75)) ([762e834](https://github.com/ppat/renovate-presets/commit/762e83477e8790bde72d92716c67778551c211c6))
* **github-actions:** update digest tj-actions/changed-files ([#76](https://github.com/ppat/renovate-presets/issues/76)) ([2928b7d](https://github.com/ppat/renovate-presets/commit/2928b7dc3d61f8b53cc9adfe43c607564be1ecca))
* **github-actions:** update digest tj-actions/changed-files (4edd678 -&gt; bab30c2) ([#48](https://github.com/ppat/renovate-presets/issues/48)) ([3db8869](https://github.com/ppat/renovate-presets/commit/3db88697641e361c8f138cb48d44676d95d9f412))
* **github-actions:** update poetry (1.8.3 -&gt; 1.8.4) ([#34](https://github.com/ppat/renovate-presets/issues/34)) ([3404bdd](https://github.com/ppat/renovate-presets/commit/3404bdd751fcfd5c4c7b6900d8bf0a76e09d23ed))
* **github-actions:** update rhysd/actionlint (v1.7.1 -&gt; v1.7.2) ([#25](https://github.com/ppat/renovate-presets/issues/25)) ([e03754c](https://github.com/ppat/renovate-presets/commit/e03754c0b606d97a592110736600f777177f0160))
* **github-actions:** update rhysd/actionlint (v1.7.2 -&gt; v1.7.3) ([#28](https://github.com/ppat/renovate-presets/issues/28)) ([cd35c7b](https://github.com/ppat/renovate-presets/commit/cd35c7bbee808fb4bbecfd4d6f533de530364434))
* **github-actions:** update rhysd/actionlint (v1.7.3 -&gt; v1.7.4) ([#37](https://github.com/ppat/renovate-presets/issues/37)) ([93c121c](https://github.com/ppat/renovate-presets/commit/93c121c93c407a28a11d6bf79e5bd8f4bc6e9bb4))
* **github-actions:** update tj-actions/changed-files (v44 -&gt; v45) ([#40](https://github.com/ppat/renovate-presets/issues/40)) ([97fbfe4](https://github.com/ppat/renovate-presets/commit/97fbfe4fc3662285e67da9befeff000116dc5f6a))
* renovate presets shouldn't include labels ([d8de764](https://github.com/ppat/renovate-presets/commit/d8de764d9d3c23b0e557e364d9e020cece8955e2))
* switch dependency type to dev-tools ([b9b5328](https://github.com/ppat/renovate-presets/commit/b9b53285df2e0c2223b7d485f2e1db923447ece9))
* update allowed commit message scopes in commitlint.config.js ([#10](https://github.com/ppat/renovate-presets/issues/10)) ([411e5ae](https://github.com/ppat/renovate-presets/commit/411e5aee5f50d7703d12f5ae01b94a10064aad72))
* update node (v20.15.1 -&gt; v20.17.0) ([#7](https://github.com/ppat/renovate-presets/issues/7)) ([2cd574e](https://github.com/ppat/renovate-presets/commit/2cd574e5f48ec2a68a073f0ed2e55acf34d8948b))
* update node (v20.17.0 -&gt; v22.11.0) ([#29](https://github.com/ppat/renovate-presets/issues/29)) ([a388eab](https://github.com/ppat/renovate-presets/commit/a388eabaca25ec509d3650fc8a531af2947d5d4a))
* update node (v22.11.0 -&gt; v22.12.0) ([#46](https://github.com/ppat/renovate-presets/issues/46)) ([8c1f639](https://github.com/ppat/renovate-presets/commit/8c1f639292eddbff55b024a5f868eca7aa686852))
* update npm lockfile ([#16](https://github.com/ppat/renovate-presets/issues/16)) ([2838eaf](https://github.com/ppat/renovate-presets/commit/2838eaf202537a0a04c353717440c2efc0a8c072))
* update npm lockfile ([#30](https://github.com/ppat/renovate-presets/issues/30)) ([c3eb434](https://github.com/ppat/renovate-presets/commit/c3eb434d63b8aa0892a5b6c6a7ca3af0e4d8b6e1))
* update npm lockfile ([#32](https://github.com/ppat/renovate-presets/issues/32)) ([67e7866](https://github.com/ppat/renovate-presets/commit/67e7866f65c80b2d71c859018d42be41046eb7d3))
* update npm lockfile ([#35](https://github.com/ppat/renovate-presets/issues/35)) ([1323a9d](https://github.com/ppat/renovate-presets/commit/1323a9d4f433786688545f23c3b98c74eac9bcc3))
* update npm lockfile ([#36](https://github.com/ppat/renovate-presets/issues/36)) ([04e641d](https://github.com/ppat/renovate-presets/commit/04e641d5755d2690c57df73c2cc5325b4678008d))
* update npm lockfile ([#41](https://github.com/ppat/renovate-presets/issues/41)) ([43e00fd](https://github.com/ppat/renovate-presets/commit/43e00fdca4f42d437ccf314d4c3c111c89651b61))
* update npm lockfile ([#45](https://github.com/ppat/renovate-presets/issues/45)) ([7d4696e](https://github.com/ppat/renovate-presets/commit/7d4696ea7862cfea336d614557a920b1b22683f5))
* update npm lockfile ([#49](https://github.com/ppat/renovate-presets/issues/49)) ([3b5f903](https://github.com/ppat/renovate-presets/commit/3b5f9037154a14b3e328eeaf6af2f1ebd2421c4b))
* update poetry (1.8.4 -&gt; 1.8.5) ([#52](https://github.com/ppat/renovate-presets/issues/52)) ([68235da](https://github.com/ppat/renovate-presets/commit/68235da9321c00919763b003cb49fb41025fc361))
* update poetry lockfile ([#17](https://github.com/ppat/renovate-presets/issues/17)) ([2257a9f](https://github.com/ppat/renovate-presets/commit/2257a9f522efadf3b7a480ff7e544b1d3166d0aa))
* update poetry lockfile ([#31](https://github.com/ppat/renovate-presets/issues/31)) ([b49521e](https://github.com/ppat/renovate-presets/commit/b49521ea6fcd32cc933c9a087f664a0df0b98971))
* update poetry lockfile ([#33](https://github.com/ppat/renovate-presets/issues/33)) ([9ead5fa](https://github.com/ppat/renovate-presets/commit/9ead5fae2d6bddf7158251c9340c289637ff3eb8))
* update poetry lockfile ([#42](https://github.com/ppat/renovate-presets/issues/42)) ([df6cf3c](https://github.com/ppat/renovate-presets/commit/df6cf3c5bf4cf844f7e84a89531cd09c4bc5e1ef))


### ✨ Features

* add and update presets ([#50](https://github.com/ppat/renovate-presets/issues/50)) ([b200605](https://github.com/ppat/renovate-presets/commit/b2006052ac278f1490b30f4292f1d1d6df5f659a))
* add initial set of presets - ci-dependencies, ci-dev-tools, ci-github-actions, default-commit-message ([#1](https://github.com/ppat/renovate-presets/issues/1)) ([1f54386](https://github.com/ppat/renovate-presets/commit/1f5438696a7d23076ec5faf2fae094b3bf501409))
* add kubernetes-api preset ([#54](https://github.com/ppat/renovate-presets/issues/54)) ([0167737](https://github.com/ppat/renovate-presets/commit/0167737107c7c6bd72a18749186e1afa09e5dd53))
* centrally enable automerge ([#71](https://github.com/ppat/renovate-presets/issues/71)) ([a219a76](https://github.com/ppat/renovate-presets/commit/a219a760d4ddb2c96e10c0be82bd5de5a216c603))
* enable auto-merge of additional trusted github actions: aquasecurity/*, github/* ([#83](https://github.com/ppat/renovate-presets/issues/83)) ([66ffde4](https://github.com/ppat/renovate-presets/commit/66ffde40a5f7e1b72c8dbbf97fcc4c0876d68b05))
* enable auto-merge of additional trusted github actions: googleapis/*, fluxcd/* ([#85](https://github.com/ppat/renovate-presets/issues/85)) ([b44d15b](https://github.com/ppat/renovate-presets/commit/b44d15bbb67b032a066391083bbc1d45417cf863))
* enable auto-merge of non-major updates to trusted github actions ([#82](https://github.com/ppat/renovate-presets/issues/82)) ([150a289](https://github.com/ppat/renovate-presets/commit/150a289e70627132aa6b5ef7e2ac4576b90e068a))


### 🚀 Enhancements + Bug Fixes

* **ci-dev-tools:** only update renovate npm package once every 7 days ([#4](https://github.com/ppat/renovate-presets/issues/4)) ([6b9e7eb](https://github.com/ppat/renovate-presets/commit/6b9e7eb26ad92c8e198ea426004cd4fcfd9ab22f))
* **default-commit-message:** only add commitMessageExtra on digest updates, not first time pins ([#5](https://github.com/ppat/renovate-presets/issues/5)) ([f8defaf](https://github.com/ppat/renovate-presets/commit/f8defafca2b7f422074a62982099f611d01c29ea))
* drop dependency label as it increases cardinality too much ([56fa1af](https://github.com/ppat/renovate-presets/commit/56fa1afe7a66a2eb95a73c66e44ed666090f704e))
* enusre semantic commit scope is set for github-actions dependency updates ([6dfc16d](https://github.com/ppat/renovate-presets/commit/6dfc16d610a2ca39bac442b419be34f15048a53d))
* fix commitMessageAction so that it doesn't violate commitlint subject-case rule ([76e49b2](https://github.com/ppat/renovate-presets/commit/76e49b255745f8e5d9cc9729fb1bcdbb9b8f1ff6))
* fix group and commit message across dev-tools + github-actions presets ([#73](https://github.com/ppat/renovate-presets/issues/73)) ([6e4e0f8](https://github.com/ppat/renovate-presets/commit/6e4e0f86a4f01c7ccf2c110593e28ee2ad079888))
* fix group names in presets ([#92](https://github.com/ppat/renovate-presets/issues/92)) ([a562553](https://github.com/ppat/renovate-presets/commit/a562553a3024822abadcfa28ba8aed0c9efae30f))
* grouping + semantic scope fixes for kubernetes preset ([#72](https://github.com/ppat/renovate-presets/issues/72)) ([c9098b7](https://github.com/ppat/renovate-presets/commit/c9098b7ffc7014843b342fd0943447403649562e))
* misc fixes for kubernetes + github-actions presets ([#74](https://github.com/ppat/renovate-presets/issues/74)) ([f2c6142](https://github.com/ppat/renovate-presets/commit/f2c61423d04aee00808474d7fc4a2b68ba8c7d95))
* modify min-release-age of kubernetes in kubernetes preset ([33160f8](https://github.com/ppat/renovate-presets/commit/33160f82415ef67274f35cac2175ebf410c589ee))
* re-organize renovate presets ([#70](https://github.com/ppat/renovate-presets/issues/70)) ([7b47937](https://github.com/ppat/renovate-presets/commit/7b479371b6244d272eb17534d62ff5b440adbb2f))
* **renovate-presets:** prevent github-actions updates from being automerged ([#78](https://github.com/ppat/renovate-presets/issues/78)) ([188c05d](https://github.com/ppat/renovate-presets/commit/188c05d1b8251b3db992170ffcdb4ad5507cfee7))
* semantic commit configuration ([#51](https://github.com/ppat/renovate-presets/issues/51)) ([0ad202d](https://github.com/ppat/renovate-presets/commit/0ad202d51f40c55c09f9fbd4585b6d3c9222413a))
* switch label from `update` to `dependency-type` ([#12](https://github.com/ppat/renovate-presets/issues/12)) ([63d8ba4](https://github.com/ppat/renovate-presets/commit/63d8ba43864f015368c8ad025cec93c693cb1fb9))
* switch presets to use mergable addLabels instead of non-mergable labels field ([#3](https://github.com/ppat/renovate-presets/issues/3)) ([0be02d8](https://github.com/ppat/renovate-presets/commit/0be02d8fedf8ab350111c366ef60ec12fb72d5d3))
* typo in github-actions preset ([eb7af95](https://github.com/ppat/renovate-presets/commit/eb7af95eb09c79d6df365ffe454a7f255403267f))
* typo in kubernetes preset ([97e21aa](https://github.com/ppat/renovate-presets/commit/97e21aaee3458efd33e53f931307b54f44e61e1d))
* update config for updating renovate itself ([#69](https://github.com/ppat/renovate-presets/issues/69)) ([d276f55](https://github.com/ppat/renovate-presets/commit/d276f55e66a15c435c42f64f3b3f686992b63370))
* update labels (dependency-type + dependency) ([e73544f](https://github.com/ppat/renovate-presets/commit/e73544f33b7e1e61cde82f90c1d2c62de64ea944))
* various fixes to renovate presets affecting group and scope ([#91](https://github.com/ppat/renovate-presets/issues/91)) ([1dd9625](https://github.com/ppat/renovate-presets/commit/1dd96257fab88e32ba6666aaf2241c60c01cc29d))
