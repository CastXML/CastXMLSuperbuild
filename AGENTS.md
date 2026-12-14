# AGENTS.md

This file provides guidance to coding agents working in this repository.

CastXMLSuperbuild builds CastXML and the LLVM/Clang it needs with CMake
ExternalProject, and publishes prebuilt binaries as GitHub releases. ITK
downloads those binaries. Three jobs come up repeatedly: update the Clang
version, update the CastXML version, and cut a release. Each is described
below, with the checks that confirm it worked.

## Layout

- `CMakeLists.txt`: pins LLVM (`llvm_version`, `llvm_project_sha256`) and
  CastXML (`CastXML_GIT_TAG`).
- `.github/workflows/ci.yml`: pull request build and test on Linux, macOS,
  and Windows.
- `.github/workflows/release.yml`: builds the release assets and creates a
  draft release.
- `manylinux-build.sh`, `manylinux-internal.sh`: manual manylinux builds
  outside CI.
- `README.md`: user-facing build and tag documentation.

There is no `.pre-commit-config.yaml`; no pre-commit gate applies.

## Rules for agents

1. Open no pull request, push no tag, and publish no release without the
   user's explicit request for that action. Pull requests are drafts.
2. Never publish a release. The workflow creates a draft; the user
   publishes it after the checks below.
3. Never change a tag after it is pushed. If a tag is wrong, say so and
   let the user decide; a moved tag changes what downstream pins hash.
4. Commit subjects use a prefix: `ENH:`, `BUG:`, `COMP:`, `DOC:`, or
   `STYLE:`. Bodies explain why, not what. Add no AI trailers.
5. Report files by full absolute path.

## Build and test locally

```bash
cmake -GNinja -S CastXMLSuperbuild -B CastXMLSuperbuild-build
ninja -C CastXMLSuperbuild-build
cd CastXMLSuperbuild-build/castxml-prefix/src/castxml-build
ctest --output-on-failure -LE LargeStackRequired
```

A full build took about 12 minutes on an Apple silicon laptop. The CastXML
test suite had 5241 tests when it last passed, so a large drop in the count
means a test directory was skipped. `LargeStackRequired` tests are excluded
in CI as well.

The result is `CastXMLSuperbuild-build/castxml/bin/castxml`. Check it:

```bash
castxml --version        # prints the CastXML and clang versions
otool -L castxml         # macOS: only libSystem and libc++ may appear
ldd castxml              # Linux: read the list; expect system libraries only
```

