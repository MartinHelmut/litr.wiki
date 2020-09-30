This document aims to define the whole specification of the Litr configuration file.

## File

The configuration file format is [TOML](https://toml.io/en/). Valid are the following file names: `litr.toml` and `.litr.toml`.

## Sections

Sections are defined as [tables](https://toml.io/en/v1.0.0-rc.2#table).

### Commands

Define commands for execution. Table keyword used is `commands`. There are two ways to define a command, a short and a detailed form.

Valid command names are defined by `[A-Za-z_][A-Za-z0-9_-]*`, meaning they start with at least one letter or underscore (`A-Za-z_`) and can contain zero or more letters, underscore and/or hyphen (`A-Za-z0-9_-`).

#### Short command form

Every valid short command is a key/value combination under the commands section, where **key** is the command name and **value** the command description as [string](https://toml.io/en/v1.0.0-rc.2#string). Multiple commands can be defined and mixed with [detailed commands](#detailed-command-form).

**Definition:**

```
[commands]
<key> = "<string>"
```

**Example:**

```toml
[commands]
build = "cmake ..."
run = "start ./some/script"
```

#### Detailed command form

Detailed commands are defined as sub-table name with a specific set of options per command. The following options are defined:

* `script` - The actual script to run as [string](https://toml.io/en/v1.0.0-rc.2#string) or [array](https://toml.io/en/v1.0.0-rc.2#array) of strings for multiple commands
* `description` - A description that will appear when calling the help via `litr --help` as [string](https://toml.io/en/v1.0.0-rc.2#string).
* `example` - An example that will appear when calling the help via `litr --help` as [string](https://toml.io/en/v1.0.0-rc.2#string).
* `dir ` - A [string](https://toml.io/en/v1.0.0-rc.2#string) or [array](https://toml.io/en/v1.0.0-rc.2#array) of strings for multiple folders to run commands in. If defined the command will executed in all defined folders relative to the [configuration file](#file).
* `output` - **Not final.** For now only `"unchanged"` and `"silent"` are supported. Needs to be defined via [#6](https://github.com/krieselreihe/litr/issues/6)

The minimum requirement for a valid, long command is the `script` option.

**Definition:**

```
[commands.name]
script = "<string>" | [ "<string>", ... ]
description = "<string>"
example = "<string>"
dir = "<string>" | [ "<string>", ... ]
output = "default" | "silent"
```

**Example:**

```toml
[commands.build]
script = "cmake ..."
description = "Run the build script for a project"
example = """Possible
multi line string
for a usage example"""
dir = [ "src/java", "src/cpp" ]
output = "silent"
```

#### Sub commands

Sub commands are executed either **one, directly** or **all, in order of definition**, where the first command is the "root" command. Sub commands are defined as sub-tables of a command with all options as regular commands. If a sub command is defined, the root command does not need a script to execute, but the sub command does.

**Definition:**

```
[commands.root]
[commands.root.sub]
script = "<string>" | [ "<string>", ... ]
description = "<string>"
example = "<string>"
dir = "<string>" | [ "<string>", ... ]
output = "default" | "silent"
```

**Example 1:**

```toml
[commands.build]
script = "Run first"

[commands.build.cpp]
script = "Run second"

[commands.build.java]
script = "Run third"
```

**Example 2:**

```toml
[commands.build]

[commands.build.cpp]
script = "Run first"

[commands.build.java]
script = "Run second"
```

**Example 3:**

```toml
[commands.build.cpp]
script = "Run first"

[commands.build.java]
script = "Run second"
```

### Parameters

Define names to pass values to commands. Table keyword used is `params`.
