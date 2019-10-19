## Introduction

Assertions defends that developers should not focus on anything other than development. Managing the project's files shouldn't require any thinking and building the software should be as simple as telling the machine to do it, without telling it how to do it.

This page is entirely focused on how the Assertions C++ Framework manages its workflow, there are many ways to do project management right and showing how the framework does it should be enough to demonstrate Assertions' core values on the subject.

#### Table of Contents
* [Introduction](#introduction)
* [File Structure](#file-structure)
* [Building](#building)
    * [Specific Targets](#specific-targets)
    * [As a Library](#as-a-library)
* [Executing Tests](#executing-tests)
* [Naming your Project](#naming-your-project)

## File Structure

The framework applies a file structure that should suit all projects:
* _src/_
    * _main/_: all files with an entry point (main function). May contain nested directories
    * _objs/_: all files without an entry point (headers and files without a main function). May contain nested directories
* _tests/_: source for all your tests
* _project\_specific\_directories/_: a project specific directory, such as an images or configurations directory. Assertions recommends using the root of the project because this is the Working Directory for most, if not all, developers

When importing header files, one can use paths relative to _src/objs/_ as absolute paths:

```#include <customlib/header>``` will include the file _src/objs/customlib/header.hpp_

## Building

```
./build.sh
```

Just that, simple and clean. Release files will be built into _build/release_ while tests will be built into _build/tests_.

In order to clean the build you can use:
```
./build.sh clean
```

Note: if _src/main_ or _tests_ contains nested files, the final binaries will be generated as the relative paths to the files with the directory separators replaced by underscores. Eg: _tests/subdir/test.cpp_ will generate the binary _tests\_subdir\_test_

### Specific Targets

```
./build.sh target [space separated list of targets]
```
Where a target is any file inside the _src/main_ or _tests_.

Ease of use notes:
* Files don't need to be suffixed with .cpp. Eg: ```./build.sh target src/main/main tests/some_test```
* Files inside _src/main_ don't need the folder prefix. Eg: ```./build.sh target main```
* Files inside _tests_ always have to be prefixed with _tests/_. This is to avoid ambiguity between final release files and test files

### As a Library

Open _CMakeLists.txt_ and change the values for BUILD_STATIC_LIBRARY and/or BUILD_SHARED_LIBRARY to ON/OFF.

Notes:
* Only the files inside _src/objs_ are built into the library
* There's currently no command to build only the library

## Executing Tests

```
./test.sh [LIST OF TESTS]
```

Where a test is any source file or folder inside _tests_, if no test target is specified then all tests will be executed. If the user specifies a folder then all tests inside the folder will be executed recursively (subfolders will be executed in the same manner).

Ease of use notes:
* Source files don't need to be suffixed with .cpp. Eg: ```./test.sh tests/some_test```
* The _tests/_ folder prefix is optional. Eg: ```./test.sh some_test```

## Naming your Project

The project name is defined inside _CMakeLists.txt_ as ```project("name_for_the_project" CXX)```. Remember not to use spaces if you're building a library because that's the name that will be used to generate the library binary.