A Homebrew `libzstd` entry on macOS makes the binary fail on machines
without Homebrew (issue #77). The LLVM options `LLVM_ENABLE_ZSTD=OFF`,
`LLVM_ENABLE_ZLIB=OFF`, and `LLVM_ENABLE_TERMINFO=OFF` prevent it; keep
them when changing the LLVM block.

## Update the Clang (LLVM) version

1. Pick the release. Confirm CastXML at the revision you will pin builds
   with it (check CastXML's documentation and CI for the Clang versions it
   supports). If unsure, build and run the tests before proposing the bump.
2. Set `llvm_version` in `CMakeLists.txt`.
3. Set `llvm_project_sha256` to the SHA256 of
   `llvm-project-${llvm_version}.src.tar.xz`:

   ```bash
   gh api repos/llvm/llvm-project/releases/tags/llvmorg-<VERSION> \
     --jq '.assets[]|select(.name=="llvm-project-<VERSION>.src.tar.xz")|.digest'
   ```

   The value is prefixed `sha256:`; drop the prefix. Cross-check by
   downloading the file and running `shasum -a 256`.
4. LLVM 23 and later publish only the monolithic source tarball, so the
   `llvm-project` step downloads it once and the `llvm` and `clang` steps
   use its `llvm/` and `clang/` directories. Earlier releases (see tag
   `v2026.01.30`) used separate `llvm-`, `clang-`, `cmake-`, and
   `third-party-` tarballs with one hash each. If a future release splits
   them again, restore that layout.
5. Build and test locally, then run the binary checks above.

## Update the CastXML version

CastXML is pinned by commit in `CastXML_GIT_TAG`. Two kinds of pin exist,
and the release tag name must say which one was used (see Tags).

For a CastXML release, pin the commit the release tag points to. A tag
such as `v0.8.0` is annotated, so `git ls-remote` lists two lines; use the
peeled one ending in `^{}`:

```bash
git ls-remote https://github.com/CastXML/CastXML \
  'refs/tags/v0.8.0' 'refs/tags/v0.8.0^{}'
```

For CastXML `master`, pin the current head commit:

```bash
git ls-remote https://github.com/CastXML/CastXML refs/heads/master
```

Then build, test, and run `castxml --version`; the reported version should
match what you pinned.

## Tags

| Tag | Meaning |
|---|---|
| `vMAJOR.MINOR.PATCH`, for example `v0.8.0` | Built from exactly that CastXML release |
| `vYYYY.MM.DD`, for example `v2026.01.30` | Built from CastXML `master` as of that date |

Choose the form from what `CastXML_GIT_TAG` pins. Do not push a tag until
the pin merged to `master` and the user has said which form to use; the
release workflow starts on any `v*` tag and cannot be undone cleanly.

## Cut a release

1. Merge the pin change to `master` through a reviewed pull request.
2. With the user's go-ahead, tag the merge commit and push the tag:

   ```bash
   git tag -a v0.8.0 -m "CastXMLSuperbuild v0.8.0" <merge-commit>
   git push upstream v0.8.0
   ```
3. The Release workflow builds five assets and attaches them, with
   `SHA256SUMS.txt`, to a draft release. The v0.8.0 run took about four and
   a half hours; `macos-15-intel` is the slowest and can wait for a runner.
   If one job fails, re-run only that job; the release job starts when all
   succeed.

   | Asset | Platform |
   |---|---|
   | `castxml-alma-linux-8-x86_64.tar.gz` | manylinux_2_28, x86-64 |
   | `castxml-alma-linux-8-arm-aarch64.tar.gz` | manylinux_2_28, aarch64 |
   | `castxml-windows-win11-amd64.zip` | Windows, MSVC |
   | `castxml-macos-15-intel-x86_64.tar.gz` | macOS Intel |
   | `castxml-macos-15-arm64.tar.gz` | macOS Apple silicon |
4. Verify the draft before the user publishes it:

   ```bash
   gh release download <TAG> --repo CastXML/CastXMLSuperbuild --dir <EMPTY_DIR>
   (cd <EMPTY_DIR> && shasum -a 256 -c SHA256SUMS.txt)
   ```

   Extract the macOS arm64 asset, run `castxml --version`, run
   `otool -L` on it, and convert a small C++ file with
   `castxml --castxml-gccxml -x c++ --castxml-cc-gnu c++ -o t.xml t.cxx`.
5. Write the release notes (next section) and give them to the user.
6. The user publishes. Until then the asset URLs return 404 and a draft's
   page shows an `untagged-...` address, so nothing downstream can use it.
   Confirm with
   `curl -sIL -o /dev/null -w '%{http_code}' <asset URL>` (expect 200).

## Release notes

Put a "What's changed" section in the release description:

```markdown
## What's changed

- Update CastXML to <vX.Y.Z or master date> (commit `<sha>`) and
  LLVM/Clang from <old> to <new> (#<pull request>).
- <One line for each other change since the previous release.>

### Tag scheme

- `vMAJOR.MINOR.PATCH` pins an exact CastXML release.
- `vYYYY.MM.DD` pins the CastXML `master` branch as of that date.

### Assets and SHA256

| Asset | SHA256 |
|---|---|
| `castxml-alma-linux-8-x86_64.tar.gz` | `<hash>` |
| ... one row for each of the five assets ... | |

**Full Changelog**: https://github.com/CastXML/CastXMLSuperbuild/compare/<previous tag>...<tag>
```

List the commits with
`git log --format='%h %s' <previous tag>..<tag>`. Take hashes from
`SHA256SUMS.txt`, never from memory. Apply the text with
`gh release edit <TAG> --notes-file <file>` only when the user asks.

## Update ITK after a release

ITK pins these binaries in `Wrapping/Generators/CastXML/CMakeLists.txt`.
Open that change only after the release is public, because ITK CI
downloads the assets.

- `_castxml_version`: the tag without the leading `v`, for example `0.8.0`.
  The download URLs are built as
  `https://github.com/CastXML/CastXMLSuperbuild/releases/download/v${_castxml_version}/<asset>`.
- `_castxml_git_tag`: the CastXML commit that `CastXML_GIT_TAG` pinned.
- Five `_castxml_hash` values, in this order: Linux x86-64, Linux
  aarch64, Windows, macOS Intel, macOS arm64. Each equals the asset's
  line in `SHA256SUMS.txt`.
- The pixi CI environment (`pyproject.toml` and `pixi.lock`) pins a
  `castxml` conda package range; keep it consistent with the new version.

After editing, confirm each hash against a fresh download of the public
asset, not against the draft.

## Pitfalls seen before

- Tag pushed before the tag scheme was agreed: the tag had to be deleted,
  its workflow run cancelled, and the correct tag pushed.
- A draft release is not downloadable. Pinning ITK to it makes ITK CI fail
  with a 404.
- `git ls-remote` on an annotated tag prints the tag object first; pinning
  that SHA instead of the peeled commit builds the wrong thing or fails.
- The `ci.yml` matrix includes Ubuntu runners that the release workflow
  does not build. A green `ci.yml` does not mean every asset builds; the
  Release workflow is the check for the five shipped assets (run it with
  `workflow_dispatch` to build without creating a release).
