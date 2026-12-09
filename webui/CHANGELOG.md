# Changelog

## [0.12.0](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.11.1...webui-v0.12.0) (2026-12-09)


### Features

* **result:** more Alliance linkbacks — variant panel, sequence strip, canvas pins ([43ee24a](https://github.com/alliance-genome/agr_pavi/commit/43ee24a861bcf826b0b9f2eaa12378a2f5f4121b))

## [0.11.1](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.11.0...webui-v0.11.1) (2026-12-01)


### Bug Fixes

* **result:** flip summary label between 'Click to expand' and 'Click to collapse' ([126dc4b](https://github.com/alliance-genome/agr_pavi/commit/126dc4b980caa7a3601c923d7b171953bfb0b0c6))
* **result:** flip summary label between 'Click to expand' and 'Click to collapse' ([76b037c](https://github.com/alliance-genome/agr_pavi/commit/76b037cf67ed44871130d9eacdaba61da91a2a3f))


### Reverts

* **result:** restore original ±25 Nightingale initial viewport ([d25d18c](https://github.com/alliance-genome/agr_pavi/commit/d25d18c0ab1dc57c6088e8cefe4c0cb03d1b20e7))
* **result:** restore original ±25 Nightingale initial viewport ([5dc0e2d](https://github.com/alliance-genome/agr_pavi/commit/5dc0e2dff0312f302846908b3d37707e8347db40))

## [0.11.0](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.10.0...webui-v0.11.0) (2026-11-23)


### Features

* **result:** link pairwise identity + domain labels back to Alliance gene pages ([66d462a](https://github.com/alliance-genome/agr_pavi/commit/66d462ae18311efecdd1bf73e254ea9fa5ca6f52))
* **result:** link pairwise identity + domain labels back to Alliance gene pages ([62ea8e5](https://github.com/alliance-genome/agr_pavi/commit/62ea8e536f2b2a98ee556e7ecf723ea3f8a6dea9))


### Bug Fixes

* **webui:** quiet expected prod log noise + offer reload on stale server actions ([0f0de30](https://github.com/alliance-genome/agr_pavi/commit/0f0de30116d7b3586e46a88aa5bd1c3da0c46cd9))
* **webui:** quiet expected prod log noise + offer reload on stale server actions ([#1102](https://github.com/alliance-genome/agr_pavi/issues/1102)) ([0b14fdf](https://github.com/alliance-genome/agr_pavi/commit/0b14fdfccfa2f3be85ad2f3d45678d903adc3b7f))


### Reverts

* **result:** restore Nightingale as default viewer, keep canvas as opt-in ([8375651](https://github.com/alliance-genome/agr_pavi/commit/83756513e3fcc4bba15f3551963e30a0bb761d61))
* **result:** restore Nightingale as default viewer, keep canvas as opt-in ([f8561cd](https://github.com/alliance-genome/agr_pavi/commit/f8561cdd78b00e0c238a8eba70f1dacbf4ac078e))

## [0.10.0](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.9.1...webui-v0.10.0) (2026-11-18)


### Features

* **result:** replace Nightingale viewer with msa-canvas + preserve sibling panels ([#1098](https://github.com/alliance-genome/agr_pavi/issues/1098)) ([c9671ae](https://github.com/alliance-genome/agr_pavi/commit/c9671ae3117e81a3455755422cc45a105d774163))


### Bug Fixes

* **webui:** disambiguate same-symbol orthologs in pairwise identity matrix ([#1096](https://github.com/alliance-genome/agr_pavi/issues/1096)) ([1530745](https://github.com/alliance-genome/agr_pavi/commit/153074537c827b6af62e84a617ff4dcf9a7ecc69))

## [0.9.1](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.9.0...webui-v0.9.1) (2026-11-06)


### Bug Fixes

* **webui:** drop LOW-impact variants + raise allele fetch cap ([#1093](https://github.com/alliance-genome/agr_pavi/issues/1093)) ([ce17f20](https://github.com/alliance-genome/agr_pavi/commit/ce17f201ec92940bdf1c844026f8ad26f92f7958))
* **webui:** slim per-variant consequence rows in allele serverAction ([#1095](https://github.com/alliance-genome/agr_pavi/issues/1095)) ([467eaef](https://github.com/alliance-genome/agr_pavi/commit/467eaef7db264955960149d8da954ca6f0ee63d4))

## [0.9.0](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.8.3...webui-v0.9.0) (2026-11-04)


### Features

* **pipeline+webui:** gate unsupported variant classes with user-visible reason ([#1091](https://github.com/alliance-genome/agr_pavi/issues/1091)) ([daf9032](https://github.com/alliance-genome/agr_pavi/commit/daf9032b96116d968f77262135cad1fdb4f2bcf9))

## [0.8.3](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.8.2...webui-v0.8.3) (2026-10-09)


### Bug Fixes

* **webui:** default to the longest coding transcript when none is canonical ([#1056](https://github.com/alliance-genome/agr_pavi/issues/1056)) ([b730d53](https://github.com/alliance-genome/agr_pavi/commit/b730d536b7e5c5aefcb836a273eb2870a864f007)), closes [#1007](https://github.com/alliance-genome/agr_pavi/issues/1007)

## [0.8.2](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.8.1...webui-v0.8.2) (2026-10-09)


### Bug Fixes

* **webui:** finish the Next.js 16 upgrade so webui checks pass again ([#1051](https://github.com/alliance-genome/agr_pavi/issues/1051)) ([c913239](https://github.com/alliance-genome/agr_pavi/commit/c913239fa8e48f9b95c62505d4dbb69217bac213))
* **webui:** update next to 16.3.8 and handlebars to 4.7.10 ([#1054](https://github.com/alliance-genome/agr_pavi/issues/1054)) ([10716ba](https://github.com/alliance-genome/agr_pavi/commit/10716baf9084758762d442f210c0123cc4d474ed))

## [0.8.1](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.8.0...webui-v0.8.1) (2026-09-28)


### Bug Fixes

* **webui:** show why a job's results are unavailable ([#1016](https://github.com/alliance-genome/agr_pavi/issues/1016)) ([d38fa53](https://github.com/alliance-genome/agr_pavi/commit/d38fa53c6928af2b3e1b5910469cdee751a243de)), closes [#1006](https://github.com/alliance-genome/agr_pavi/issues/1006)

## [0.8.0](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.7.0...webui-v0.8.0) (2026-09-23)


### Features

* **webui:** preselect and label the canonical transcript for searched genes ([#1005](https://github.com/alliance-genome/agr_pavi/issues/1005)) ([372a5df](https://github.com/alliance-genome/agr_pavi/commit/372a5df26b8edbb7cbc0480a30bae3703b57eaa2))

## [0.7.0](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.6.3...webui-v0.7.0) (2026-09-23)


### Features

* **webui:** preselect the MANE Select transcript for human genes ([#1004](https://github.com/alliance-genome/agr_pavi/issues/1004)) ([d8272ea](https://github.com/alliance-genome/agr_pavi/commit/d8272eaa76812e62cd162cf7df4ae24812551e4c))


### Bug Fixes

* **webui:** build and test the webui from webui/ alone; repair Cypress ([#999](https://github.com/alliance-genome/agr_pavi/issues/999)) ([70c6acf](https://github.com/alliance-genome/agr_pavi/commit/70c6acfd0fdd859a5b24cb91d92f8160902a4fab))

## [0.6.3](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.6.2...webui-v0.6.3) (2026-09-22)


### Bug Fixes

* **ci:** repair lock-comment size limit, post-merge deploy and three check failures ([#995](https://github.com/alliance-genome/agr_pavi/issues/995)) ([74e0fdd](https://github.com/alliance-genome/agr_pavi/commit/74e0fdd1e823dd7c72c122f05b8cef6d0a22580f))

## [0.6.2](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.6.1...webui-v0.6.2) (2026-09-22)


### Bug Fixes

* **deps:** patch remaining fixable Dependabot alerts (round 2) ([#992](https://github.com/alliance-genome/agr_pavi/issues/992)) ([441d557](https://github.com/alliance-genome/agr_pavi/commit/441d5579fcfc542781ad6610b0613144cfe6353f))
* **webui:** fully hide ortholog alignment and bulk upload in production ([#989](https://github.com/alliance-genome/agr_pavi/issues/989)) ([cda5f90](https://github.com/alliance-genome/agr_pavi/commit/cda5f90448b38493bf1d6270697613a712aae197))
* **webui:** preselect the canonical protein-coding transcript ([#990](https://github.com/alliance-genome/agr_pavi/issues/990)) ([a5a8520](https://github.com/alliance-genome/agr_pavi/commit/a5a852029376a8cc58ff04f3d6e8a821e993f259))

## [0.6.1](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.6.0...webui-v0.6.1) (2026-09-22)


### Bug Fixes

* **ci:** green the code-checks debt ([#927](https://github.com/alliance-genome/agr_pavi/issues/927)) ([b73159b](https://github.com/alliance-genome/agr_pavi/commit/b73159b7b2377dc5a151952ff1ebc9b6147131be))
* **ci:** green the code-checks debt tracked in [#927](https://github.com/alliance-genome/agr_pavi/issues/927) ([2394e35](https://github.com/alliance-genome/agr_pavi/commit/2394e3594a6cdb5f719537960d068af62da345b0))
* **deps:** bump urllib3 2.6.3 -&gt; 2.8.0 across remaining manifests ([#985](https://github.com/alliance-genome/agr_pavi/issues/985)) ([f4e8d62](https://github.com/alliance-genome/agr_pavi/commit/f4e8d62e7bfb86eaacd4b6829357217d355d6c0a))
* **webui-infra:** make amplify-alpha an optional extra so the lock resolves ([#988](https://github.com/alliance-genome/agr_pavi/issues/988)) ([185eec5](https://github.com/alliance-genome/agr_pavi/commit/185eec59a902eed329668f468f40d57d6e6106a1)), closes [#927](https://github.com/alliance-genome/agr_pavi/issues/927)
* **webui:** override vulnerable transitive deps (2 critical, 10 high) ([#986](https://github.com/alliance-genome/agr_pavi/issues/986)) ([7c4c380](https://github.com/alliance-genome/agr_pavi/commit/7c4c3801d0fde337edff52027ec5ab23f9fadc05))

## [0.6.0](https://github.com/alliance-genome/agr_pavi/compare/webui-v0.5.0...webui-v0.6.0) (2026-09-21)


### Features

* export a finished job as JSON, FASTA, or variants CSV ([f76231b](https://github.com/alliance-genome/agr_pavi/commit/f76231be9b7b7abaf37ca072cfb0997696b0f5a7))
* surface component versions (WebUI footer + API /health) ([8e3e291](https://github.com/alliance-genome/agr_pavi/commit/8e3e2914a15a1468bf289ac34a5055fcf58c0b07))
* **webui:** /submit-bulk page wiring upload to the alignment form ([d0b2cc4](https://github.com/alliance-genome/agr_pavi/commit/d0b2cc4416ab528324de203bdde6f04c96124ff8))
* **webui:** add AlleleSource to AlleleInfo, tag gene-fetched alleles ([25786f8](https://github.com/alliance-genome/agr_pavi/commit/25786f8fa3a1f49a0416f1a0a4d0af58257e8291))
* **webui:** add best-effort searchVariants server action ([6627153](https://github.com/alliance-genome/agr_pavi/commit/66271537a5f714de4ba6b2a721a5b661eaae87b4))
* **webui:** add GenomeFeatureView client renderer ([ad6a21e](https://github.com/alliance-genome/agr_pavi/commit/ad6a21ec890b4d060c1090df52f535336660977d))
* **webui:** add genomic HGVS detector for allele search ([d064028](https://github.com/alliance-genome/agr_pavi/commit/d0640284cba9f5ec266ce0bddfec484ae4f83911))
* **webui:** add in-app User Guide at /help/guide ([807c483](https://github.com/alliance-genome/agr_pavi/commit/807c483be363765e9b1a8858c61197c13f821cee))
* **webui:** add lookupVariantByHgvs server action ([b4ef659](https://github.com/alliance-genome/agr_pavi/commit/b4ef65928dde5c590ac3611c8c308575b5383ee1))
* **webui:** add pure track-config builders for transcript viewer ([68b5d90](https://github.com/alliance-genome/agr_pavi/commit/68b5d9054678bc1a431bb159ab19b0a72b6e9ae6))
* **webui:** add TranscriptViewerDialog wrapping the genome feature view ([97a8e61](https://github.com/alliance-genome/agr_pavi/commit/97a8e61aeab957832a8f8ed6ed25ad2a862e0919))
* **webui:** add View transcripts button to alignment entry ([a397f69](https://github.com/alliance-genome/agr_pavi/commit/a397f699694ccc5129a504a05209edc87c7656a0))
* **webui:** bulk upload template + skipped-rows report ([c19825d](https://github.com/alliance-genome/agr_pavi/commit/c19825de05bc0446f0e432f4601ee59a8fde3c19))
* **webui:** colour the transcript viewer isoform models ([1f825b0](https://github.com/alliance-genome/agr_pavi/commit/1f825b0bb05bdb4d5f0dff54b31413711b97d7ef))
* **webui:** declutter the bulk-upload page ([e263301](https://github.com/alliance-genome/agr_pavi/commit/e263301a8d8b60e503feab170fcc6a8b53270382))
* **webui:** edit a submitted query instead of starting over ([13d9f06](https://github.com/alliance-genome/agr_pavi/commit/13d9f06ed768f92e8f4751e7f25ebe09c2caabcf))
* **webui:** env-driven basePath support for serving under /pavi ([e152420](https://github.com/alliance-genome/agr_pavi/commit/e1524203a01b6006117f2313824b8d52ca93df15))
* **webui:** environment corner ribbon (BETA/DEV) ([7faa97c](https://github.com/alliance-genome/agr_pavi/commit/7faa97c04172800b10d0a754690c6e655c614ad1))
* **webui:** fetch transcript models from tabix GFF instead of NCList ([7ef65d3](https://github.com/alliance-genome/agr_pavi/commit/7ef65d3008ccb2768069baa70239c1026c5ead67))
* **webui:** hint users to enter full HGVS when a bare position is typed ([f72b196](https://github.com/alliance-genome/agr_pavi/commit/f72b19671a2b93e351c959d2ba8c1e536ee11d76))
* **webui:** let JobSubmitForm accept pre-filled initialGenes ([00d8d63](https://github.com/alliance-genome/agr_pavi/commit/00d8d6347ee40a1609913be20b76cb4f1e2d2040))
* **webui:** link the User Guide from the home page CTA ([816e8a6](https://github.com/alliance-genome/agr_pavi/commit/816e8a684f01a9ab06ad4c1a51e452fe792572b6))
* **webui:** look up variants by allele name in the Alleles box ([97a4f09](https://github.com/alliance-genome/agr_pavi/commit/97a4f09dbacba7491ba7911dde5058e3a636029d))
* **webui:** merge searched alleles into alleleList, preserve selection on append ([565b330](https://github.com/alliance-genome/agr_pavi/commit/565b33060252402e8d064a8afbd88004f6bb6231))
* **webui:** parse bulk gene-list files (CSV/TSV/xlsx) ([4f37144](https://github.com/alliance-genome/agr_pavi/commit/4f371447ebd6bf3a8d3561c005b03bf24ce667af))
* **webui:** pin zebrafish to GRCz11 (9.0.0) tracks with an assembly disclaimer ([8f25ecc](https://github.com/alliance-genome/agr_pavi/commit/8f25ecc65e3cb7ed2e713099cae866b3c4be3693))
* **webui:** pre-select transcripts by name via initialTranscriptNames ([3f6b45f](https://github.com/alliance-genome/agr_pavi/commit/3f6b45f1bf42e0ae96d0a4e3a3f8ea3017c02b33))
* **webui:** publication-quality SVG figure export for alignments ([a3fc316](https://github.com/alliance-genome/agr_pavi/commit/a3fc3162710579bcb27925be6fa11e1c389d89dc))
* **webui:** replace homepage feature icons with branded SVG set ([1d85e38](https://github.com/alliance-genome/agr_pavi/commit/1d85e38217779d8c568b0a856c73dc6648f7e211))
* **webui:** resolve bulk rows to gene entries (best-effort) ([4a2bf25](https://github.com/alliance-genome/agr_pavi/commit/4a2bf25686e94c1ed9b6d06470fa90c261ab8048))
* **webui:** search/paste a variant by HGVS in the Alleles box ([ab218cc](https://github.com/alliance-genome/agr_pavi/commit/ab218cc12f5723947720249bcbeec4244088b0e0))
* **webui:** show a clear notice when a gene has no transcript models ([291c12a](https://github.com/alliance-genome/agr_pavi/commit/291c12a6b4316a8c4242d4e2349c6b35e23008b7))
* **webui:** show all isoforms in the transcript viewer (vendored genomefeatures) ([aec3582](https://github.com/alliance-genome/agr_pavi/commit/aec358205ce810eeeb6cc56f2ff74c3ef2b25ac2))


### Bug Fixes

* **ci:** ignore E203 (ruff slice conflict) + correct misplaced flake8 noqa ([2fc16f4](https://github.com/alliance-genome/agr_pavi/commit/2fc16f4f01e60fc959fa21c7f22646e62dafcc73))
* **webui:** add spacing between coordinate axis and first transcript ([dd53069](https://github.com/alliance-genome/agr_pavi/commit/dd53069e96f229eb10e2a05d3d0d80a742e4b92f))
* **webui:** add spacing between Help tab icons and their labels ([00260cd](https://github.com/alliance-genome/agr_pavi/commit/00260cdd0344bbd2c1c68fcb05ce8a2d7304981f))
* **webui:** an explicitly searched allele overrides the transcript filter ([368a977](https://github.com/alliance-genome/agr_pavi/commit/368a9772ec8810096ad674b407970c10e6e1c0f0))
* **webui:** auto-dismiss the allele search status message ([0797e26](https://github.com/alliance-genome/agr_pavi/commit/0797e268662d43b4514a6497e76bf2953001efd7))
* **webui:** don't pin zebrafish to GRCz11 tracks (assembly mismatch) ([36ba241](https://github.com/alliance-genome/agr_pavi/commit/36ba241ae33003395c1d0a78e7a8b127983290f8))
* **webui:** guard against unmount during genomefeatures dynamic import ([a0a5e68](https://github.com/alliance-genome/agr_pavi/commit/a0a5e687dc2ade350d7506ab6f1ca46055d32b07))
* **webui:** keep MOCK_API off in production ([398a5da](https://github.com/alliance-genome/agr_pavi/commit/398a5da92ce53f405eee64afb05895d887f01459))
* **webui:** keep user-added variants visible past the allele filters ([296f2e4](https://github.com/alliance-genome/agr_pavi/commit/296f2e41461b8b07c415f85047fd90758108f1ce))
* **webui:** make mock-mode results page render (visual testing) ([e704419](https://github.com/alliance-genome/agr_pavi/commit/e704419378ebb85e392137a8dc25595c9f8cd1f8))
* **webui:** repair strict typecheck for CI ([bc1c042](https://github.com/alliance-genome/agr_pavi/commit/bc1c04270b9d4ca6408c95243059d2821614ab73))
* **webui:** resolve gene from initialGeneId so transcripts/alleles load ([bf830f6](https://github.com/alliance-genome/agr_pavi/commit/bf830f601c12b8596928a64e76aee4b3b32c316a))
* **webui:** show pre-selected alleles that the transcript filter hides ([20aa148](https://github.com/alliance-genome/agr_pavi/commit/20aa148931acaf437a3299da7df69fbb2178012c))
* **webui:** species-scoped gene search + guard bulk resolve errors ([594f309](https://github.com/alliance-genome/agr_pavi/commit/594f309f2577c706d8e6dbaabc2724f3afe4b3fd))
* **webui:** stop service worker serving stale pages (breaks Server Actions) ([81e486c](https://github.com/alliance-genome/agr_pavi/commit/81e486c1559780cc3592afcffb0546abe660df27))
* **webui:** strip dead JBrowse-1 "full view" links from transcript viewer ([bb5d8fa](https://github.com/alliance-genome/agr_pavi/commit/bb5d8fae50df496de5102878b504ec0be3d734a2))
* **webui:** tidy footer version display (strip component prefix, single v) ([984b066](https://github.com/alliance-genome/agr_pavi/commit/984b066cefa7b38b401164a95dad4837ffe982e2))
* **webui:** truncate long allele names in the Alleles dropdown ([0280688](https://github.com/alliance-genome/agr_pavi/commit/0280688d09e421e3e8da6faca62563772106b30a))
* **webui:** vendor species JBrowse config; pin zebrafish to a working release ([02e9870](https://github.com/alliance-genome/agr_pavi/commit/02e9870bbf23aacab42f6a6f77b476a7d538710d))
* **webui:** whitelist Alliance edge hosts for Server Actions ([c92dfe1](https://github.com/alliance-genome/agr_pavi/commit/c92dfe1f5fee2b74c16509cf81153856f6eff901))
* **webui:** xlsx test coverage + physical lineNumber for blank lines ([12524f8](https://github.com/alliance-genome/agr_pavi/commit/12524f8ded80b6d509aa2f4dd82e5aff02cb641b))
