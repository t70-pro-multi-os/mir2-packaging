# T70 Mir 2.28 daily + L1.4 source

## Source lineage

- UBports packaging repository: `https://gitlab.com/ubports/development/core/packaging/mir2.git`.
- Daily packaging branch: `ubports/latest`, cached revision `bb509f3649de67ed1a27b57fffc873a8c3330600`.
- T70 packaging commit `61899ce82328af1f46db2601a08d2e63edb0fe67` descends from that daily revision; their merge base is `bb509f3649de67ed1a27b57fffc873a8c3330600`.
- Supported upstream source is Canonical Mir `v2.28.0`, commit `393acd89c724fe2c8797e6a50248a5ed1b6f79b6`; UBports' watch file fetches `mir-2.28.0.tar.xz`.

## T70 patch stack and package version

This branch retains the full T70 packaging history through `61899ce`. It carries patch 4021 once in the packaging repository, then adds the four L1 follow-ups from the port's tracked patch set: 4022 framebuffer retention, 4023 conversion retirement, 4024 converter prewarm, and 4025 VT input reacquisition. The package version is `2.28.0-2ubports1+t70pro16+l1.4`, matching the compiled L1.4 release.

The existing Mir build log shows quilt applying patches 4021 through 4025 before `dpkg-buildpackage`. Its source-input manifest records packaging base `7d1efb8`; the build then overlaid the tracked T70 patch files. This branch represents that expanded source directly. A caller using this branch should not inject the same 4021–4025 overlays again.

## qtmir hold

The current release image lists `qtmir-qt5-mir2` at `0.7.2+t70pro15`; the staged qtmir package family is also `0.7.2+t70pro15`. The T70 Mesa port's qtmir source pin is `27f745d3a36de00ed25e48cead6fa695d1c1002c`. Keep that qtmir package set held while using this Mir stack. The port build script documents that qtmir and the compositor services consume Mir's matching Miroil and internal server headers; rebuild qtmir against this branch's exact Mir development packages before changing the hold.
