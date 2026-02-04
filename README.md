# testcppstaticlib

[![ci](https://github.com/MarkRakhmatov/testcppstaticlib/actions/workflows/ci.yml/badge.svg)](https://github.com/MarkRakhmatov/testcppstaticlib/actions/workflows/ci.yml)

## About testcppstaticlib
Test docs publishing

### By default:
* Warnings as errors
* clang-tidy and cppcheck static analysis
* [CPM](https://github.com/cpm-cmake/CPM.cmake) for dependencies

### It includes

* unit testing using [UT/μt](https://github.com/boost-ext/ut)
* fuzz testing using [fuzztest](https://github.com/google/fuzztest)
* tooling to verify consistent commits format inspired by [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)
* autocreation of [version](https://semver.org/) tags in main branch based on commits
* [Documentation](https://MarkRakhmatov.github.io/testcppstaticlib/) powered by [doxygen](https://www.doxygen.nl) and [doxygen-awesome-css
](https://github.com/jothepro/doxygen-awesome-css)

To build documentation install doxygen and set CMake variable testcppstaticlib_DOC.
If doxygen not found, set testcppstaticlib_DOXYGEN_SEARCH_PATHS to directory contaning doxygen binaries.
To publish documentation to Gitpub Pages, enable 'Deploy Pages' job in [CI](https://github.com/MarkRakhmatov/testcppstaticlib/blob/main/.github/workflows/ci.yml)
#### Commits format

1. API breaking change (will increment major version)
For example: removal of public interface parts after introducing new version of API
Please, provide short description with reasons and migration hints if needed
```
api: remove deprecated v1 API
api(parser): hide parser API from public interface
```

2. New feature or backward compatible API change (will increment major version)
```
feat: introduce parser v2 API
feat(parser): extend parser v2 API public interface
```

3. Fix of bug in existing logic
```
fix: bug with list parsing in v2 API
refactor(parser): reduce heap allocations in parser v2 API
```

### It requires

* cmake
* a compiler

### Platforms and compilers support matrix:

| | Windows | Ubuntu     |
|-------|-----|----------|
| MSVC |:heavy_check_mark: | |
| clang | | :heavy_check_mark: |
| gcc | | :heavy_check_mark: |

### Usage
#### CMake
To use testcppstaticlib library in cmake project:

```
CPMAddPackage("gh:MarkRakhmatov/testcppstaticlib@v0.1.0")
```

Link testcppstaticlib library to your target
```
target_link_libraries(your_target PRIVATE testcppstaticlib)
```

#### Examples
TODO: add code examples
