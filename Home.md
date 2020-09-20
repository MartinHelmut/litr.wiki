## Description

Litr (_Language independent task runner_), configure and then run any tasks you want. Define scripts, run executables or execute commands on your machine. Litr serves as an abstraction layer to combine different strategies into one tool.

## Primary goals

* Easy to set up
* Easy to use
* Fast

In general the tool needs to be _"as user friendly as possible"_, with pretty error reporting, helpful messages, uncomplicated setup.

## Vision

Here an example for installing the tool on a Mac:

```shell script
brew install litr
```

Here is a small "vision" of the tool showing the usage. Context is on a Mac, working on a C++ project with CMake.

```shell script
cd Projects/example
litr install
litr build --target Release
litr run
```

Or a short form:

```shell script
cd Projects/example
litr install, build --target Release, run
```
