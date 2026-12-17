# Changelog

## [1.11.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.10.0...lsp-v1.11.0) (2026-12-17)


### Features

* **typechecker:** narrow the typeswitch operand variable in matching case branches ([bd671ed](https://github.com/DrRataplan/xq-lsp/commit/bd671ed399f6e39fe1176c19f1a0855c214c338a))


### Bug Fixes

* **gha:** escape markdown in formatMarkdownSummary ([e3640ff](https://github.com/DrRataplan/xq-lsp/commit/e3640ff01fbbc04cdbda0deeebcc330997a23d86))

## [1.10.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.9.0...lsp-v1.10.0) (2026-11-24)


### Features

* add an action for linting ([#200](https://github.com/DrRataplan/xq-lsp/issues/200)) ([a7900dc](https://github.com/DrRataplan/xq-lsp/commit/a7900dc38cd5b88c492c74e3f68cb3b3fe6db3b7))
* aggregate diagnostics from imported modules ([#195](https://github.com/DrRataplan/xq-lsp/issues/195)) ([a5eca04](https://github.com/DrRataplan/xq-lsp/commit/a5eca0414c10b2aa3dd502c638bba4d193389c14))
* **hover:** show the inferred type when hovering a variable binding ([46a4214](https://github.com/DrRataplan/xq-lsp/commit/46a4214e3925b3d6cd25b54c60e1c7c29c592471))
* **typecheck:** infer fold-left/fold-right result types ([2e2e234](https://github.com/DrRataplan/xq-lsp/commit/2e2e234d0b1a5401fbbe4bce10478ac9a78013dc))
* **typecheck:** refine a declared function(*) return type from the function body ([ad8d756](https://github.com/DrRataplan/xq-lsp/commit/ad8d75637e4372db69415445af6d4c37311118ed))


### Bug Fixes

* **arity:** mark path expressions with specific filters as exactly-one ([b65679b](https://github.com/DrRataplan/xq-lsp/commit/b65679b0295d014dabed28c9839972fdc26776ed))
* **typecheck:** keep non-emptiness through concatenation with unknown operands ([05cdf4d](https://github.com/DrRataplan/xq-lsp/commit/05cdf4d4af0866da44897cb1bbd979f96f03309d))
* **typecheck:** narrow on count(), ignore error() branches, fix function return types ([b3af4f1](https://github.com/DrRataplan/xq-lsp/commit/b3af4f1973db53d67e25661345bd1646441aa60a))
* **typecheck:** narrow variables in and/or operands after exists/empty guards ([d8509d1](https://github.com/DrRataplan/xq-lsp/commit/d8509d18b4c9f62054dab9898efe06044b77e3fe))
* **typecheck:** treat positional predicates on a path step as at-most-one ([9a91b83](https://github.com/DrRataplan/xq-lsp/commit/9a91b83a0a3cbb2a42dd2dcfa48e87b900b71f84))
* **typecheck:** type a for variable over an unknown source as exactly one item ([9f415ee](https://github.com/DrRataplan/xq-lsp/commit/9f415eee29543a8b6bb23845f37b6c7092eed69c))

## [1.9.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.8.2...lsp-v1.9.0) (2026-11-12)


### Features

* add 'xq-lsp lint' CLI for standalone linting ([#190](https://github.com/DrRataplan/xq-lsp/issues/190)) ([1e49b0f](https://github.com/DrRataplan/xq-lsp/commit/1e49b0f0a76681d81e9e4f97164472485fcb6a64))
* add semantic tokens support ([2fa8278](https://github.com/DrRataplan/xq-lsp/commit/2fa827832e6ee89fcbf0480527b34a6863243d46)), closes [#120](https://github.com/DrRataplan/xq-lsp/issues/120)
* **diagnostics:** opt-in strict cardinality checking ([#188](https://github.com/DrRataplan/xq-lsp/issues/188)) ([f5570ee](https://github.com/DrRataplan/xq-lsp/commit/f5570ee7c2c8a201514c27e1ed325ee518050afb))
* **diagnostics:** report XQST0048 for declarations outside the module namespace ([#194](https://github.com/DrRataplan/xq-lsp/issues/194)) ([984d2c6](https://github.com/DrRataplan/xq-lsp/commit/984d2c68c3514fe7f5145156b99f6716b5686063))
* extend type inference with operator rules, built-ins and narrowing ([5c6d9b7](https://github.com/DrRataplan/xq-lsp/commit/5c6d9b77353cbbb6800399aa5c5c21cd91c45201))
* hint on redundant xmlns declarations with quick fix ([#183](https://github.com/DrRataplan/xq-lsp/issues/183)) ([226e39a](https://github.com/DrRataplan/xq-lsp/commit/226e39aa32dadaef96f6bfc2295458e9821481b9)), closes [#182](https://github.com/DrRataplan/xq-lsp/issues/182)
* **hover:** show variable types in hover tooltips ([#187](https://github.com/DrRataplan/xq-lsp/issues/187)) ([db813ea](https://github.com/DrRataplan/xq-lsp/commit/db813ea8b2ebf6aedd200b630630a488897c6ddb))
* infer types through if/else, sequences, FLWOR and more for inlay hints ([a77ccaf](https://github.com/DrRataplan/xq-lsp/commit/a77ccaf0b634e28ebf664ae9d7a543b59f93e180))
* report duplicate prolog declarations (XQST0032/33/38/39/65-69/111/114) ([ae4832b](https://github.com/DrRataplan/xq-lsp/commit/ae4832b94460dcca2b2e3caf3f0fbf68f7c1907d))
* report serialization option misuse (XQST0108/0109/0110) ([549ee7b](https://github.com/DrRataplan/xq-lsp/commit/549ee7b7bcdae38584aa40b69a1e9644b5fcf0f9))
* report unsupported xquery version (XQST0031) ([e3e099b](https://github.com/DrRataplan/xq-lsp/commit/e3e099b3994e2cbca20b46823504b2c287670b31))
* report XPTY0004 for string/boolean arithmetic operands ([03220ca](https://github.com/DrRataplan/xq-lsp/commit/03220caff5f443fc05d08b227493f821210ac656))
* support LSP 3.17 pull diagnostics (textDocument/diagnostic) ([87fb7d3](https://github.com/DrRataplan/xq-lsp/commit/87fb7d3d0f661ee5e149f2c95a26f6ccd7a7e3c0))
* sync eXist-db runtime with a live eXist 7 instance ([#181](https://github.com/DrRataplan/xq-lsp/issues/181)) ([db84a79](https://github.com/DrRataplan/xq-lsp/commit/db84a79309be4b3fa7e29489840369ea1be36c16))
* use the types of imported and predeclared variables ([1f64aae](https://github.com/DrRataplan/xq-lsp/commit/1f64aaeca9195d8a0998e2836425e1315750f4e4))


### Bug Fixes

* **fonto:** declare 13 missing fonto:* runtime functions ([161a0c9](https://github.com/DrRataplan/xq-lsp/commit/161a0c9994015f906787fa550f01547c7fc34788)), closes [#157](https://github.com/DrRataplan/xq-lsp/issues/157)
* make attributes cardinality `?` if a nametest is given ([#189](https://github.com/DrRataplan/xq-lsp/issues/189)) ([936e804](https://github.com/DrRataplan/xq-lsp/commit/936e804b06f031a8e78251676cac9c618167d590))
* report XPST0017 for calls into closed-world namespaces ([023e373](https://github.com/DrRataplan/xq-lsp/commit/023e37306c48feaecf66c537e5f0488e9f4c057b))
* resolve functions from sibling module files sharing a target namespace ([b8042b2](https://github.com/DrRataplan/xq-lsp/commit/b8042b2167ee5f0831bbb04f1e6e1ecaf90072aa)), closes [#158](https://github.com/DrRataplan/xq-lsp/issues/158)
* skip XPST0008 for variables from unresolved imports and warn at the import ([#180](https://github.com/DrRataplan/xq-lsp/issues/180)) ([0444220](https://github.com/DrRataplan/xq-lsp/commit/04442208d32979b104a9e0193075c2239de7eaa4))
* treat literal xs:QName/cast/namespace-uri-for-prefix prefixes as namespace uses ([#173](https://github.com/DrRataplan/xq-lsp/issues/173)) ([bf20a58](https://github.com/DrRataplan/xq-lsp/commit/bf20a58f5dfb5324e40d46c67d7a19fcf36143b1))
* use declared or host-supplied context item for global variable initializers ([#170](https://github.com/DrRataplan/xq-lsp/issues/170)) ([e0f731d](https://github.com/DrRataplan/xq-lsp/commit/e0f731da7326349e21b74d90cf6a0e49775045df))

## [1.8.2](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.8.1...lsp-v1.8.2) (2026-09-01)


### Bug Fixes

* recover eXist-db functions the generator silently dropped ([6e76557](https://github.com/DrRataplan/xq-lsp/commit/6e765574bb484fa650ab83cf33ee301686b92604))
* use an explicit textEdit for auto-declare-namespace completions ([b319917](https://github.com/DrRataplan/xq-lsp/commit/b3199170a138bc2281cff86bbd4368b0d1c5b9f7))

## [1.8.1](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.8.0...lsp-v1.8.1) (2026-07-29)


### Bug Fixes

* stop retaining full ASTs for every glob-matched file to prevent OOM ([b44460f](https://github.com/DrRataplan/xq-lsp/commit/b44460f1de449b48903ebddff4f56b7524b99234))

## [1.8.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.7.0...lsp-v1.8.0) (2026-07-28)


### Features

* add AST debug panel to demo and standalone dump-ast script ([dd42db4](https://github.com/DrRataplan/xq-lsp/commit/dd42db4866af25cd25732c3464089447e6a537ce))
* add call hierarchy support ([27cbe5d](https://github.com/DrRataplan/xq-lsp/commit/27cbe5d8c01e376f6e6dba3bc8903913ef4e0181))
* add code lens for reference counts ([b69300a](https://github.com/DrRataplan/xq-lsp/commit/b69300a3c036198d05eb24dacd7ecf000eed1d6e))
* add document links for module imports ([154bb04](https://github.com/DrRataplan/xq-lsp/commit/154bb0448758d49b26839ecff882381a4adaeb20)), closes [#118](https://github.com/DrRataplan/xq-lsp/issues/118)
* add inlay hints for parameter names and inferred types ([ee90295](https://github.com/DrRataplan/xq-lsp/commit/ee9029594df7a4faef6af7e34291aa77ae1a50a7))
* add refactor code actions ([34a9315](https://github.com/DrRataplan/xq-lsp/commit/34a93155f953f11d40579b38454b7614cba8e92c)), closes [#121](https://github.com/DrRataplan/xq-lsp/issues/121)
* add workspace symbol search ([fdeb48e](https://github.com/DrRataplan/xq-lsp/commit/fdeb48e2ab56478480847c8b3bb7b4dd7da09008))
* predeclare eXist-db install-script variables and surface variable doc comments ([67a8075](https://github.com/DrRataplan/xq-lsp/commit/67a807500cb723c0e8d6e8b229b06ccaf3e0fa04))
* show inlay hints in the demo playground ([169814d](https://github.com/DrRataplan/xq-lsp/commit/169814da37a47d141062946c255fd1ecb46a008f))


### Bug Fixes

* add hint diagnostic for whitespace inside Q{uri} literals ([5f8d5d6](https://github.com/DrRataplan/xq-lsp/commit/5f8d5d6b4a517cf997b73a8c39d6d22621cfcf82))
* **ci:** pack xq-lsp before installing vscode extension deps ([527d824](https://github.com/DrRataplan/xq-lsp/commit/527d82486a26ea7742ad74d58c0ab18330a61405))
* **ci:** stop validating packed xq-lsp tarball against stale lockfile ([2369252](https://github.com/DrRataplan/xq-lsp/commit/23692529a2cf9d759665dee80c6e9c7aa1ac0968))
* correct qt4tests exclusion typo in .npmignore ([20080f1](https://github.com/DrRataplan/xq-lsp/commit/20080f1c242640bc9184a30949fe949b016398a4))
* declare vscode-languageserver-textdocument as a demo dependency ([013b04f](https://github.com/DrRataplan/xq-lsp/commit/013b04f9fd4da712bf56cb4afe731eed0f4b26f4))
* don't hover function signatures on lookalike element/attribute names ([1d87635](https://github.com/DrRataplan/xq-lsp/commit/1d87635e6c98b1bb1eb3af5e49b0ec6ae175e128))
* exclude version-exclusive spec dependencies from QT4 3.1 filter ([ad9bbe5](https://github.com/DrRataplan/xq-lsp/commit/ad9bbe5290ccb16f055da9df454d471f9ed5bec2))
* exclude XP-only spec dependencies from QT4 3.1 filter ([e5514b1](https://github.com/DrRataplan/xq-lsp/commit/e5514b1f6019ee694b7bb0fa6603a853e46cb55c))
* honor lib config for runtime function diagnostics in the playground demo ([cc29fd2](https://github.com/DrRataplan/xq-lsp/commit/cc29fd2f6edaccc655f9332e41db3ba9e3ab018a))
* infer arithmetic types and stop misinferring literal path exprs as nodes ([825a9ab](https://github.com/DrRataplan/xq-lsp/commit/825a9ab1b004c262c4d7cb0f585df67bc441b6f6))
* infer inlay hint types for for-bindings over range/typed sequences ([1a6d202](https://github.com/DrRataplan/xq-lsp/commit/1a6d202349e7d79372d79d5dd199e636de8926dc))
* predeclare xsi namespace prefix unconditionally ([ac6f47d](https://github.com/DrRataplan/xq-lsp/commit/ac6f47d59176cde7c2e0649cb4854d02c71811a4))
* resolve vscode-languageserver from src/inlay-hints.ts in the demo build ([db43ee1](https://github.com/DrRataplan/xq-lsp/commit/db43ee184a7005fb76e93a87dfcf6dd716acef33))
* resolve XPST0008 false positives from typeswitch scoping and EQName whitespace ([df0f89c](https://github.com/DrRataplan/xq-lsp/commit/df0f89c45fbe6ee2330e9311dc639f59bd4370a9))

## [1.7.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.6.0...lsp-v1.7.0) (2026-07-15)


### Features

* add document highlight support (textDocument/documentHighlight) ([6d90ad7](https://github.com/DrRataplan/xq-lsp/commit/6d90ad7b63e50b10b68705e819320035318a56da))
* add find-references support via cross-file glob scan ([f0b0085](https://github.com/DrRataplan/xq-lsp/commit/f0b00852265c68ec95b96d86781eef41cb9dd940))
* add rename support (textDocument/rename, prepareRename) ([d0cb55d](https://github.com/DrRataplan/xq-lsp/commit/d0cb55dbcba1d5b8520f7a2080818cdc420e06e6))
* add XQST0034 diagnostic for double-declared functions ([6d44620](https://github.com/DrRataplan/xq-lsp/commit/6d44620e5b41e7de2c0a548086abec0b45ae22ff))
* add XQST0059 diagnostic for module import namespace mismatches ([d8111fc](https://github.com/DrRataplan/xq-lsp/commit/d8111fcbf034d23306a53cfe28bd7c3dd43ce3a7))
* auto-import and auto-declare-namespace via completion additionalTextEdits ([e1a9a93](https://github.com/DrRataplan/xq-lsp/commit/e1a9a935dea941bf35a3dc580ee77f7e88dd22c1))


### Bug Fixes

* don't blanket-skip XQUpdate-tagged QT4 tests ([f2e45f1](https://github.com/DrRataplan/xq-lsp/commit/f2e45f18022873cb3bb5105eb727b484bedfd518))
* don't count literal fn:error() code calls as expected static errors ([0bead1b](https://github.com/DrRataplan/xq-lsp/commit/0bead1b8044c52daa2d7f2a11a24f8512d6ee2a9))
* fall back to glob-resolved namespace when import location hint fails ([6ce03db](https://github.com/DrRataplan/xq-lsp/commit/6ce03db6d9c5deb1fa501617c29b6005f2540102))
* go-to-definition for function params and imported variables ([415cfdd](https://github.com/DrRataplan/xq-lsp/commit/415cfdd4717b71af66041a7727641f18d091175d))
* go-to-definition for inline function params and dashed variable names ([a4e7279](https://github.com/DrRataplan/xq-lsp/commit/a4e7279d4b27357bb27e7b67f2ed0551650ef66e))
* handle InlineFunctionExpr scope in variable and unused-variable walkers ([de19b18](https://github.com/DrRataplan/xq-lsp/commit/de19b186fd367dc1450de1554205e8c07d0e40fd))
* insert auto-import after last existing import, skip multi-line docblocks ([12227a9](https://github.com/DrRataplan/xq-lsp/commit/12227a916dcdafeb2ba5ddef21e82b4e2f6acbca))
* load external &lt;test file&gt; queries and skip unsupported QT4 features ([4cbdc58](https://github.com/DrRataplan/xq-lsp/commit/4cbdc589b9af65f9043e3c0de6b5ffe950f3c7fe))
* make computeRelativePath browser-safe and build the demo in CI ([033a057](https://github.com/DrRataplan/xq-lsp/commit/033a057849cbc492f8e243cf8f4e908200673033))
* model QT4 environment-bound variables to cut XPST0008 false positives ([5dcb404](https://github.com/DrRataplan/xq-lsp/commit/5dcb4040bd79c0b7dc8edac5086b2289b1582b9e))
* rewrite imported variable prefix to the importing module's prefix in completions ([f7c5ccc](https://github.com/DrRataplan/xq-lsp/commit/f7c5ccc337af75bae0c2d881210ba3373c90bb71))
* scope inline function params, window vars, and copy bindings for XPST0008 ([7391a94](https://github.com/DrRataplan/xq-lsp/commit/7391a94c2607a028b6636ad6fcdadb29ba1356e5))

## [1.6.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.5.0...lsp-v1.6.0) (2026-07-09)


### Features

* add diagnostics for unused imports and namespace declarations ([0ded7ba](https://github.com/DrRataplan/xq-lsp/commit/0ded7ba26b98bc308ca59cf7061f8ade197a4d13))
* **claude-code:** add xq-lsp plugin for Claude Code ([aa96a4d](https://github.com/DrRataplan/xq-lsp/commit/aa96a4d5fdd9192e33be862608674d71e020017f))
* **vscode:** add XQuery 4.0 syntax highlighting grammar ([f2ee489](https://github.com/DrRataplan/xq-lsp/commit/f2ee489ff1ec3ab67f9142d6c039c559d28d5e67))


### Bug Fixes

* add the $exist:* variables to the exist runtime ([4798582](https://github.com/DrRataplan/xq-lsp/commit/4798582c28f036c959432dbcca56edc81f7cca93))
* copy runtime files to dist and inline existdb predeclared namespaces ([e98b6d6](https://github.com/DrRataplan/xq-lsp/commit/e98b6d672ba504bba5dda30980b7a58cbdfcf847))
* **vscode:** recognize .xquery file extension ([7afc049](https://github.com/DrRataplan/xq-lsp/commit/7afc04913c1b02419c1965c489c32d09df1834b6))

## [1.5.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.4.1...lsp-v1.5.0) (2026-06-18)


### Features

* **completion:** add function param completions with proper scope isolation ([dab41a3](https://github.com/DrRataplan/xq-lsp/commit/dab41a349ae1d387f1b32b530e476b1d30da8f07))
* **diagnostics:** report undeclared variable references as XPST0008 ([6ff1fa9](https://github.com/DrRataplan/xq-lsp/commit/6ff1fa9d5a9ecfb4d440119f3efa9e3f96204e05))
* eXist-db pre-declared namespaces suppress false XQST0081 diagnostics ([cd94650](https://github.com/DrRataplan/xq-lsp/commit/cd94650db968d727717de62e6a60411481a7fb16))


### Bug Fixes

* inject W3C predeclared namespaces in qt4-worker ([4c93ad6](https://github.com/DrRataplan/xq-lsp/commit/4c93ad677db0eb266e04f080ee1a1ad986dfc03a))
* **variable-diagnostics:** add explicit type annotation to fix TS build ([5867d7e](https://github.com/DrRataplan/xq-lsp/commit/5867d7ea549026cda98559b8d980f3bdf561f32f))
* **vscode:** make extension work by shimming import.meta.url ([fca848a](https://github.com/DrRataplan/xq-lsp/commit/fca848af51ee17a0dba8e7b95f4767c4d1ce974f))

## [1.4.1](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.4.0...lsp-v1.4.1) (2026-06-10)


### Bug Fixes

* change the bin to the dist version ([e77944d](https://github.com/DrRataplan/xq-lsp/commit/e77944de7da857ac6ca9d3148b4a41abec175de4))
* do not package testing snapshots to npm ([9638734](https://github.com/DrRataplan/xq-lsp/commit/963873401f3e4d74a9338c387bcfc3c3564f4f0d))
* union multiple imports of modules ([1d77b65](https://github.com/DrRataplan/xq-lsp/commit/1d77b65b48933abfe20c6f0e9abd113c318f16b4))

## [1.4.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.3.0...lsp-v1.4.0) (2026-05-28)


### Features

* **vscode:** bundle extension with esbuild, add smoke tests, fix release pipeline ([463e25d](https://github.com/DrRataplan/xq-lsp/commit/463e25d4289d092fb19ff7d6dd2b9bb10ba5a1fc))

## [1.3.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.2.0...lsp-v1.3.0) (2026-05-28)


### Features

* **vscode:** publish to Open VSX Registry for Cursor support ([2928578](https://github.com/DrRataplan/xq-lsp/commit/292857837fea055faff9e50bb074e12f2526bcf1))

## [1.2.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.1.0...lsp-v1.2.0) (2026-05-27)


### Features

* add eXist-db function library with 30 namespaces ([6c58fb6](https://github.com/DrRataplan/xq-lsp/commit/6c58fb6f550f6a7f419d77c0e8b5d8a286840a6e))
* add XPDY0002 context-item diagnostic to playground linter ([b0384ac](https://github.com/DrRataplan/xq-lsp/commit/b0384ac287e99a7b22d59999f947e6bbb84798a2))
* config-defined prefix map and namespace prefix discovery ([#29](https://github.com/DrRataplan/xq-lsp/issues/29)) ([9f985cd](https://github.com/DrRataplan/xq-lsp/commit/9f985cd1065f92ea5956fa487208ded04f4a6328))
* detect XPDY0002 no-context-item errors in function and variable declarations ([f1a26d7](https://github.com/DrRataplan/xq-lsp/commit/f1a26d712506b9c62f5ff3e5e3ac4b680c6f6f07))
* functioncall diagnostics (XPST0017 for undeclared and wrong-arity calls) ([4089454](https://github.com/DrRataplan/xq-lsp/commit/4089454b8264e4e89f578d80c36911a979544cec))
* generate eXist-db function library from Java sources ([01d804f](https://github.com/DrRataplan/xq-lsp/commit/01d804fb4969122a6ba62f9d5ecb6f5228554e27))
* run functioncall diagnostics in the playground ([b38b7af](https://github.com/DrRataplan/xq-lsp/commit/b38b7af85796a2da711ea2ffab9b791b7f098783))
* warn about unused %private functions and variables ([dcd8586](https://github.com/DrRataplan/xq-lsp/commit/dcd8586dbbd229d3d82af979ce18a2dd603cacc3))


### Bug Fixes

* add fn:serialize to builtins to eliminate XPST0017 false positives ([5fd0efd](https://github.com/DrRataplan/xq-lsp/commit/5fd0efd577936449539fc0594a25373aa3afbbb2))
* add missing XQ3.0/3.1 built-in fn declarations to eliminate false-positive XPST0017 diagnostics ([5ca5086](https://github.com/DrRataplan/xq-lsp/commit/5ca5086758f1904fe5a50f5f337679ec58a53a0e))
* allow xs:anyURI to promote to xs:string in function calls ([b39f429](https://github.com/DrRataplan/xq-lsp/commit/b39f42936299369b69aa6e86abbc3ba98f5af6c5))
* check xs: constructors, NamedFunctionRef, and arrow arity for XPST0017 ([d2f070d](https://github.com/DrRataplan/xq-lsp/commit/d2f070d3794dc4039912f3a32e1c3b7eb543eb1a))
* collect inline xmlns: namespace declarations from element constructors ([08514ac](https://github.com/DrRataplan/xq-lsp/commit/08514acfffe0a473e4d0f4f30a791a5aecc9a83b))
* collect inline xmlns: namespace declarations from element constructors ([a662da3](https://github.com/DrRataplan/xq-lsp/commit/a662da32a1c5c4e76a93abd1b34c4ee07986717d))
* don't flag node→atomic as XPTY0004 in function call args (atomization applies) ([ce7af5c](https://github.com/DrRataplan/xq-lsp/commit/ce7af5c453e80deafa4f9e091258dca8c7d2e639))
* eliminate XQST0081 false positives from QT4 environment namespaces ([8e96f92](https://github.com/DrRataplan/xq-lsp/commit/8e96f9219488a15d213ae27a696b41b76e52915c))
* hover now resolves function overload by arity ([#25](https://github.com/DrRataplan/xq-lsp/issues/25)) ([5b82368](https://github.com/DrRataplan/xq-lsp/commit/5b82368503bfaba0b83a649519c9543743d3f0f8))
* infer UNKNOWN for partial function applications in type checker ([8b3f543](https://github.com/DrRataplan/xq-lsp/commit/8b3f543194f1c6ad22aabc56ea444d54a8b05095))
* reduce XPTY0004 false positives in type checker ([f1f7b9e](https://github.com/DrRataplan/xq-lsp/commit/f1f7b9e461e54d64cee9f63c150e31c3c71f150e))
* scope-aware type checking for function params and bindings ([#24](https://github.com/DrRataplan/xq-lsp/issues/24)) ([6bfd4e6](https://github.com/DrRataplan/xq-lsp/commit/6bfd4e6ec6c2e2a6e537a93e658e9ade2086c89a))
* suppress atomic-to-atomic XPTY0004 checks (implicit conversions) ([f7f8ff3](https://github.com/DrRataplan/xq-lsp/commit/f7f8ff32f24057059c463c2a93a30c6028283549))

## [1.1.0](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.0.1...lsp-v1.1.0) (2026-05-20)


### Features

* add Fonto runtime definitions ([#5](https://github.com/DrRataplan/xq-lsp/issues/5)) ([e0af427](https://github.com/DrRataplan/xq-lsp/commit/e0af427641e4cb64374d7befcaa13c19c33dba6f))
* add hover tooltips and config panel to playground ([#18](https://github.com/DrRataplan/xq-lsp/issues/18)) ([d9210ab](https://github.com/DrRataplan/xq-lsp/commit/d9210ab851578994167b53e17755124c1e5c7bbc))
* diagnose undeclared namespace prefixes and offer auto-import code actions ([#12](https://github.com/DrRataplan/xq-lsp/issues/12)) ([0439bbe](https://github.com/DrRataplan/xq-lsp/commit/0439bbe065eaca6aab63c7d178190602f27ae456))
* type-check call-site arguments and unify symbol identity as QName ([#10](https://github.com/DrRataplan/xq-lsp/issues/10)) ([50d9fa1](https://github.com/DrRataplan/xq-lsp/commit/50d9fa15a929c14de0a3f843b7afed469ce5948b))


### Bug Fixes

* allow numeric type promotion for xs:double and xs:float params ([#17](https://github.com/DrRataplan/xq-lsp/issues/17)) ([33a129c](https://github.com/DrRataplan/xq-lsp/commit/33a129cd7d8d51b559afb05256069be2c8d98c2a))

## [1.0.1](https://github.com/DrRataplan/xq-lsp/compare/lsp-v1.0.0...lsp-v1.0.1) (2026-05-19)

### Bug Fixes

- **publish:** make the extension publishable ([31bd687](https://github.com/DrRataplan/xq-lsp/commit/31bd687f33f454b7151d9136f4623259e9eabb1d))
- **vscode:** add README explaining inner workings ([c278b6c](https://github.com/DrRataplan/xq-lsp/commit/c278b6c7fa16e217c6f19d563dfaa87502f1ed7b))
