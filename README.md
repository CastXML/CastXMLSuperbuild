# CastXML Superbuild

[![CI](https://github.com/CastXML/CastXMLSuperbuild/actions/workflows/ci.yml/badge.svg)](https://github.com/CastXML/CastXMLSuperbuild/actions/workflows/ci.yml)

This builds [CastXML](https://github.com/CastXML/CastXML) and its
dependencies (LLVM/Clang) with CMake\'s
[ExternalProject](http://www.cmake.org/cmake/help/git-master/module/ExternalProject.html)
module. It is a cross-platform way to build CastXML.

This can be built like any other [CMake](http://cmake.org) project. For
example:

    git clone https://github.com/CastXML/CastXMLSuperbuild.git
    mkdir CastXMLSuperbuild-build
    cd CastXMLSuperbuild-build
    cmake -GNinja ../CastXMLSuperbuild
    ninja

This requires [ninja](https://ninja-build.org/), which comes with recent
Visual Studio on Windows, can be installed on macOS with `brew install ninja`,
and can be installed with the `ninja-build` package in most Linux package
managers.

The resulting `castxml` executable will be located at
*CastXMLSuperbuild-build/castxml/bin/castxml*.

The resulting binary builds for Linux, Mac OSX, and Windows [are
available
here](https://github.com/CastXML/CastXMLSuperbuild/releases).

## Release tags

Release tags name what the binaries were built from:

- `vMAJOR.MINOR.PATCH` (for example `v0.8.0`) builds exactly that CastXML
  release. Pin to this form when you need a specific CastXML version.
- `vYYYY.MM.DD` (for example `v2026.01.30`) builds CastXML `master` as of
  that date.

Pushing either form of tag runs the Release workflow, which attaches the
binaries and `SHA256SUMS.txt` to a draft release.
