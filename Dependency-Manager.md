The Dependency Manager uses a modular architecture to work around the fact that C++ Libraries can have very different configuration processes between them.

Currently, the framework offers a limited set of modules but urges developers to contribute with more modules. To help ease the development process this page will attempt to explain how the Dependency Manager architecture and show how you can create your own modules.

## File Organization

* _external\_dependencies_: folder containing any content related to a dependency installation.
    * _include_: folder containing the dependencies' headers
    * _lib_: folder containing the dependencies' compiled libraries
    * _example_: a folder used exclusively by an example module
* _.assertions_
    * _dependency\_manager_
        * _add.sh_: script called when the user requests a new dependency to be added
        * _install.sh_: Dependency list, contains the installation process for all the project dependencies. This file is constructed as the user adds and removes dependencies and should not be edited manually
        * _remove.sh_: script called when the user requests a dependency to be removed
        * _modules_: folder containing all modules
            * _example_: an example module
                * _add\_help.txt_: help message displayed whenever the user needs help on how to add a new dependency using the module. See any from the available modules for guidance
                * _description.txt_: brief description of the module displayed when listing available modules. See any from the available modules for guidance
                * _install.sh_: script used to install a dependency given its needed arguments
                * _remove\_help.txt_: help message displayed whenever the user needs help on how to remove a dependency using the module. See any from the available modules for guidance
                * _remove.sh_: script used to remove a dependency given its identification

## Writing a Install Script

The install script installs all needed files for the dependency to work and freezes installation arguments. This script is called whenever a user tries to add a new dependency to the project, only if the dependency can be successfully installed on the local machine will it be added to the dependency list with the frozen arguments.

Remember to properly use the _external\_dependencies_ directory, there you'll have assurance that libraries are properly liked and headers are easily accessible, it is also there that you should put any temporary files and anything else which should not be added to the versioning system.

Always use absolute paths inside the script, the framework gives no guarantees on the working directory being used when the script is executed.

### Handling Errors

Whenever an error occurs the script should rollback any modifications to the _external\_dependencies_ directory (if any) , output a message describing what happened and exit with a value different from 0.

```bash
rollback_modifications () {
    # rollback operations here
}
if [ "$FILE_NAME" != "the correct file name" ]; then
    echo "Error: the file name was wrong"
    rollback_modifications
    exit 1
fi
```

### Freezing Arguments

Freezing arguments is extremely important to ensure dependencies are installed with the same arguments every time.

When a user adds a new dependency they are allowed to not pass all arguments, the module's script should decide if it's possible to infer that argument's value and if yes it should inform the _add.sh_ script so that this value will be used in all subsequent installations of the dependency. Informing the script is only necessary when there's a risk for the argument to not be inferred to the same value every time, otherwise the _add.sh_ script will freeze whichever arguments the user has passed and that will suffice.

Freezing arguments is done with a simple echo:

```bash
echo "Info: dependency configured: [argument list]"
```

The argument list should contain all arguments needed for a subsequent installation, whenever the dependency is installed again it will be done through the command:

```bash
module/install.sh [argument list]
```
