# Change Log

## [v1.18.5](https://github.com/mongodb-js/vscode/releases/tag/v1.18.5) - 2026-12-15

## What's Changed

* fix: connection tree item ids change on every refresh VSCODE-911 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/1401
* fix: wait for the webview instead of a fixed delay VSCODE-913 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/1405

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.18.4...v1.18.5


## [v1.18.4](https://github.com/mongodb-js/vscode/releases/tag/v1.18.4) - 2026-12-07

## What's Changed
* fix(connection): show server-provided notification text as plain text - by @dudaschar in https://github.com/mongodb-js/vscode/pull/1394
 

> [!WARNING]
> This release contains a fix for [CVE-2026-155000](https://vulnogram.org/seaview/?CVE-2026-155000) that affects all versions of VSCode Extension starting from 0.0.2.

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.18.3...v1.18.4


## [v1.18.3](https://github.com/mongodb-js/vscode/releases/tag/v1.18.3) - 2026-11-12

## What's Changed
* fix: validate query result type before treating it as cursor metadata VSCODE-869 by @dudaschar in https://github.com/mongodb-js/vscode/pull/1388


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.18.2...v1.18.3


## [v1.18.2](https://github.com/mongodb-js/vscode/releases/tag/v1.18.2) - 2026-11-12

## What's Changed
* chore: regenerate pnpm lock with updated dependencies VSCODE-839 by @dudaschar in https://github.com/mongodb-js/vscode/pull/1380
* chore: bump mongodb-js/oidc-plugin to 2.2.1 VSCODE-852 by @dudaschar in https://github.com/mongodb-js/vscode/pull/1381
* chore: override basic-ftp to ^6.2.1 VSCODE-831 by @dudaschar in https://github.com/mongodb-js/vscode/pull/1382
* chore: bump agent-skills submodule to v1.2.1 by @mongodb-devtools-bot[bot] in https://github.com/mongodb-js/vscode/pull/1384
* fix: validate playground exclude globs before matching VSCODE-832 by @dudaschar in https://github.com/mongodb-js/vscode/pull/1383
* chore: rename mongodb-data-service to @mongodb-js scope COMPASS-11197 by @ivandevp in https://github.com/mongodb-js/vscode/pull/1376
* test: add e2e tests for Windows manual-test cases by @dudaschar in https://github.com/mongodb-js/vscode/pull/1386
* fix: make saving edited documents work in the extension VSCODE-870 by @dudaschar in https://github.com/mongodb-js/vscode/pull/1387


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.18.1...v1.18.2


## [v1.18.1](https://github.com/mongodb-js/vscode/releases/tag/v1.18.1) - 2026-11-06

Edit the release notes before publishing.

## What's Changed
* fix(snippets): switch Atlas Terraform template to service accounts and advanced_cluster by @xargom in https://github.com/mongodb-js/vscode/pull/1370
* chore: update CHANGELOG.md by @mongodb-devtools-bot[bot] in https://github.com/mongodb-js/vscode/pull/1371
* feat(parsing): sandboxed parsing COMPASS-11131 by @mabaasit in https://github.com/mongodb-js/vscode/pull/1373
* chore: rename mongodb-build-info to @mongodb-js scope COMPASS-11197 by @ivandevp in https://github.com/mongodb-js/vscode/pull/1374
* chore: snyk remediations VSCODE-784 by @kmruiz in https://github.com/mongodb-js/vscode/pull/1377
* chore: publish extension with OIDC trusted publishing VSCODE-784 by @kmruiz in https://github.com/mongodb-js/vscode/pull/1375


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.18.0...v1.18.1


## [v1.18.0](https://github.com/mongodb-js/vscode/releases/tag/v1.18.0) - 2026-09-25

## What's Changed
* feat: deprecate the MongoDB Copilot participant VSCODE-816 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/1361
* fix: replace deprecated M2 shared-tier cluster with Flex cluster in Atlas Terraform template by @xargom in https://github.com/mongodb-js/vscode/pull/1363
* fix(mcp): scope settings to application where applicable VSCODE-800 by @ivandevp in https://github.com/mongodb-js/vscode/pull/1367
* fix(data-browser): validate messages arriving in the webview VSCODE-804 by @ivandevp in https://github.com/mongodb-js/vscode/pull/1366
* fix(data-browser): reject query operators in document ids VSCODE-805 by @ivandevp in https://github.com/mongodb-js/vscode/pull/1365
* fix(playground): don't build an operator docs link for a field name VSCODE-802 by @ivandevp in https://github.com/mongodb-js/vscode/pull/1364
* feat(connections): warn about connection string options outside of the shared policy VSCODE-821 by @ivandevp in https://github.com/mongodb-js/vscode/pull/1369

## New Contributors
* @xargom made their first contribution in https://github.com/mongodb-js/vscode/pull/1363

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.17.1...v1.18.0


## [v1.17.1](https://github.com/mongodb-js/vscode/releases/tag/v1.17.1) - 2026-09-03

## What's Changed
* fix(launch-mongo-shell): quote connection string when launching via cmd VSCODE-796. Addresses [CVE-2026-84967](https://nvd.nist.gov/vuln/detail/cve-2026-84967)
* fix(connections): show redacted connection string in confirmation modal. Addresses [CVE-2026-84967](https://nvd.nist.gov/vuln/detail/cve-2026-84967)
* fix(connections): wrap the connection string in the confirmation modal VSCODE-820

## New Contributors
* @ivandevp made their first contribution in https://github.com/mongodb-js/vscode/pull/1356

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.17.0...v1.17.1


## [v1.17.0](https://github.com/mongodb-js/vscode/releases/tag/v1.17.0) - 2026-08-27

## What's Changed
* chore(deps): bump @vscode/test-electron to v3.1.0 for binary resolution by @Anemy in https://github.com/mongodb-js/vscode/pull/1322
* chore: update mongodb-schema to use new published package COMPASS-10911 by @dudaschar in https://github.com/mongodb-js/vscode/pull/1325
* chore(deps): run pnpm install for lock file duplicate key by @Anemy in https://github.com/mongodb-js/vscode/pull/1327
* feat(playgrounds): remove export to language VSCODE-789 by @Anemy in https://github.com/mongodb-js/vscode/pull/1321
* feat: use ECR for signing image DEVPROD-34208 by @fetsko in https://github.com/mongodb-js/vscode/pull/1328
* fix(participant): copilot chat participant model not found error VSCODE-791 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/1332
* feat(data-browser): add setting to view documents in native VSCode editors VSCODE-776 by @Anemy in https://github.com/mongodb-js/vscode/pull/1311
* fix(shell): detect PowerShell 7 (pwsh) when launching the shell VSCODE-797 by @mongodb-sage-bot[bot] in https://github.com/mongodb-js/vscode/pull/1335
* chore(telemetry): track view format VSCODE-783 by @Anemy in https://github.com/mongodb-js/vscode/pull/1313
* chore(ci): skip changelog task if no prs, don't fail by @Anemy in https://github.com/mongodb-js/vscode/pull/1338
* chore(ci): pin actions and bump for node by @Anemy in https://github.com/mongodb-js/vscode/pull/1339
* fix(deps): bump query parser for code and dbref changes VSCODE-807 by @Anemy in https://github.com/mongodb-js/vscode/pull/1337
* build: sign vsix fails VSCODE-809 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/1342
* fix(deps): dedupe react dom VSCODE-810 by @Anemy in https://github.com/mongodb-js/vscode/pull/1344
* fix(deps): bump compass components to avoid dupes, fix file selection VSCODE-811 by @Anemy in https://github.com/mongodb-js/vscode/pull/1345
* chore(deps): remove unnecessary overrides in package.json by @Anemy in https://github.com/mongodb-js/vscode/pull/1348

## New Contributors
* @dudaschar made their first contribution in https://github.com/mongodb-js/vscode/pull/1325
* @fetsko made their first contribution in https://github.com/mongodb-js/vscode/pull/1328
* @mongodb-sage-bot[bot] made their first contribution in https://github.com/mongodb-js/vscode/pull/1335

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.16.1...v1.17.0


## [v1.16.1](https://github.com/mongodb-js/vscode/releases/tag/v1.16.1) - 2026-07-14

Edit the release notes before publishing.

## What's Changed

* fix: pass telemetry status to MCP server VSCODE-763 by @nirinchev in https://github.com/mongodb-js/vscode/pull/1302
* fix: show error message if connection closed VSCODE-770 by @tculig in https://github.com/mongodb-js/vscode/pull/1299
* fix: With an empty collection we should show 0-0 instead of 1-1 VSCODE-771 by @tculig in https://github.com/mongodb-js/vscode/pull/1295
* fix: add the missing globals we use to the playground templates by @lerouxb in https://github.com/mongodb-js/vscode/pull/1306
* fix: undefined query should work like null query VSCODE-774 by @lerouxb in https://github.com/mongodb-js/vscode/pull/1307
* feat(mcp): deviceId in appName passed to embedded MCP server VSCODE-709 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/1309
* feat: guard remote code execution VSCODE-759 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/1310
* fix: device id drift between devtools products and altas cli COMPASS-10690 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/1316


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.16.0...v1.16.1


## [v1.16.0](https://github.com/mongodb-js/vscode/releases/tag/v1.16.0) - 2026-03-28

## What's Changed
* feat: add skills VSCODE-766 by @nirinchev in https://github.com/mongodb-js/vscode/pull/1278
* fix(playgrounds): serialize error so it is shown VSCODE-769 by @Anemy in https://github.com/mongodb-js/vscode/pull/1289
* fix(data-browsing): show error when cannot deserialize EJSON VSCODE-768 by @Anemy in https://github.com/mongodb-js/vscode/pull/1292


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.15.1...v1.16.0


## [v1.15.1](https://github.com/mongodb-js/vscode/releases/tag/v1.15.1) - 2026-03-09

## What's Changed
* fix: hide the total count rather than displaying N/A VSCODE-765 by @lerouxb in https://github.com/mongodb-js/vscode/pull/1276


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.15.0...v1.15.1


## [v1.15.0](https://github.com/mongodb-js/vscode/releases/tag/v1.15.0) - 2026-03-09

## What's Changed

* a new data browser for viewing documents in a collection
 - list controls 
 - change sort order
 - change the number per page
 - paginate through results
 - insert document
 - delete documents
 - per document controls
 - copy to clipboard
 - edit document
 - clone document
 - delete document
* open playground cursor results in the new data browser with most of the same new list controls
* better document titles
* the default document format is now shell syntax (matching playgrounds, mongosh, compass, etc.)

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.14.6...v1.15.0


## [v1.14.6](https://github.com/mongodb-js/vscode/releases/tag/v1.14.6) - 2026-01-15

## What's Changed

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.14.5...v1.14.6


## [v1.14.5](https://github.com/mongodb-js/vscode/releases/tag/v1.14.5) - 2026-01-15


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.14.4...v1.14.5


## [v1.14.4](https://github.com/mongodb-js/vscode/releases/tag/v1.14.4) - 2026-01-15

## What's Changed
* fix: remove copilot command from command palette VSCODE-718 by @Anemy in https://github.com/mongodb-js/vscode/pull/1204
* fix(settings): update shell and OIDC browser settings to be application scope VSCODE-726 by @Anemy in https://github.com/mongodb-js/vscode/pull/1211
* fix: update feedback forum links VSCODE-716 by @Anemy in https://github.com/mongodb-js/vscode/pull/1212

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.14.3...v1.14.4


## [v1.14.3](https://github.com/mongodb-js/vscode/releases/tag/v1.14.3) - 2025-12-09

## What's Changed
* chore: Prompt user to connect when running a playground VSCODE-686 by @tculig in https://github.com/mongodb-js/vscode/pull/1185

## New Contributors
* @dlemstra made their first contribution in https://github.com/mongodb-js/vscode/pull/1158
* @tculig made their first contribution in https://github.com/mongodb-js/vscode/pull/1169

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.14.2...v1.14.3


## [v1.14.2](https://github.com/mongodb-js/vscode/releases/tag/v1.14.2) - 2025-10-07

## What's Changed
* fix: snyk will now scan vscode project by @himanshusinghs in https://github.com/mongodb-js/vscode/pull/1136
* chore: update CHANGELOG.md by @mongodb-devtools-bot[bot] in https://github.com/mongodb-js/vscode/pull/1148
* chore: update mongodb-mcp-server to fix yargs-parser problem by @himanshusinghs in https://github.com/mongodb-js/vscode/pull/1153
* chore: disable snyk vuln ticket generation by @himanshusinghs in https://github.com/mongodb-js/vscode/pull/1154


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.14.1...v1.14.2


## [v1.14.1](https://github.com/mongodb-js/vscode/releases/tag/v1.14.1) - 2025-10-06

## What's Changed
* chore: update CHANGELOG.md by @mongodb-devtools-bot[bot] in https://github.com/mongodb-js/vscode/pull/1121
* fix: add hosting_mode to mcp telemetry by @nirinchev in https://github.com/mongodb-js/vscode/pull/1134
* chore: update mongosh by @gagik in https://github.com/mongodb-js/vscode/pull/1130
* chore(deps-dev): bump mongodb-runner from 5.9.2 to 5.10.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1139
* chore(deps-dev): bump @mongodb-js/signing-utils from 0.4.0 to 0.4.3 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1141
* chore(deps-dev): bump @mongodb-js/oidc-mock-provider from 0.11.3 to 0.11.4 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1140
* fix: disable MCP auto start and instead request on first load and new connection attempts VSCODE-704 by @himanshusinghs in https://github.com/mongodb-js/vscode/pull/1132
* chore(deps): bump mongodb from 6.19.0 to 6.20.0 in the driver group by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1142
* chore(deps): bump @mongodb-js/mongodb-ts-autocomplete from 0.4.7 to 0.4.8 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1143
* chore(deps): bump @mongodb-js/connection-info from 0.17.1 to 0.21.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1138
* chore: bump mongodb-mcp-server to 1.0.2 by @himanshusinghs in https://github.com/mongodb-js/vscode/pull/1146


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.14.0...v1.14.1


## [v1.14.0](https://github.com/mongodb-js/vscode/releases/tag/v1.14.0) - 2025-09-16

## What's Changed
* chore: pin tests to run against 1.103.3 by @himanshusinghs in https://github.com/mongodb-js/vscode/pull/1118
* feat: integrate MongoDB MCP server with VSCode extension MCP-129 by @himanshusinghs in https://github.com/mongodb-js/vscode/pull/1115
* chore: fix for publish workflow asking npm cache by @himanshusinghs in https://github.com/mongodb-js/vscode/pull/1122
* chore: update CHANGELOG.md by @mongodb-devtools-bot[bot] in https://github.com/mongodb-js/vscode/pull/1068
* chore(deps): bump the compass group with 2 updates by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1073
* chore: add codeowners VSCODE-687 by @nirinchev in https://github.com/mongodb-js/vscode/pull/1074
* chore(deps): bump the compass group with 4 updates by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1075
* chore(deps-dev): bump mongodb-download-url from 1.5.7 to 1.6.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1076
* chore(deps-dev): bump mongodb-runner from 5.8.3 to 5.9.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1077
* chore(deps-dev): bump @mongodb-js/oidc-mock-provider from 0.10.3 to 0.11.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1078
* chore(deps): bump @mongodb-js/devtools-connect from 3.7.2 to 3.8.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1079
* chore(deps): bump @mongodb-js/device-id from 0.2.1 to 0.3.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1081
* chore(deps-dev): bump @mongodb-js/signing-utils from 0.3.9 to 0.4.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1082
* chore(deps): bump @mongodb-js/shell-bson-parser from 1.2.2 to 1.3.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1083
* chore(deps): bump mongodb-cloud-info from 2.1.7 to 2.2.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1084
* chore(deps-dev): bump @mongodb-js/sbom-tools from 0.7.4 to 0.8.1 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1088
* chore(deps-dev): bump @mongodb-js/oidc-plugin from 1.1.7 to 1.1.8 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1086
* chore(deps): bump the compass group with 6 updates by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1085
* chore(deps): bump mongodb-query-parser from 4.3.2 to 4.4.0 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1080
* chore(deps): bump @mongodb-js/devtools-connect from 3.8.0 to 3.9.1 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1100
* chore(deps): bump the mongosh group across 1 directory with 13 updates by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1103
* chore(deps-dev): bump mongodb-download-url from 1.6.0 to 1.6.2 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1102
* chore(deps): bump mongodb from 6.17.0 to 6.18.0 in the driver group by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1104
* chore(deps-dev): bump @mongodb-js/mongodb-downloader from 0.4.0 to 0.4.2 by @dependabot[bot] in https://github.com/mongodb-js/vscode/pull/1096


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.13.3...v1.14.0


## [v1.13.3](https://github.com/mongodb-js/vscode/releases/tag/v1.13.3) - 2025-06-09

## What's Changed
* chore: allow opting out of the welcome screen. This is mostly useful when including the extension in a preconfigured environment (e.g. Github Codespaces) where displaying the welcome screen is undesirable. VSCODE-697 by @nirinchev in https://github.com/mongodb-js/vscode/pull/1053

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.13.2...v1.13.3


## [v1.13.2](https://github.com/mongodb-js/vscode/releases/tag/v1.13.2) - 2025-05-07

* chore(deps): bump the compass group with 3 updates by @dependabot in https://github.com/mongodb-js/vscode/pull/1035
* chore(deps): bump @mongodb-js/connection-info from 0.11.9 to 0.12.0 by @dependabot in https://github.com/mongodb-js/vscode/pull/1039
* chore: move device_id to common properties by @gagik in https://github.com/mongodb-js/vscode/pull/1038


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.13.1...v1.13.2


## [v1.13.1](https://github.com/mongodb-js/vscode/releases/tag/v1.13.1) - 2025-05-06

## What's Changed
* chore(deps): bump mongodb-schema from 12.5.2 to 12.6.2 by @dependabot in https://github.com/mongodb-js/vscode/pull/1006
* chore(deps): bump the compass group with 6 updates by @dependabot in https://github.com/mongodb-js/vscode/pull/1007
* chore(deps): bump the mongosh group with 10 updates by @dependabot in https://github.com/mongodb-js/vscode/pull/1009
* chore(deps-dev): bump @mongodb-js/oidc-plugin from 1.1.6 to 1.1.7 by @dependabot in https://github.com/mongodb-js/vscode/pull/1032
* chore(deps): bump the mongosh group with 7 updates by @dependabot in https://github.com/mongodb-js/vscode/pull/1033

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.13.0...v1.13.1


## [v1.13.0](https://github.com/mongodb-js/vscode/releases/tag/v1.13.0) - 2025-04-04

## What's Changed
* chore(telemetry): append user anonymousId & connectionId to appName passed to server COMPASS-8591 by @gagik in https://github.com/mongodb-js/vscode/pull/982
* feat: handle deep links to commands VSCODE-683 VSCODE-684 VSCODE-685 by @nirinchev in https://github.com/mongodb-js/vscode/pull/995

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.12.1...v1.13.0


## [v1.12.1](https://github.com/mongodb-js/vscode/releases/tag/v1.12.1) - 2025-03-07

## What's Changed
* chore(deps): bump remaining driver, shell, compass deps VSCODE-680 by @addaleax in https://github.com/mongodb-js/vscode/pull/981
* fix: hide preset connections from the Remove Connection command VSCODE-674 by @gagik in https://github.com/mongodb-js/vscode/pull/969

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.12.0...v1.12.1


## [v1.12.0](https://github.com/mongodb-js/vscode/releases/tag/v1.12.0) - 2025-01-30

## What's Changed
* feat(tree-explorer): add ability to set preset connections in settings.json VSCODE-665 by @gagik in https://github.com/mongodb-js/vscode/pull/909
* feat(participant): add disambiguation examples to answer MongoDB queries in Copilot by @GaurabAryal in https://github.com/mongodb-js/vscode/pull/911
* fix(playground): fix playground error when returning a function declaration VSCODE-669 by @nirinchev in https://github.com/mongodb-js/vscode/pull/925

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.11.0...v1.12.0


## [v1.11.0](https://github.com/mongodb-js/vscode/releases/tag/v1.11.0) - 2024-12-11

## What's Changed
* feat(playground): add Generate Query with Copilot code lens in playgrounds VSCODE-650 by @gagik in https://github.com/mongodb-js/vscode/pull/881
* feat(copilot): optimize namespace for export to playground VSCODE-654 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/887
* feat(tree-explorer): add buttons to ask Copilot and create playgrounds from tree view VSCODE-651 by @gagik in https://github.com/mongodb-js/vscode/pull/890
* feat(participant): filter message history when it goes over maxInputTokens VSCODE-653 by @gagik in https://github.com/mongodb-js/vscode/pull/894
* feat(participant): remove in-app notification for participant VSCODE-662 by @gagik in https://github.com/mongodb-js/vscode/pull/899
* fix(connect): can not select files on the connection form VSCODE-658 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/898


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.10.0...v1.11.0


## [v1.10.0](https://github.com/mongodb-js/vscode/releases/tag/v1.10.0) - 2024-11-25

## What's Changed
* feat(participant): export to a playground VSCODE-574 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/832
* fix: filter long and invalid prompts in future messages VSCODE-614 by @gagik in https://github.com/mongodb-js/vscode/pull/861
* feat(participant): use onChatParticipant for the activation event VSCODE-630 by @gagik in https://github.com/mongodb-js/vscode/pull/869
* feat(chat): automatically pick the database & collection if there exists only one VSCODE-610 by @gagik in https://github.com/mongodb-js/vscode/pull/863
* chore: add analytics url params to README VSCODE-637 by @Anemy in https://github.com/mongodb-js/vscode/pull/868
* feat(chat): show errors if there are issues when getting databases & collections to pick VSCODE-610 by @gagik in https://github.com/mongodb-js/vscode/pull/864
* feat(chat): filter namespace messages from history if it exists in metadata VSCODE-611 by @gagik in https://github.com/mongodb-js/vscode/pull/866
* feat(chat): prompt to connect when a disconnected user tries to run code from participant VSCODE-618 by @gagik in https://github.com/mongodb-js/vscode/pull/872
* feat(chat): include history from messages to docs chatbot VSCODE-632 by @gagik in https://github.com/mongodb-js/vscode/pull/871
* feat(chat): update schema assistant prompt to handle empty and short prompts better VSCODE-648 by @gagik in https://github.com/mongodb-js/vscode/pull/874
* feat(copilot): export to Language with Copilot VSCODE-573 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/870
* feat(copilot): optimize export with copilot experience VSCODE-655 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/880
* feat(participant): in-app notification to introduce users to copilot extension VSCODE-633 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/875
* fix: show export to language icon only when copilot is active VSCODE-655 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/882

## New Contributors
* @gagik made their first contribution in https://github.com/mongodb-js/vscode/pull/862

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.9.3...v1.10.0


## [v1.9.3](https://github.com/mongodb-js/vscode/releases/tag/v1.9.3) - 2024-10-24

## What's Changed
* chore: Adapt message content access to latest vscode API VSCODE-640 by @nirinchev in https://github.com/mongodb-js/vscode/pull/857
* fix: Replace regex fragment matching with streaming KMP VSCODE-639 by @nirinchev in https://github.com/mongodb-js/vscode/pull/837

**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.9.2...v1.9.3


## [v1.9.2](https://github.com/mongodb-js/vscode/releases/tag/v1.9.2) - 2024-10-21

## What's Changed
* fix(chat): show empty docs msg, schema set msg content correctly VSCODE-628 by @Anemy in https://github.com/mongodb-js/vscode/pull/851
* chore(participant): move docs references after content VSCODE-629 by @Anemy in https://github.com/mongodb-js/vscode/pull/852
* fix: use new connection form by @paula-stacho in https://github.com/mongodb-js/vscode/pull/815
* chore(chat): update docs chatbot request headers VSCODE-634 by @Anemy in https://github.com/mongodb-js/vscode/pull/853
* chore: use the latest vsce that adds the chat-participant tag VSCODE-638 by @alenakhineika in https://github.com/mongodb-js/vscode/pull/855


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.9.1...v1.9.2


## [v1.9.1](https://github.com/mongodb-js/vscode/releases/tag/v1.9.1) - 2024-09-30

## What's Changed
* fix: remove enabledApiProposals from package.json VSCODE-631 by @Anemy in https://github.com/mongodb-js/vscode/pull/849


**Full Changelog**: https://github.com/mongodb-js/vscode/compare/v1.9.0...v1.9.1


