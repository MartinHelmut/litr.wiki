# Setup

This section is a hypothetical description of setting up commands and parameters for litr. For now the example configuration format is [TOML](https://github.com/toml-lang/toml), this may change in the future.

## Commands

```toml
# Short form
[commands]
install = "some install script"

# Long form
[commands.install]
script = "some install script"
description = "A nice description here"
```

## Parameters

```toml
# Short form
[param]
target = "Define a build target, nice description"

# Long form
[param.target]
shortcut = "t"
description = "Define a build target, nice description"
type = "string"
```

## Example

To drive this by example, this repository itself is taken as one to show how litr can be utilized.

```toml
# litr.toml
[commands]
install = "git clone --recurse-submodules -j8 git@github.com:krieselreihe/litr.git"
update = "git pull && git submodule update --init"
build = [
  "cmake -GNinja -DDEBUG=1 -DCMAKE_BUILD_TYPE=${pascal_case(target)} --build build/${target}",
  "ninja -C build/${target}"
]
run = "./build/${target}/litr/client/Client"

[param.target]
shortcut = "t"
description = "Define the build target"
type = ["debug", "release"]
```

Usage:

```shell script
# Set the target, build and then run the application
litr --target=debug build, run
```