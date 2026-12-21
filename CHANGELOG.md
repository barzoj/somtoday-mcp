# Changelog

## [0.5.2](https://github.com/barzoj/somtoday-mcp/compare/v0.5.1...v0.5.2) (2026-12-21)


### Documentation

* add TensorBlock MCP Index badge ([#112](https://github.com/barzoj/somtoday-mcp/issues/112)) ([8b7661b](https://github.com/barzoj/somtoday-mcp/commit/8b7661bf0eb897c74d6bc74c6b96628255116c4d))

## [0.5.1](https://github.com/barzoj/somtoday-mcp/compare/v0.5.0...v0.5.1) (2026-12-08)


### Bug Fixes

* **deps:** resolve npm audit advisories (cross-spawn, minimatch) ([#107](https://github.com/barzoj/somtoday-mcp/issues/107)) ([905310b](https://github.com/barzoj/somtoday-mcp/commit/905310bf0395ebb22a7e605c52722f0d45d8a1fa)), closes [#106](https://github.com/barzoj/somtoday-mcp/issues/106)

## [0.5.0](https://github.com/barzoj/somtoday-mcp/compare/v0.4.0...v0.5.0) (2026-11-26)


### Features

* expose herkansing attempts via grades and retakes tool ([#91](https://github.com/barzoj/somtoday-mcp/issues/91)) ([a7bfeaf](https://github.com/barzoj/somtoday-mcp/commit/a7bfeafb54d5272ee6bc008ac1fd91548b0505d2))


### Bug Fixes

* **assignments:** do not flag non-digital hand-ins as teLaat ([#87](https://github.com/barzoj/somtoday-mcp/issues/87)) ([56e2591](https://github.com/barzoj/somtoday-mcp/commit/56e2591c6bc5b8b9e7e0e315c62f38f1b8bf6d3f))
* expose bijlage download fields and drop attachment text extraction ([#90](https://github.com/barzoj/somtoday-mcp/issues/90)) ([9d0b27e](https://github.com/barzoj/somtoday-mcp/commit/9d0b27e6133b9e533d810f4543b30ca1a60f13b4))
* **homework:** honour date ranges longer than 42 days ([#88](https://github.com/barzoj/somtoday-mcp/issues/88)) ([2fb849e](https://github.com/barzoj/somtoday-mcp/commit/2fb849eb8b3618e50e9cf60cf6fffc9f1ea60412))
* **schedule:** honour date ranges longer than 42 days ([#95](https://github.com/barzoj/somtoday-mcp/issues/95)) ([cecefc4](https://github.com/barzoj/somtoday-mcp/commit/cecefc4fe77d0d9afd8f6b24ea231bd5e732593f))
* **school_info:** open listed built-in pages -1 and -2 ([#89](https://github.com/barzoj/somtoday-mcp/issues/89)) ([424f081](https://github.com/barzoj/somtoday-mcp/commit/424f081e2db974c6cad2832185bbb25fa3a70968))
* **vakanties:** fetch holidays per leerling so Christmas is detected ([#96](https://github.com/barzoj/somtoday-mcp/issues/96)) ([b945e63](https://github.com/barzoj/somtoday-mcp/commit/b945e633e44819b61f01fac062365ab3fd4b98ec))
* **vakanties:** fetch holidays without Range; diagnose empty vs unavailable ([#97](https://github.com/barzoj/somtoday-mcp/issues/97)) ([#98](https://github.com/barzoj/somtoday-mcp/issues/98)) ([fe2dc07](https://github.com/barzoj/somtoday-mcp/commit/fe2dc074bcf8f6a58ee96611692dc70ec0c844e7))
* **vakanties:** resolve child entity id and follow Content-Range pages ([#99](https://github.com/barzoj/somtoday-mcp/issues/99)) ([#100](https://github.com/barzoj/somtoday-mcp/issues/100)) ([19f997e](https://github.com/barzoj/somtoday-mcp/commit/19f997e93a4d011982e069ae607bda087a285190))

## [0.4.0](https://github.com/barzoj/somtoday-mcp/compare/v0.3.4...v0.4.0) (2026-11-25)


### Features

* **download_attachment:** extract text from Word (.docx) files ([942b6a5](https://github.com/barzoj/somtoday-mcp/commit/942b6a56076f1ba69187acea3604b5e744cefa6d))
* **download_attachment:** save attachments to disk and download by bestanddataId ([942b6a5](https://github.com/barzoj/somtoday-mcp/commit/942b6a56076f1ba69187acea3604b5e744cefa6d))
* **homework:** date ranges up to 350 days, fetched week by week ([942b6a5](https://github.com/barzoj/somtoday-mcp/commit/942b6a56076f1ba69187acea3604b5e744cefa6d))


### Bug Fixes

* **assignments:** do not flag past items without digital hand-in as late ([942b6a5](https://github.com/barzoj/somtoday-mcp/commit/942b6a56076f1ba69187acea3604b5e744cefa6d))
* **attachments:** keep bijlage id, bestanddataId and file links of file-record attachments ([942b6a5](https://github.com/barzoj/somtoday-mcp/commit/942b6a56076f1ba69187acea3604b5e744cefa6d))
* **school_info:** open the built-in pages -1 and -2 ([942b6a5](https://github.com/barzoj/somtoday-mcp/commit/942b6a56076f1ba69187acea3604b5e744cefa6d))

## [0.3.4](https://github.com/barzoj/somtoday-mcp/compare/v0.3.3...v0.3.4) (2026-11-24)


### Bug Fixes

* **deps:** require hono 4.13.18 and @hono/node-server 2.1.8 ([#76](https://github.com/barzoj/somtoday-mcp/issues/76)) ([bd171fb](https://github.com/barzoj/somtoday-mcp/commit/bd171fbb528f69f34e326bbbc97d27cf5ad9d21e))

## [0.3.3](https://github.com/barzoj/somtoday-mcp/compare/v0.3.2...v0.3.3) (2026-11-11)


### Bug Fixes

* **deps:** require Node 24 for unpdf 2 ([#66](https://github.com/barzoj/somtoday-mcp/issues/66)) ([350c1fa](https://github.com/barzoj/somtoday-mcp/commit/350c1fa31802a264ae3493e0c82f57b35c48ccf9))

## [0.3.2](https://github.com/barzoj/somtoday-mcp/compare/v0.3.1...v0.3.2) (2026-10-25)


### Bug Fixes

* **deps:** bump body-parser to 2.4.0 (GHSA-27r3-jxmh-p828) ([8407642](https://github.com/barzoj/somtoday-mcp/commit/8407642aab73035f0536edac162bfeeb3c9557ac))

## [0.3.1](https://github.com/barzoj/somtoday-mcp/compare/v0.3.0...v0.3.1) (2026-10-23)


### Bug Fixes

* add tool annotations and clearer tool descriptions ([#57](https://github.com/barzoj/somtoday-mcp/issues/57)) ([7e8791f](https://github.com/barzoj/somtoday-mcp/commit/7e8791f25592bf0a63b7e3dc8333cf0aaf1fc6c7))

## [0.3.0](https://github.com/barzoj/somtoday-mcp/compare/v0.2.0...v0.3.0) (2026-10-22)


### Features

* add MCP Registry metadata (server.json, mcpName) ([#54](https://github.com/barzoj/somtoday-mcp/issues/54)) ([9c866b3](https://github.com/barzoj/somtoday-mcp/commit/9c866b31562378232a66fe705b5d4da8e4565b1e))

## [0.2.0](https://github.com/barzoj/somtoday-mcp/compare/v0.1.1...v0.2.0) (2026-10-22)


### Features

* **assignments:** hide past items without a digital hand-in in status=open ([#51](https://github.com/barzoj/somtoday-mcp/issues/51)) ([2ab01d6](https://github.com/barzoj/somtoday-mcp/commit/2ab01d633b17ad068b59b360b9ce6522349e0d46))
* **assignments:** merge near-duplicate assignments ([#53](https://github.com/barzoj/somtoday-mcp/issues/53)) ([06ac896](https://github.com/barzoj/somtoday-mcp/commit/06ac896263b62a8e3c11b0092757beb44a613c89))
* **lessons:** show the appointment type and cancellations ([#50](https://github.com/barzoj/somtoday-mcp/issues/50)) ([8d35ae5](https://github.com/barzoj/somtoday-mcp/commit/8d35ae550a88b46604560626cb0bb74dcb1d0b7b))
* **signing:** read the signed document of a signing request ([#45](https://github.com/barzoj/somtoday-mcp/issues/45)) ([74213cf](https://github.com/barzoj/somtoday-mcp/commit/74213cff222273ea53e1e973205a7f0b34c71f51))


### Bug Fixes

* **assignments:** always set teLaat as a boolean ([#46](https://github.com/barzoj/somtoday-mcp/issues/46)) ([4c83879](https://github.com/barzoj/somtoday-mcp/commit/4c83879fafae2f9f0be6d435e304536afba1dcf8))
* **schedule:** drop the routine enrolment notice and keep empty days ([#47](https://github.com/barzoj/somtoday-mcp/issues/47)) ([f451f1a](https://github.com/barzoj/somtoday-mcp/commit/f451f1acdfecdaca93164d34053f1b105fe0da4c))

## [0.1.1](https://github.com/barzoj/somtoday-mcp/compare/v0.1.0...v0.1.1) (2026-10-20)


### Miscellaneous Chores

* **release:** drop release-as pin after 0.1.0 ([#43](https://github.com/barzoj/somtoday-mcp/issues/43)) ([8d7294c](https://github.com/barzoj/somtoday-mcp/commit/8d7294cd8620ced135bc1ed42a590414b247a189))

## [0.1.0](https://github.com/barzoj/somtoday-mcp/compare/v0.1.0...v0.1.0) (2026-10-20)


### Features

* **absence:** registrations overview and active measures ([#33](https://github.com/barzoj/somtoday-mcp/issues/33)) ([9c97b69](https://github.com/barzoj/somtoday-mcp/commit/9c97b694286de4bcfcee7bf199a1619f2ffa2add))
* **api:** Range paging, per-endpoint Accept, bodied 403 = not available ([#24](https://github.com/barzoj/somtoday-mcp/issues/24)) ([1b495ba](https://github.com/barzoj/somtoday-mcp/commit/1b495ba83ad737362c17bb911e7d395010f056f7))
* **assignments:** hand-in list with status and assignment_detail ([#26](https://github.com/barzoj/somtoday-mcp/issues/26)) ([9621ae7](https://github.com/barzoj/somtoday-mcp/commit/9621ae746146bd2f24c0b1aa826c8adf5235865f))
* **auth:** send the official OIDC claims parameter ([#22](https://github.com/barzoj/somtoday-mcp/issues/22)) ([e4b1eb0](https://github.com/barzoj/somtoday-mcp/commit/e4b1eb0ca52f2bae33bee3060e5737ec303ec0d3))
* **children, school_info, teachers:** profile, school data and staff ([#36](https://github.com/barzoj/somtoday-mcp/issues/36)) ([50399ce](https://github.com/barzoj/somtoday-mcp/commit/50399ceda2c7a8ccf2bb1e53b7652f87009f6f49))
* **download_attachment:** read allow-listed attachments with text extraction ([#38](https://github.com/barzoj/somtoday-mcp/issues/38)) ([5a364d3](https://github.com/barzoj/somtoday-mcp/commit/5a364d336c143408dab4684602bdf4b55f34c4b8))
* **exam_grades:** school-exam dossier overview ([#32](https://github.com/barzoj/somtoday-mcp/issues/32)) ([5c2cb6a](https://github.com/barzoj/somtoday-mcp/commit/5c2cb6ada6681833e0f35175e726a1f7b0d5e51e))
* **grades_latest:** newest results with limit and exam dossier ([#29](https://github.com/barzoj/somtoday-mcp/issues/29)) ([2621053](https://github.com/barzoj/somtoday-mcp/commit/2621053e7dec6b63eb19145e069ad9b33e22cd47))
* **grades_overview:** full grade overview per school year ([#30](https://github.com/barzoj/somtoday-mcp/issues/30)) ([9e527da](https://github.com/barzoj/somtoday-mcp/commit/9e527da93c329c57a6697faf982e56b5f9770e49))
* **homework:** full study planner for a date range, grouped by day ([#25](https://github.com/barzoj/somtoday-mcp/issues/25)) ([34476fe](https://github.com/barzoj/somtoday-mcp/commit/34476fe76d615f82df65ca5408541c68df5b46bf))
* **messages:** read-only conversations and threads ([#34](https://github.com/barzoj/somtoday-mcp/issues/34)) ([7e02145](https://github.com/barzoj/somtoday-mcp/commit/7e021455e3a2de3037aa541da484a0c769987dab))
* **news:** school news and Somtoday announcements ([#35](https://github.com/barzoj/somtoday-mcp/issues/35)) ([7c6672a](https://github.com/barzoj/somtoday-mcp/commit/7c6672a19f246166ab827060fe7f59b12f905b3f))
* **schedule:** timetable for a date range with changes, notes and holidays ([#28](https://github.com/barzoj/somtoday-mcp/issues/28)) ([0e19e61](https://github.com/barzoj/somtoday-mcp/commit/0e19e61530b11b7d1437ea6b13122ee77bda5eb0))
* **signing_requests, parent_evening, consents:** remaining portal reads ([#37](https://github.com/barzoj/somtoday-mcp/issues/37)) ([10ab836](https://github.com/barzoj/somtoday-mcp/commit/10ab836a3bfd2c0784a4c66c4723390f18af23ab))
* **study_material:** lesson material, year attachments, links and methods per subject ([#27](https://github.com/barzoj/somtoday-mcp/issues/27)) ([b71b4ac](https://github.com/barzoj/somtoday-mcp/commit/b71b4ac658562f48f846e54144f4c463d3a6360a))
* **subject_grades:** every column, definitions and composite parts for one subject ([#31](https://github.com/barzoj/somtoday-mcp/issues/31)) ([9c16ae6](https://github.com/barzoj/somtoday-mcp/commit/9c16ae67ed7e7e722e3047875510dea98134e9ea))


### Bug Fixes

* **auth:** lock and re-read before refresh, persist rotated tokens, add status/logout and auth_status ([#21](https://github.com/barzoj/somtoday-mcp/issues/21)) ([34006da](https://github.com/barzoj/somtoday-mcp/commit/34006da504e4fd93c3986d6571bb9e4c8482412c))
* **auth:** verified keychain writes over stdin and honest store errors ([#20](https://github.com/barzoj/somtoday-mcp/issues/20)) ([c13bb6d](https://github.com/barzoj/somtoday-mcp/commit/c13bb6db5126e1ab9de3ec4a3a802221dbd432f2))
* decode HTML entities once and strip nested tags in homework text ([#17](https://github.com/barzoj/somtoday-mcp/issues/17)) ([1818e86](https://github.com/barzoj/somtoday-mcp/commit/1818e86692909cb29f2f67ce57e437d8dc1d3609))
* generate unbiased PKCE verifiers and lint/format auth code ([#19](https://github.com/barzoj/somtoday-mcp/issues/19)) ([9bb9ee9](https://github.com/barzoj/somtoday-mcp/commit/9bb9ee9aa57583fe4d38cba3f58bce91462485d8))
* live-test findings (204, numeric ids, attachments, login browser) ([#39](https://github.com/barzoj/somtoday-mcp/issues/39)) ([b7596f5](https://github.com/barzoj/somtoday-mcp/commit/b7596f5dae8897e3bfa6d7a2329136b8b5def69e))
* **login:** use Somtoday's own school picker instead of a local school list ([#23](https://github.com/barzoj/somtoday-mcp/issues/23)) ([50dfeeb](https://github.com/barzoj/somtoday-mcp/commit/50dfeeb7e30b967a049bef4f53e55e7e564ae349))
* read the server version and User-Agent from package.json ([#11](https://github.com/barzoj/somtoday-mcp/issues/11)) ([7884b90](https://github.com/barzoj/somtoday-mcp/commit/7884b902d34b3af22d9c0067b78b7f1b46e131d2))
