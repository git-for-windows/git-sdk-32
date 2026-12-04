# AGENTS.md

## Purpose and support boundary

This repository mirrors the 32-bit Git for Windows SDK. It is retained
for servicing 32-bit MinGit consumers, including Visual Studio, rather
than as a general-purpose 32-bit distribution.

Microsoft's published final servicing baselines are:

- [Visual Studio 2017 version 15.9][vs2017]: through April 2027.
- [Visual Studio 2019 version 16.11][vs2019]: through April 2029.

These describe Visual Studio servicing; Microsoft's [servicing
policy][vs-policy] treats Git for Windows separately. The [Git for Windows
32-bit support policy][32-bit] defines Git artifact availability: MinGit
only until April 2029, with no official 32-bit artifacts afterward.

[MSYS2's architecture policies][msys2] distinguish the discontinued
32-bit MSYS environment from the legacy MINGW32 environment undergoing
phase-out.

[vs2017]:
  https://learn.microsoft.com/en-us/lifecycle/products/visual-studio-2017
[vs2019]:
  https://learn.microsoft.com/en-us/lifecycle/products/visual-studio-2019
[vs-policy]:
  https://learn.microsoft.com/en-us/visualstudio/releases/2019/servicing-vs2019
[32-bit]: https://gitforwindows.org/32-bit.html
[msys2]: https://www.msys2.org/docs/environments/

## Layout and related repositories

Installed MSYS POSIX tools live under `usr\`, native MinGW tools under
`mingw32\`, and Pacman metadata under `var\lib\pacman\`. Source checkouts
conventionally live under `usr\src\`.

- [git][]: Git source.
- [build-extra][]: MinGit packaging, including `make-file-list.sh` and
  `mingit\release.sh`.
- [MSYS2-packages][]: MSYS package recipes.
- [MINGW-packages][]: native MinGW package recipes.
- [automation][]: workflows and cross-repository contracts; read its root
  `AGENTS.md` before changing automation-facing behavior.
- [pacman-repo][]: published package metadata.
- [git-sdk-64][]: 64-bit counterpart and potential data reference.

[git]: https://github.com/git-for-windows/git
[build-extra]: https://github.com/git-for-windows/build-extra
[MSYS2-packages]: https://github.com/git-for-windows/MSYS2-packages
[MINGW-packages]: https://github.com/git-for-windows/MINGW-packages
[automation]:
  https://github.com/git-for-windows/git-for-windows-automation
[pacman-repo]: https://github.com/git-for-windows/pacman-repo
[git-sdk-64]: https://github.com/git-for-windows/git-sdk-64

## Scoped maintenance

Target remaining MinGit servicing, not broad SDK modernization.
Source fixes and normal package updates belong in the relevant source
or package repository, rather than binary patches to this snapshot.
Preserve automation dispatch and artifact-path contracts.

A direct CPU-independent data refresh can be appropriate when no MSYS
update is available in the `i686` package feed. Pin the donor's public
revision and verify that the data is genuinely architecture-independent.
Keep trust-source data and derived copies coherent, and validate the
result with the existing 32-bit tools.

Never substitute 64-bit executables, DLLs, or architecture-specific
metadata for their 32-bit counterparts. Do not invent an installed package
version for a manual data refresh.

For byte-for-byte synchronizations, preserve upstream formatting and
disclose generated-data hygiene exceptions. Keep unrelated changes
separate.
