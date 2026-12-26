# Changelog

## [1.2.3](https://github.com/SpechtLabs/kush/compare/v1.2.2...v1.2.3) (2026-12-26)


### Bug Fixes

* **deps:** update module github.com/charmbracelet/huh to v1.0.1 ([#326](https://github.com/SpechtLabs/kush/issues/326)) ([60f4708](https://github.com/SpechtLabs/kush/commit/60f4708d1130ab860412df8df7d80bf6e460dada))
* **deps:** update module k8s.io/client-go to v0.37.2 ([#241](https://github.com/SpechtLabs/kush/issues/241)) ([89e99ed](https://github.com/SpechtLabs/kush/commit/89e99edecf607802c2bf61c6a1dcd9cd7f14d36b))
* **deps:** update module k8s.io/client-go to v0.37.3 ([#317](https://github.com/SpechtLabs/kush/issues/317)) ([7c9dd9b](https://github.com/SpechtLabs/kush/commit/7c9dd9b8e573a0a2a021f3bb3309f7c824c3395f))
* **deps:** update module k8s.io/client-go to v0.37.4 ([#357](https://github.com/SpechtLabs/kush/issues/357)) ([3c19ff8](https://github.com/SpechtLabs/kush/commit/3c19ff830d43fc82ab27ee1e6dd3ef0b9f5e4a56))
* **deps:** update module k8s.io/client-go to v0.38.0 ([#382](https://github.com/SpechtLabs/kush/issues/382)) ([1d38e87](https://github.com/SpechtLabs/kush/commit/1d38e870277e838674197598ee73c90561a956f8))
* **nix:** update vendorHash for go.sum change in [#188](https://github.com/SpechtLabs/kush/issues/188) ([#207](https://github.com/SpechtLabs/kush/issues/207)) ([227cb54](https://github.com/SpechtLabs/kush/commit/227cb5459734fa76ca1e6e0abb0d1716350de97b))

## [1.2.2](https://github.com/SpechtLabs/kush/compare/v1.2.1...v1.2.2) (2026-10-05)


### Bug Fixes

* **deps:** require Go 1.27 and update client-go to v0.37.1 ([#148](https://github.com/SpechtLabs/kush/issues/148)) ([00ddaec](https://github.com/SpechtLabs/kush/commit/00ddaec7cbbd8cc233d0e26a88a11b031c169429))
* **nix:** build the flake with Go 1.27 and update its vendorHash ([#150](https://github.com/SpechtLabs/kush/issues/150)) ([9feb0a7](https://github.com/SpechtLabs/kush/commit/9feb0a7c4e19671cf63cd853331db8c0f93c7fa5))
* **release:** make the Homebrew cask pass brew style ([#151](https://github.com/SpechtLabs/kush/issues/151)) ([ac5fb78](https://github.com/SpechtLabs/kush/commit/ac5fb786d5e31a9aa43ad67637d12865134013e3))

## [1.2.1](https://github.com/SpechtLabs/kush/compare/v1.2.0...v1.2.1) (2026-10-04)


### Bug Fixes

* **deps:** update dependency markdown-it-emoji to ^3.1.0 ([#56](https://github.com/SpechtLabs/kush/issues/56)) ([c57d8f0](https://github.com/SpechtLabs/kush/commit/c57d8f0bb2fbc2a36d720fc20ad6c76a7b8ae02b))
* **deps:** update dependency mermaid to ^11.16.1 ([#74](https://github.com/SpechtLabs/kush/issues/74)) ([e9404a9](https://github.com/SpechtLabs/kush/commit/e9404a92d787d05c93c8d69a2e8ce7d6c1d823d8))
* **deps:** update dependency mermaid to ^11.17.0 ([#84](https://github.com/SpechtLabs/kush/issues/84)) ([89671cc](https://github.com/SpechtLabs/kush/commit/89671ccd1bdc682fc39be8d1fd70419635576dfe))
* **deps:** update docs dependencies ([#123](https://github.com/SpechtLabs/kush/issues/123)) ([2ff8b73](https://github.com/SpechtLabs/kush/commit/2ff8b731918ff685e809b077d6cd5d64e8f61a78))
* **deps:** update docs dependencies ([#95](https://github.com/SpechtLabs/kush/issues/95)) ([172272d](https://github.com/SpechtLabs/kush/commit/172272d42f3ededb3b6509384771ec104ad182fa))

## [1.2.0](https://github.com/SpechtLabs/kush/compare/v1.1.1...v1.2.0) (2026-07-16)


### Features

* support ordered execution hooks ([#45](https://github.com/SpechtLabs/kush/issues/45)) ([cddab59](https://github.com/SpechtLabs/kush/commit/cddab5966a33860ce40476a5fad0341b717ef969))


### Bug Fixes

* **release:** generate conventional Krew PR titles ([#47](https://github.com/SpechtLabs/kush/issues/47)) ([64a114e](https://github.com/SpechtLabs/kush/commit/64a114e3b807ad57bac5cd3512a747da7cb4bbe4))

## [1.1.1](https://github.com/SpechtLabs/kush/compare/v1.1.0...v1.1.1) (2026-07-13)


### Bug Fixes

* **krew:** publish v1.1.0 manifest ([#41](https://github.com/SpechtLabs/kush/issues/41)) ([befe232](https://github.com/SpechtLabs/kush/commit/befe232fe4aad26e1ccd3ccdcb6cbf551c0ae5c2))
* **release:** make tag publishing retryable ([#38](https://github.com/SpechtLabs/kush/issues/38)) ([4d5644e](https://github.com/SpechtLabs/kush/commit/4d5644e87b6d679a5458e6320f404e74e91fb3a5))

## [1.1.0](https://github.com/SpechtLabs/kush/compare/v1.0.1...v1.1.0) (2026-07-13)


### Features

* add Nix flake, package, and docs ([#32](https://github.com/SpechtLabs/kush/issues/32)) ([152367d](https://github.com/SpechtLabs/kush/commit/152367d00723fd48209bf783fea17cd4ce61dc1c))
* add pre-exec hooks ([#34](https://github.com/SpechtLabs/kush/issues/34)) ([8a3c471](https://github.com/SpechtLabs/kush/commit/8a3c47199eb45d730601934020f2783669ec4eeb))
* **krew:** Publish kush as a self-hosted Krew plugin ([#31](https://github.com/SpechtLabs/kush/issues/31)) ([c7b84fe](https://github.com/SpechtLabs/kush/commit/c7b84fe5e3bddc0b72d4336bd752c8a5958febba))

## [1.0.1](https://github.com/SpechtLabs/kush/compare/v1.0.0...v1.0.1) (2026-07-10)


### Bug Fixes

* **deps:** update docs dependencies ([#23](https://github.com/SpechtLabs/kush/issues/23)) ([a6f1608](https://github.com/SpechtLabs/kush/commit/a6f1608ac3e47435186fc9ccb32a6a817d325da7))

## 1.0.0 (2026-07-10)


### Features

* add kush, ephemeral isolated kube-context subshells ([#2](https://github.com/SpechtLabs/kush/issues/2)) ([64b3162](https://github.com/SpechtLabs/kush/commit/64b3162e3498d1f16b5a8231911385cf980feab7))
