## Introduction

Assertions defends that developers should not focus on anything other than development. Managing the project's files shouldn't require any thinking and building the software should be as simple as telling the machine to do it, without telling it how to do it.

#### Table of Contents
* [Introduction](#introduction)
* [The Proposal](#the-proposal)
* [The Implementation](#the-implementation)
    * [Active Help](#active-help)
    * [File Structure](#file-structure)
    * [Building](#building)
        * [Specific Targets](#specific-targets)
        * [As a Library](#as-a-library)
    * [Executing Tests](#executing-tests)
    * [External Dependencies](#external-dependencies)
        * [Installing or Uninstalling Dependencies](#installing-or-uninstalling-dependencies)
        * [Adding New Dependencies](#adding-new-dependencies)
        * [Removing Dependencies](#removing-dependencies)
    * [Naming your Project](#naming-your-project)

## The Proposal

In order for the user to not have to think at all, the project should offer tools so that the user is able to perform every action needed to manage the project with concise actions.

These tools should have self-contained documentation that automatically presents itself in any relevant situations (such as when the user makes a mistake, for example). The developer should not need to actively seek to learn anything, the tools should teach the developer as they make use of them.

In the following sections it will be shown how the Assertions C++ Project Manager puts this mindset into action.

## The Implementation

The Assertions C++ Project Manager decided on using bash scripts for its project management. The use of this technology is not a preference, (on Linux) bash scripts don't require any form of configuration or pre-installation, the developer is able to begin working on the project right away without the risk of having difficulties configuring anything.

There's no need to go to extremes and use it for everything like we did, though. One could simply use bash scripts (or anything else that's readily available) to launch programs written in another technology. The scripts would check if there are any unmet dependencies and automatically download and configure them for the user before launching the tools.

Of course this approach is not perfect. There is no platform independent way for achieving this, which means platform independent projects should settle for either requiring pre-configurations or maintaining different scripts for each platform. The later should not be difficult if using the scripts as pre-configuration tools (like previously recommended) and is the approach preferred by Assertions.

### Active Help

All of Assertions scripts implement an active help system, any mistake the user might make will cause the script to bring up relevant documentation which allows the user to correct the mistake right away.

Its not only about correcting mistakes, though, the scripts are also written with a flexible interface to try and allow for any possibly valid interaction (within reasonable limits, of course), which reduces the occurrence of mistakes in the first place. For that a few tactics are used:

* Single command policy: No action requires more than one command from the user. Eg: If the user wants to execute a test and the test needs to be build first then the test script will execute the build.
* Flexible paths: in any instance where the user may specify a file/directory path, the script will accept a combination of possible paths. Eg: ./test.sh accepts any path relative to the _tests_ folder or any path relative to the project's root, it also doesn't require file paths to contain .cpp suffixes but will still work if these are provided
* Fixed working directory: Executing scripts from different working directories does not affect the results of the scripts as they will always use absolute paths internally.

### File Structure

The framework applies a file structure that should suit all projects:
* _src/_
    * _main/_: all files with an entry point (main function). May contain nested directories
    * _objs/_: all files without an entry point (headers and files without a main function). May contain nested directories
* _tests/_: source for all your tests
* _project\_specific\_directories/_: a project specific directory, such as an images or configurations directory. Assertions recommends using the root of the project because this is the Working Directory for most, if not all, developers

When writing programs inside _src/main_ or _tests_ one can use include paths relative to _src/objs/_ as absolute paths:

```#include <customlib/header.h>``` will include the file _src/objs/customlib/header.h_

It's not possible to include paths like this in files inside _src/objs_, however, because that would cause issues when your project is included as a dependency in another project.

### Building

```
./build.sh
```

Just that, simple and clean. Release files will be built into _build/release_ while tests will be built into _build/tests_.

In order to clean the build you can use:
```
./build.sh clean
```

Note: if _src/main_ or _tests_ contains nested files, the final binaries will be generated as the relative paths to the files with the directory separators replaced with underscores. Eg: _tests/subdir/test.cpp_ will generate the binary _tests\_subdir\_test_

#### Specific Targets

```
./build.sh target [space separated list of targets]
```
Where a target is any file inside _src/main_ or _tests_.

Ease of use notes:
* Files don't need to be suffixed with .cpp. Eg: ```./build.sh target src/main/main tests/some_test```
* Files inside _src/main_ don't need the folder prefix. Eg: ```./build.sh target main```
* Files inside _tests_ always have to be prefixed with _tests/_. This is to avoid ambiguity between final release files and test files

#### As a Library

Open _CMakeLists.txt_ and change the values for BUILD_STATIC_LIBRARY and/or BUILD_SHARED_LIBRARY to ON/OFF.

Notes:
* Only the files inside _src/objs_ are built into the library
* There's currently no command to build only the library

### Executing Tests

```
./test.sh [LIST OF TESTS]
```

Where a test is any source file or folder inside _tests_, if no test target is specified then all tests will be executed. If the user specifies a folder then all tests inside the folder will be executed recursively (subfolders will be executed in the same manner).

Ease of use notes:
* Source files don't need to be suffixed with .cpp. Eg: ```./test.sh tests/some_test```
* The _tests/_ folder prefix is optional. Eg: ```./test.sh some_test```

### External Dependencies

The Assertions C++ Project Manager implements its own modular dependency manager, accessible through the script _dependencies.sh_. Because of its architecture, the usage will vary a little depending on the modules available, but remember there's an active help system in place, when in doubt just use the script how you think it should work.

You can learn more about the modular architecture and on how to write your own modules by checking the [Dependency Manager page](https://github.com/rockerbacon/assertions/wiki/Dependency-Manager)

#### Installing or Uninstalling Dependencies

```
./dependencies.sh install
./dependencies.sh clean
```

Generally you won't need to manually install dependencies because of the one command policy. Whenever a dependency installation is required it will be handled automatically. There's currently no command to uninstall dependencies individually, _clean_ will uninstall all dependencies.

#### Adding New Dependencies

```
./dependencies.sh add MODULE [MODULE ARGUMENTS]
```

Adding a new dependency to the project will vary from module to module, available modules and help on how to use them can be found with the commands:

```
./dependencies.sh add --help
./dependencies.sh add MODULE --help
```

#### Removing Dependencies

```
./dependencies.sh remove MODULE [DEPENDENCY IDENTIFICATIONS]
```

Removing a dependency will also vary from module to module, and you can get help in the same way you do when adding dependencies:

```
./dependencies.sh remove --help
./dependencies.sh remove MODULE --help
```

### Naming your Project

The project name is defined inside _CMakeLists.txt_ as ```project("name_for_the_project" CXX)```. Remember not to use spaces if you're building a library because that's the name that will be used to generate the library build.
