# [Process] Backend Performance Monitoring

## Overview

This page describes how to use [KCachegrind/QCachegrind](https://github.com/KDE/kcachegrind) to profile Caseflow in your developer environment.

## Setup

### macOS

The easiest way to setup QCachegrind on macOS is using the [Homebrew](https://formulae.brew.sh/formula/qcachegrind) package:

```bash
$ brew install qcachegrind
```

### Fedora

You can install KCachegrind on Fedora with dnf:

```bash
$ dnf install kcachegrind
```

### Ubuntu

(Untested)

You can install KCachegrind on Ubuntu with apt:

```bash
$ apt install kcachegrind
```

## Enabling Performance Profiling

Caseflow leverages the [ruby-prof gem](https://ruby-prof.github.io) to capture performance on a per-route basis.

Performance profiling can only be enabled in the dev environment. By default, Caseflow will not capture performance metrics unless you start the server with `PERFORMANCE_PROFILE=1`. *Note: the environment variable can be set to anything, since the server just checks if the environment variable is set*.

```bash
$ PERFORMANCE_PROFILE=1 make -f Makefile.example run-backend
```

Profiling data gets dumped into `./tmp/profile`. You'll see a bunch of files get created each time the application calls a backend route. The names of each file should reflect the route that was called and the time it was accessed:

![Screenshot of KCachegrind files with labeling](images/KCachegrind-Files.png)

## Output
