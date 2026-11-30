# Cangjie Programming Language Extension for Zed

In order to have features running correctly, the Cangjie environment must be activated in the Zed process.
The easiest option is to source your installation's `envsetup.sh` script in your shell's rc script:
```
// ~/.bashrc, ~/.zshrc, ...
// ...
. <path to Cangjie SDK>/envsetup.sh
```
You may also consider other alternatives by reading the [relevant part of the Zed docs](https://zed.dev/docs/environment#where-does-zed-get-its-environment-variables-from).

## Language server

The current LTS and STS releases of the Cangjie SDK contain a faulty language server (not strictly compliant to LSP spec but accepted by VSCode).
This extension does not work around this with third-party language servers or introduce a shim, but instead recommends finding a nightly release >1.3.0 from the releases on gitcode (TODO insert link), or wait for a later official release.

## Running and debugging unit tests and main function

Next to unit tests (using the standard `unittest` macros), you will find runnable buttons which will give you the option of either running, or debugging the test case.
The same is true for the `main` function in an executable project.

<img width="1179" height="641" alt="Screenshot From 2026-11-30 01-13-35" src="https://github.com/user-attachments/assets/68ec0b4d-d299-43f6-b67d-e91a5ac20bbd" />

**Requirements for runnable tasks (main func and unit test)**:
- `cjpm` usable from Zed tasks (see notice at top about activating environment)
- The root of the Zed workspace contains a `cjpm.toml` file (either package or workspace is fine)

> If you have a workspace which contains one or more `cjpm` projects in subdirectories, this is fine,
> you can just run `cjpm init --workspace` at the root of the Zed workspace.

**Requirements for debugging**:

GDB and CodeLLDB should work as debug adapters however there will be issues with name mangling, in particular affecting the debug console, inlay hints for runtime values, and stack frames view.

The Cangjie project is built on a fork of LLVM 15 which is bundled into the SDK, and the associated debug adapter is provided by this extension as `cjdb`. This however needs Python 11 installed, and on MacOS may also require setting `DYLD_FRAMEWORK_PATH` to point to that installation.



