# Changelog

## [0.9.0](https://github.com/tjbaker/footlight/compare/footlight-v0.8.1...footlight-v0.9.0) (2026-12-24)


### Features

* **app:** make the Settings controls keyboard-operable ([#349](https://github.com/tjbaker/footlight/issues/349)) ([b8340ed](https://github.com/tjbaker/footlight/commit/b8340eda7b0ce10658d808739fbe8d37703c1290))
* **app:** one shared accessible modal helper for all five dialogs ([#344](https://github.com/tjbaker/footlight/issues/344)) ([14d0b7d](https://github.com/tjbaker/footlight/commit/14d0b7db0b3c0e7a952b493b1285b648add2f000))


### Bug Fixes

* **app:** compute crop offset and window against the rendered content region ([#357](https://github.com/tjbaker/footlight/issues/357)) ([b88a2fa](https://github.com/tjbaker/footlight/commit/b88a2fa3abf600c1ec3046b6169e6eef03b90e77))
* **app:** delegate double-click crop reset to computeCrop ([#326](https://github.com/tjbaker/footlight/issues/326)) ([07020f2](https://github.com/tjbaker/footlight/commit/07020f21673f00be08f3f1e68bafd01e07b799c6))
* **app:** drop stale async responses in the editor and Settings key test ([#342](https://github.com/tjbaker/footlight/issues/342)) ([f6378db](https://github.com/tjbaker/footlight/commit/f6378db15bfae87e68f980f24174269ebe5ba31e))
* **app:** frontend robustness polish ([#343](https://github.com/tjbaker/footlight/issues/343)) ([c80b408](https://github.com/tjbaker/footlight/commit/c80b40854916a7c8f5eade56103f7abd6735c326))
* **app:** give each native temp file a unique, auto-deleted path ([#293](https://github.com/tjbaker/footlight/issues/293)) ([1c01ee6](https://github.com/tjbaker/footlight/commit/1c01ee6403c8ed2747c35783030edc40e4831e42))
* **app:** keep global hotkeys out of selects, buttons and open modals ([#288](https://github.com/tjbaker/footlight/issues/288)) ([c20058f](https://github.com/tjbaker/footlight/commit/c20058ff9d575c0c1347ea51501577361e8ec6e9))
* **app:** keep the current source when a history entry's source fails to load ([#287](https://github.com/tjbaker/footlight/issues/287)) ([1a2cf4f](https://github.com/tjbaker/footlight/commit/1a2cf4f42094af31483c02f54910e92212acdc37))
* **app:** one modal at a time, focus after history deletes, distinct Settings nav name ([#359](https://github.com/tjbaker/footlight/issues/359)) ([c6f7f82](https://github.com/tjbaker/footlight/commit/c6f7f82ac38b91eeca08502298b07a609d7ada32))
* **app:** restrict the dev server to loopback and same-machine origins ([#282](https://github.com/tjbaker/footlight/issues/282)) ([9fb62bb](https://github.com/tjbaker/footlight/commit/9fb62bb81eb505fe12707d4770adefc2308c402d))
* **app:** stop blocking on ffmpeg and kill abandoned subprocesses ([#331](https://github.com/tjbaker/footlight/issues/331)) ([52cc938](https://github.com/tjbaker/footlight/commit/52cc93883ac50fec8ad83ef5d7c3b9cbf029cc36))
* **app:** translate the Activity window and remaining hard-coded strings ([#301](https://github.com/tjbaker/footlight/issues/301)) ([5c744a5](https://github.com/tjbaker/footlight/commit/5c744a5aad1006040eec43b1ba8b18e26cd32be6))
* **captions:** sanitize the ASS Fontname so a comma or newline can't corrupt the Style line ([#325](https://github.com/tjbaker/footlight/issues/325)) ([ec6cb0b](https://github.com/tjbaker/footlight/commit/ec6cb0b4659cbea022091ea51570463ad702636c))
* **cli:** skip a malformed JSON clip instead of aborting the batch ([#290](https://github.com/tjbaker/footlight/issues/290)) ([a2918d4](https://github.com/tjbaker/footlight/commit/a2918d4b31fcfcc9662f10f50be8abebb2dc9121))
* **cli:** validate --audio-bitrate and keep out_name inside the outdir ([#327](https://github.com/tjbaker/footlight/issues/327)) ([f46801c](https://github.com/tjbaker/footlight/commit/f46801c8ac554edecc9920739dd12884049d24a8))
* **engine:** accept BOM-prefixed and spaced CSV headers; fail fast on missing columns ([#286](https://github.com/tjbaker/footlight/issues/286)) ([846df30](https://github.com/tjbaker/footlight/commit/846df30726c9d08c66408a4eff44aceb2a445c81))
* **engine:** decode subprocess output as streaming UTF-8 ([#324](https://github.com/tjbaker/footlight/issues/324)) ([8a861a5](https://github.com/tjbaker/footlight/commit/8a861a5394f1b30daa18147dfb5c2bd1b6101788))
* **engine:** escape caption and fontsdir paths for both filtergraph levels ([#284](https://github.com/tjbaker/footlight/issues/284)) ([6188880](https://github.com/tjbaker/footlight/commit/61888803413343964ff27a499e197913654e36ea))
* **engine:** reject malformed timestamps in parseTimestamp and its Rust mirror ([#292](https://github.com/tjbaker/footlight/issues/292)) ([c4d695b](https://github.com/tjbaker/footlight/commit/c4d695b23f873bd0d7ec25961ed2152d6b0a59e2))
* **engine:** reject non-decimal-integer crop offsets and pin the Rust crop mirrors ([#330](https://github.com/tjbaker/footlight/issues/330)) ([53b9e1a](https://github.com/tjbaker/footlight/commit/53b9e1ac86922161ae6fccd80617ae2104bbd9ca))
* **engine:** treat an ffmpeg killed by a signal as a failure ([#283](https://github.com/tjbaker/footlight/issues/283)) ([b172f1b](https://github.com/tjbaker/footlight/commit/b172f1b20c43016b50d3b73312980f167745fcf1))
* **tauri:** map read-only, full-disk and not-a-folder errors like the dev server ([#341](https://github.com/tjbaker/footlight/issues/341)) ([62a9b2f](https://github.com/tjbaker/footlight/commit/62a9b2f42d56b89aeb1e9e299311d8dafdf18a26))
* **tauri:** recover from a corrupt history/session file; write atomically ([#328](https://github.com/tjbaker/footlight/issues/328)) ([0742e96](https://github.com/tjbaker/footlight/commit/0742e966a3ed5d7bfcab28dd941d4cbde326c9d9))
* **track:** enforce the planSampleTimes sample-count cap ([#323](https://github.com/tjbaker/footlight/issues/323)) ([9d9551a](https://github.com/tjbaker/footlight/commit/9d9551a286f8df21a322d4e1958abb1903f666a5))


### Performance

* stream the loudness pass instead of buffering full PCM ([#333](https://github.com/tjbaker/footlight/issues/333)) ([6afff40](https://github.com/tjbaker/footlight/commit/6afff40ae6ba376a5609d2516d81dadbaab22805))


### Refactors

* **app:** define each Settings icon once in icons.ts ([#354](https://github.com/tjbaker/footlight/issues/354)) ([8d162df](https://github.com/tjbaker/footlight/commit/8d162dfa4f4929fd3dbffe08000cf023417bee44))
* **app:** delegate frontend crop/rounding/DOM helpers to their single source ([#300](https://github.com/tjbaker/footlight/issues/300)) ([59dc154](https://github.com/tjbaker/footlight/commit/59dc154acdde6d27c9d86cf9410d82df6bfcf7af))
* **app:** split settings.ts into a modal shell plus one module per panel ([#345](https://github.com/tjbaker/footlight/issues/345)) ([a211be5](https://github.com/tjbaker/footlight/commit/a211be505ef263671508003f5cb2e98733be1e4d))
* build render CLI flags in one pure helper ([#329](https://github.com/tjbaker/footlight/issues/329)) ([3d06e42](https://github.com/tjbaker/footlight/commit/3d06e42bd607caeb9a46498dbc1f781f9b37ca47))
* **engine:** delegate restated crop-width/clamp math to computeCrop ([#298](https://github.com/tjbaker/footlight/issues/298)) ([2bd8929](https://github.com/tjbaker/footlight/commit/2bd8929a9485a25ca7ade29eeb2f90cedbc7807f))
* **engine:** move the ffmpeg/ffprobe command builders and parsers to commands.ts ([#352](https://github.com/tjbaker/footlight/issues/352)) ([601957a](https://github.com/tjbaker/footlight/commit/601957a827d5b70db5b0fb794ffc19ad5951d76c))
* **engine:** move the loudness, swell and onset analysis to audio.ts ([#353](https://github.com/tjbaker/footlight/issues/353)) ([183a58d](https://github.com/tjbaker/footlight/commit/183a58de1b85f0ead57c5fecf6e25585284163ec))
* **tauri:** move history/session/secrets and fonts out of main.rs ([#334](https://github.com/tjbaker/footlight/issues/334)) ([1d58919](https://github.com/tjbaker/footlight/commit/1d58919718ea6d28636786375067ce9b481cacc5))
* **tauri:** move render/track and the menu, windows and quit wiring out of main.rs ([#336](https://github.com/tjbaker/footlight/issues/336)) ([302df4c](https://github.com/tjbaker/footlight/commit/302df4c3d18bdaa1cbe0bf339711adb6645543bf))
* **tauri:** move store file I/O off the async runtime ([#356](https://github.com/tjbaker/footlight/issues/356)) ([52c30f8](https://github.com/tjbaker/footlight/commit/52c30f85d3f51e51f3a54ae1fb5602d391597161))
* **tauri:** move the media commands and crop mirrors out of main.rs ([#335](https://github.com/tjbaker/footlight/issues/335)) ([08fa4f7](https://github.com/tjbaker/footlight/commit/08fa4f709c12e7ce71036d430346a0ac59ccdb22))


### Documentation

* add SECURITY.md with private vulnerability reporting policy ([#280](https://github.com/tjbaker/footlight/issues/280)) ([1cd80ae](https://github.com/tjbaker/footlight/commit/1cd80ae83ffbb9c664a6517f987ad4b5d90998a2))
* fix stale CLAUDE.md example and src-tauri README ([#296](https://github.com/tjbaker/footlight/issues/296)) ([d867571](https://github.com/tjbaker/footlight/commit/d867571630488df7da403e12752f0489aa4a3aee))
* update stale main.rs pointers after the Tauri module split ([#358](https://github.com/tjbaker/footlight/issues/358)) ([d118d69](https://github.com/tjbaker/footlight/commit/d118d6963c626311b80a44c0261df091b8737299))


### Build System

* clean npm tarball with prepack build, NOTICE, and no sourcemaps ([#297](https://github.com/tjbaker/footlight/issues/297)) ([a0b60f2](https://github.com/tjbaker/footlight/commit/a0b60f28e44eec69487a854cd8109fbc5b073bfb))

## [0.8.1](https://github.com/tjbaker/footlight/compare/footlight-v0.8.0...footlight-v0.8.1) (2026-06-13)


### Bug Fixes

* **app:** de-dupe the inspector Load button's click wiring ([#202](https://github.com/tjbaker/footlight/issues/202)) ([00c160d](https://github.com/tjbaker/footlight/commit/00c160d17bf459eddbee7001751bb9bd11071428))
* **release:** sync Cargo.lock on the release PR; drop the broken updater ([#181](https://github.com/tjbaker/footlight/issues/181)) ([c14ff61](https://github.com/tjbaker/footlight/commit/c14ff613ad4eb5ab7bf8e41aa685eab7fbd70f5a))


### Refactors

* **app:** extract shared UI primitives and the first editor view ([#125](https://github.com/tjbaker/footlight/issues/125) Phase 4) ([#183](https://github.com/tjbaker/footlight/issues/183)) ([167e2ea](https://github.com/tjbaker/footlight/commit/167e2eafe246ef26e0f7955f0ee93695be9e8d05))
* **app:** extract the activity/output panel into a view ([#125](https://github.com/tjbaker/footlight/issues/125) Phase 4) ([#185](https://github.com/tjbaker/footlight/issues/185)) ([d3b8245](https://github.com/tjbaker/footlight/commit/d3b8245f326099d339708a322bd7823477404f27))
* **app:** extract the AI assistant dock into a view ([#125](https://github.com/tjbaker/footlight/issues/125) Phase 4) ([#186](https://github.com/tjbaker/footlight/issues/186)) ([bdb3c29](https://github.com/tjbaker/footlight/commit/bdb3c295b11243b9dfa262b9f7f99aabb493ab41))
* **app:** extract the filmstrip queue into a view ([#125](https://github.com/tjbaker/footlight/issues/125) Phase 4) ([#184](https://github.com/tjbaker/footlight/issues/184)) ([dc15fe3](https://github.com/tjbaker/footlight/commit/dc15fe3721810ebbc0304b9da656728d987a0812))
* **app:** extract the inspector column into a view ([#125](https://github.com/tjbaker/footlight/issues/125) Phase 4) ([#191](https://github.com/tjbaker/footlight/issues/191)) ([154e18c](https://github.com/tjbaker/footlight/commit/154e18cd87a330dde57e554f9c445b6d1392e46a))
* **app:** extract the loudness timeline into a view ([#125](https://github.com/tjbaker/footlight/issues/125) Phase 4) ([#188](https://github.com/tjbaker/footlight/issues/188)) ([9996a21](https://github.com/tjbaker/footlight/commit/9996a21ca83386abf57a1903873b638f84143573))
* **app:** extract the transport into its own module ([#125](https://github.com/tjbaker/footlight/issues/125) Phase 4) ([#190](https://github.com/tjbaker/footlight/issues/190)) ([abace8d](https://github.com/tjbaker/footlight/commit/abace8d454be81927898d06aaafa552e145297c1))
* **app:** extract the viewer stage into a view ([#125](https://github.com/tjbaker/footlight/issues/125) Phase 4) ([#189](https://github.com/tjbaker/footlight/issues/189)) ([a706d17](https://github.com/tjbaker/footlight/commit/a706d17767369a40d2d7d18a83e43dd6dc48a2ff))
* **app:** reduce editor.ts to a thin composition root ([#125](https://github.com/tjbaker/footlight/issues/125) Phase 4) ([#192](https://github.com/tjbaker/footlight/issues/192)) ([35e0285](https://github.com/tjbaker/footlight/commit/35e028511cb9a9a50adc948379ac739c7a22a846))


### Documentation

* **readme:** document the footlight track CLI command ([#206](https://github.com/tjbaker/footlight/issues/206)) ([fd182e4](https://github.com/tjbaker/footlight/commit/fd182e49869145879473de96e576def50705b3fd))

## [0.8.0](https://github.com/tjbaker/footlight/compare/footlight-v0.7.1...footlight-v0.8.0) (2026-06-10)


### Features

* **app:** export the current frame as a 9:16 cover image ([#169](https://github.com/tjbaker/footlight/issues/169)) ([d816778](https://github.com/tjbaker/footlight/commit/d8167789cffe669a2d61ecf1e513607218a95983))
* **app:** snap In/Out to detected audio onsets ([#168](https://github.com/tjbaker/footlight/issues/168)) ([1663d3f](https://github.com/tjbaker/footlight/commit/1663d3f2f8baf3d0ff9c01df021134c7832bd8c8))
* **captions:** honor newlines in hook/title as line breaks ([#156](https://github.com/tjbaker/footlight/issues/156)) ([2262ff7](https://github.com/tjbaker/footlight/commit/2262ff73c077702e041cc2634cafa19a346dd097))
* **engine:** animated punch-in via eased cropWindowPath ([#170](https://github.com/tjbaker/footlight/issues/170)) ([b716c2d](https://github.com/tjbaker/footlight/commit/b716c2dabcf701c1fc00373e8ae88066d9b2f698))
* **engine:** per-clip audio/video fades and a loop-seam check ([#167](https://github.com/tjbaker/footlight/issues/167)) ([57e9e4a](https://github.com/tjbaker/footlight/commit/57e9e4a1f7938b18f2d04e770a89f04afb69f988))


### Bug Fixes

* **app:** retire the stale render-prefs gap note ([#161](https://github.com/tjbaker/footlight/issues/161)) ([e2241b0](https://github.com/tjbaker/footlight/commit/e2241b082aabc751866dcc393ead9089329f24ed))
* **engine:** validate content_crop signs and fix fontsdir for root-level fonts ([#153](https://github.com/tjbaker/footlight/issues/153)) ([6e27b23](https://github.com/tjbaker/footlight/commit/6e27b23afe093f61ec5987204913254d718e3024))


### Refactors

* **app:** captions and queue clusters write through the EditorStore ([#179](https://github.com/tjbaker/footlight/issues/179)) ([d5a9a08](https://github.com/tjbaker/footlight/commit/d5a9a08a8e4f17b99984e1bdd5704d6ddbed1170))
* **app:** EditorStore keystone — observable writes for the clip window ([#177](https://github.com/tjbaker/footlight/issues/177)) ([a1980bb](https://github.com/tjbaker/footlight/commit/a1980bb8e13c32f568c8a5729c0846acd1202215))
* **app:** extract caption-preview layout, prefs, and formatting from editor.ts ([#125](https://github.com/tjbaker/footlight/issues/125) first pass) ([#160](https://github.com/tjbaker/footlight/issues/160)) ([a11ed51](https://github.com/tjbaker/footlight/commit/a11ed516ace74a96d403635922a9d309130f09df))
* **app:** extract commit transitions and chat-context assembly from editor.ts ([#162](https://github.com/tjbaker/footlight/issues/162)) ([60a1332](https://github.com/tjbaker/footlight/commit/60a133213ae7a52e52937955199b4545cd2a6ca0))
* **app:** framing cluster writes through the EditorStore ([#178](https://github.com/tjbaker/footlight/issues/178)) ([0560bfe](https://github.com/tjbaker/footlight/commit/0560bfee9db775ad3a3f0bc72d73976790445f9e))
* DRY pass — shared framing emission, test harness, crop-width rule ([#172](https://github.com/tjbaker/footlight/issues/172)) ([d6eb482](https://github.com/tjbaker/footlight/commit/d6eb4825a147b7dafe3fc77048e02a228f4afbcf))

## [0.7.1](https://github.com/tjbaker/footlight/compare/footlight-v0.7.0...footlight-v0.7.1) (2026-06-08)


### Refactors

* **app:** extract editor.ts pure helpers into editor-util and test them ([#124](https://github.com/tjbaker/footlight/issues/124)) ([72dc82b](https://github.com/tjbaker/footlight/commit/72dc82b687d61c5c7f18133b5c5ccf0c351c1813))
* **app:** extract EditorState + factory + selectors into editor-store ([#135](https://github.com/tjbaker/footlight/issues/135)) ([8b37bb1](https://github.com/tjbaker/footlight/commit/8b37bb1e21f2a1006fe77e548752bbf2c77b55cf))
* **app:** extract pure crop-interaction geometry into editor-crop ([#126](https://github.com/tjbaker/footlight/issues/126)) ([163b74e](https://github.com/tjbaker/footlight/commit/163b74ebae6c119b0b3983d6d154ba2dd7c8847e))
* **app:** extract pure crop-offset/region math into editor-offset (tested) ([#133](https://github.com/tjbaker/footlight/issues/133)) ([fa5aee6](https://github.com/tjbaker/footlight/commit/fa5aee62151f7d032b351dff0e098049f49009d4))
* **app:** extract pure settings cost/theme/budget helpers (tested) ([#134](https://github.com/tjbaker/footlight/issues/134)) ([d01a5c0](https://github.com/tjbaker/footlight/commit/d01a5c0ec69401f8e892ba0c5e5bd789aa6b271b))
* **app:** move commit transition math into the store (tested) ([#136](https://github.com/tjbaker/footlight/issues/136)) ([1cf77d2](https://github.com/tjbaker/footlight/commit/1cf77d2d9190d751f547d9c1e346b38c1e175028))


### Documentation

* **readme:** add the Codecov graph token to the coverage badges ([#130](https://github.com/tjbaker/footlight/issues/130)) ([8c7d1b9](https://github.com/tjbaker/footlight/commit/8c7d1b9f4b6aa79d1d8a179440ce854ad853b879))

## [0.7.0](https://github.com/tjbaker/footlight/compare/footlight-v0.6.0...footlight-v0.7.0) (2026-06-08)


### Features

* **assistant:** price the Gemini 3.5 models so the cost estimate shows ([#120](https://github.com/tjbaker/footlight/issues/120)) ([da3b363](https://github.com/tjbaker/footlight/commit/da3b363fcdd706d03f5cb044b05e28689cd210c6))


### Bug Fixes

* **app:** show the last frame instead of failing when seeking to the clip end ([#118](https://github.com/tjbaker/footlight/issues/118)) ([2f50b99](https://github.com/tjbaker/footlight/commit/2f50b99cb098fe3c2993e6eb905855c8ae68340f))
* **app:** stamp the saved theme before first paint to stop the dark flash ([#121](https://github.com/tjbaker/footlight/issues/121)) ([d95890a](https://github.com/tjbaker/footlight/commit/d95890a770e7698c8bbec2d36693860fb5a08fdb))


### Documentation

* **help:** add an 'AI assistant' guide section ([#122](https://github.com/tjbaker/footlight/issues/122)) ([ec47ef7](https://github.com/tjbaker/footlight/commit/ec47ef7c2338511a2ed156ff38ad4767a5d8fc6f))

## [0.6.0](https://github.com/tjbaker/footlight/compare/footlight-v0.5.0...footlight-v0.6.0) (2026-06-08)


### Features

* **assistant:** show per-turn token usage and estimated cost ([#115](https://github.com/tjbaker/footlight/issues/115)) ([ea0a1f6](https://github.com/tjbaker/footlight/commit/ea0a1f6b87b70dff3637f88b8d294e3ffecc4d4a))


### Bug Fixes

* **assistant:** emit the tool call for a concrete edit so it can be applied ([#116](https://github.com/tjbaker/footlight/issues/116)) ([fc85de5](https://github.com/tjbaker/footlight/commit/fc85de548f512aff8518f9a4351958839a08116f))

## [0.5.0](https://github.com/tjbaker/footlight/compare/footlight-v0.4.0...footlight-v0.5.0) (2026-06-07)


### Features

* **app:** export the queue + Clear everything ([#108](https://github.com/tjbaker/footlight/issues/108)) ([4469bd6](https://github.com/tjbaker/footlight/commit/4469bd62b52eb7ff1f6c574d728886c679687e0b))
* **app:** first-launch empty-state onboarding ([#46](https://github.com/tjbaker/footlight/issues/46)) ([#109](https://github.com/tjbaker/footlight/issues/109)) ([0d6254c](https://github.com/tjbaker/footlight/commit/0d6254ca3c38364e2e85e6ad1461f3f18f039e47))
* **app:** NLE transport shortcuts (J/K/L, go-to In/Out, scene-cut nav) ([#106](https://github.com/tjbaker/footlight/issues/106)) ([5c3ccfd](https://github.com/tjbaker/footlight/commit/5c3ccfd93be3e5425f2be200f15e43ba6fc83800))
* **app:** preview each caption font in its own typeface ([#107](https://github.com/tjbaker/footlight/issues/107)) ([2ded9b1](https://github.com/tjbaker/footlight/commit/2ded9b1ba095745d6ecf891e4584ca9524b232c2))
* **assistant:** attach a sparse still strip to the chat turn ([#40](https://github.com/tjbaker/footlight/issues/40)) ([#113](https://github.com/tjbaker/footlight/issues/113)) ([392b987](https://github.com/tjbaker/footlight/commit/392b98730ada219f862cc0fe8893487a8b6a044d))


### Internationalization

* **editor:** move editor UI strings into the catalog ([#101](https://github.com/tjbaker/footlight/issues/101)) ([01a07ad](https://github.com/tjbaker/footlight/commit/01a07aded0b3c949a19658605219cd58d632a310))
* **locale:** add Brazilian Portuguese (pt-BR) translation ([#104](https://github.com/tjbaker/footlight/issues/104)) ([43a61f8](https://github.com/tjbaker/footlight/commit/43a61f8a5293cbbbd33c4136085dfaa46b84bc54))
* **locale:** add Spanish (es) translation ([#103](https://github.com/tjbaker/footlight/issues/103)) ([0ab18b1](https://github.com/tjbaker/footlight/commit/0ab18b1d0a997f29f112f88c40cf6d3583ae809f))
* **shortcuts:** single-source the keyboard-shortcuts reference ([#99](https://github.com/tjbaker/footlight/issues/99)) ([3d86461](https://github.com/tjbaker/footlight/commit/3d86461bf6db3361fd96aa58eccc7de5ebb27528))


### Documentation

* **contributing:** document squash-only merge policy ([#98](https://github.com/tjbaker/footlight/issues/98)) ([3451bee](https://github.com/tjbaker/footlight/commit/3451bee9b2581e487278ba84c8ffb513c4d60bb5))
* **help:** add Captions guide section; refresh shortcuts & queue ([#111](https://github.com/tjbaker/footlight/issues/111)) ([f04510d](https://github.com/tjbaker/footlight/commit/f04510dbd5fd3595f678761fe9f1233746f73c09))
* **readme:** quality sweep — drop 'thin wrapper', refresh feature list ([#110](https://github.com/tjbaker/footlight/issues/110)) ([9b54387](https://github.com/tjbaker/footlight/commit/9b54387bc6d11181bf0c37993c1ad24a7e1c43f0))

## [0.4.0](https://github.com/tjbaker/footlight/compare/footlight-v0.3.0...footlight-v0.4.0) (2026-06-07)

**The captions release.** Burn a styled hook + title into each clip, using your own fonts. Plus a public landing page at [footlight.dev](https://footlight.dev), a sturdier render-output folder, and a tidied-up About. Captions are **off by default** — a clean export stays the default.

### Burned-in captions (opt-in)

* **Hook + title burned over the clip**, rendered with [libass](https://github.com/libass/libass) (ASS subtitles) for crisp, styled text. Turn it on per render with the burn-captions toggle / `--burn-captions`. ([#49](https://github.com/tjbaker/footlight/pull/49), [#65](https://github.com/tjbaker/footlight/pull/65))
* **Per-clip styling, edited in situ** next to the caption text with a live preview: font, fill & outline colour, **bold / italic / underline**, drop shadow, opaque box, rotation, and 9-zone placement. ([#90](https://github.com/tjbaker/footlight/pull/90), styling [#83](https://github.com/tjbaker/footlight/pull/83) / [#89](https://github.com/tjbaker/footlight/pull/89))
* **Each clip carries its own caption style**, so one render can mix differently-styled captions. CSV manifests carry the text + position; JSON manifests carry the full per-clip `caption` object. ([#90](https://github.com/tjbaker/footlight/pull/90))
* **CLI:** `--burn-captions` plus `--caption-font / -color / -outline-color / -bold / -italic / -underline / -shadow / -box / -box-color / -angle` as render-wide defaults that a per-clip style overrides. A preflight check fails loudly when your ffmpeg lacks libass. ([#60](https://github.com/tjbaker/footlight/pull/60), [#64](https://github.com/tjbaker/footlight/pull/64))

### Custom fonts

* **System font picker** with a live preview, so you can match a clip's look without typing a font name. ([#61](https://github.com/tjbaker/footlight/issues/61), [#73](https://github.com/tjbaker/footlight/pull/73))
* **"Your fonts" folder** — point Settings at a folder of `.ttf`/`.otf` files and they show up in the picker, grouped above the system fonts. No bundled fonts and no font CDN (keeps the no-telemetry promise). ([#74](https://github.com/tjbaker/footlight/issues/74), [#78](https://github.com/tjbaker/footlight/pull/78))

### Other features

* **Bring-your-own key from the environment** — set `GEMINI_API_KEY` (or a local `.env`) instead of pasting into Settings. ([#69](https://github.com/tjbaker/footlight/pull/69))
* **Sturdier render output folder** — Footlight verifies the destination is writable *before* rendering (a clear message instead of a raw error mid-run), and a fresh install defaults to `~/Movies/footlight`. ([#94](https://github.com/tjbaker/footlight/pull/94))
* **[footlight.dev](https://footlight.dev) landing page**, deployed via GitHub Pages. ([#48](https://github.com/tjbaker/footlight/pull/48), [#66](https://github.com/tjbaker/footlight/pull/66))

### Bug Fixes

* No more OS-keychain prompt at every launch — the BYOK key is now read lazily, only when an AI feature actually needs it. ([#67](https://github.com/tjbaker/footlight/pull/67))
* Captions fail loudly with an actionable message when ffmpeg has no libass, instead of a cryptic per-clip error. ([#60](https://github.com/tjbaker/footlight/pull/60))
* Dropped a ReDoS-prone path regex flagged by CodeQL. ([#65](https://github.com/tjbaker/footlight/pull/65))

### Refactors

* **One About surface** — the macOS app menu and the in-app Help menu both open **Settings → About** now; the duplicate About modal is gone. ([#96](https://github.com/tjbaker/footlight/pull/96))

### Documentation

* Froze `SPEC.md` as design rationale; the living roadmap moved to GitHub issues.
* Documented captions end to end — burn-in, bring-your-own fonts + the fonts folder, styling, and the manifest fields. ([#51](https://github.com/tjbaker/footlight/pull/51), [#75](https://github.com/tjbaker/footlight/pull/75), [#86](https://github.com/tjbaker/footlight/pull/86))

### Build System / CI

* Stabilised a flaky real-render test with a per-test timeout. ([#84](https://github.com/tjbaker/footlight/pull/84))
* Bumped the GitHub Pages actions off the deprecated Node version. ([#72](https://github.com/tjbaker/footlight/pull/72))

## [0.3.0](https://github.com/tjbaker/footlight/compare/footlight-v0.2.0...footlight-v0.3.0) (2026-06-05)


### Features

* **app:** AI assistant dock UI ([#34](https://github.com/tjbaker/footlight/issues/34)) ([ab7e3b2](https://github.com/tjbaker/footlight/commit/ab7e3b294ea28864d4141c81eb132cd41c89ef17))
* **app:** canvas ghost previews for pending assistant proposals ([#37](https://github.com/tjbaker/footlight/issues/37)) ([91f800d](https://github.com/tjbaker/footlight/commit/91f800d3331141c544490c9dd7db0fad0ebb067d))
* **app:** OS-keychain secretStore platform seam + apiKey migration helper ([#26](https://github.com/tjbaker/footlight/issues/26)) ([683b36b](https://github.com/tjbaker/footlight/commit/683b36b5e382f4d13fd839300a0dfd12aacde4a1))
* **app:** Settings — 5-panel modal (General/Rendering/AI/Shortcuts/About) ([#35](https://github.com/tjbaker/footlight/issues/35)) ([ea2e6c5](https://github.com/tjbaker/footlight/commit/ea2e6c5bd173cdade8e47425162cbe94cf058ded))
* **app:** store the BYOK key in the OS keychain (wire secretStore) ([#31](https://github.com/tjbaker/footlight/issues/31)) ([bbbc3e2](https://github.com/tjbaker/footlight/commit/bbbc3e2553fbe2fae6b102e0473d1c6b23fe6587)), closes [#2](https://github.com/tjbaker/footlight/issues/2)
* **app:** thread render flags to the CLI; apply System theme at boot ([#36](https://github.com/tjbaker/footlight/issues/36)) ([d7f5ad4](https://github.com/tjbaker/footlight/commit/d7f5ad4780d9e19223b5b48fb7a6eaf89bb926a3))
* **assistant:** GeminiAssistant model adapter (function-calling) ([#25](https://github.com/tjbaker/footlight/issues/25)) ([003fbc5](https://github.com/tjbaker/footlight/commit/003fbc53c9278f90a72e41a57da9bf16d8f18a8a))
* **assistant:** platform seam + real VisionRunner ([#32](https://github.com/tjbaker/footlight/issues/32)) ([f6873db](https://github.com/tjbaker/footlight/commit/f6873dbfefca1434e76a72ccd8822b373bec07ef))
* **assistant:** single-turn orchestrator + offline mock assistant ([#11](https://github.com/tjbaker/footlight/issues/11)) ([2af4838](https://github.com/tjbaker/footlight/commit/2af4838a35685bed9a1ee531d4acfd258bf6dcc9))
* **assistant:** tool registry, contract types, and model resolver ([#10](https://github.com/tjbaker/footlight/issues/10)) ([e87bf0d](https://github.com/tjbaker/footlight/commit/e87bf0d94f785ebada3268bc1bb1b05719a7f965))
* **make:** add `make setup-system` + OS-aware install hints in doctor ([#29](https://github.com/tjbaker/footlight/issues/29)) ([4e140aa](https://github.com/tjbaker/footlight/commit/4e140aae9bba71718496079705fd4ac990da5a20))
* **ui:** audit style.css tokens and add the .fl-card rule (redesign A3) ([#21](https://github.com/tjbaker/footlight/issues/21)) ([c914ca9](https://github.com/tjbaker/footlight/commit/c914ca9d0dfbbb02f05d8b40e64c492d4c79bf87))
* **ui:** port assistant + ghost styles into style.css ([#30](https://github.com/tjbaker/footlight/issues/30)) ([192da39](https://github.com/tjbaker/footlight/commit/192da391202ea01876ac761fcff9630fabb21836))
* **ui:** rename "Track AI" tab to "Track subject" and use "queue" copy ([#9](https://github.com/tjbaker/footlight/issues/9)) ([1eabea8](https://github.com/tjbaker/footlight/commit/1eabea84fd9d24f72d70b034e2ab5abc1678a0a2))
* wire base.md into the system prompt + append-only framing-preferences overlay ([#39](https://github.com/tjbaker/footlight/issues/39)) ([2a81d56](https://github.com/tjbaker/footlight/commit/2a81d568b318b5520bfb2a3682dcc7887eafce25))


### Bug Fixes

* **app:** AI key Test button + honest "reads stills" copy ([#38](https://github.com/tjbaker/footlight/issues/38)) ([b029b7a](https://github.com/tjbaker/footlight/commit/b029b7a65f43589eb9530d6079d7b48121e9cd57))


### Refactors

* rename studio.ts to manifest.ts (drop the "studio" codename) ([#33](https://github.com/tjbaker/footlight/issues/33)) ([589ee40](https://github.com/tjbaker/footlight/commit/589ee40f4926894bd420244b3b4b5f8f847f67ca))


### Documentation

* add an annotated editor screenshot to the README ([#27](https://github.com/tjbaker/footlight/issues/27)) ([173c0a1](https://github.com/tjbaker/footlight/commit/173c0a1004863704ca8aa6f1237f73e62d370578))


### Build System

* require Node 26 (raise engines floor + CI + types + docs) ([#28](https://github.com/tjbaker/footlight/issues/28)) ([152924e](https://github.com/tjbaker/footlight/commit/152924e3eb130d83ed51fb9315394fa3cf25eb14))

## [0.2.0](https://github.com/tjbaker/footlight/compare/footlight-v0.1.0...footlight-v0.2.0) (2026-06-05)


### Features

* initial release of Footlight render engine, CLI, and Tauri GUI ([8f67a5a](https://github.com/tjbaker/footlight/commit/8f67a5a773c4fbea5d7be12bd9dda4237578fe3a))


### Bug Fixes

* escape error and framing text in innerHTML sinks (XSS hardening) ([50e8173](https://github.com/tjbaker/footlight/commit/50e8173824c36d73575d95aed0012a7ff121f7aa))
* read the About-dialog version from the root package.json ([2846409](https://github.com/tjbaker/footlight/commit/284640959152f4947936d0e4497b691db34a4ada))
* read the About-dialog version from the root package.json ([f0e81d7](https://github.com/tjbaker/footlight/commit/f0e81d73009e24afda3698c0ab1a5c72a04dfbf1))
* unblock CI — add @types/node and clear CodeQL findings ([51b44e1](https://github.com/tjbaker/footlight/commit/51b44e10e2b0976af6cbdf3be30f264d59e2c628))


### Documentation

* add quickstart and branding to README, plus a bug-report template ([2199d1c](https://github.com/tjbaker/footlight/commit/2199d1c2631661b8e01066b1355f6082e20dad2a))
