# [Process] Backend Performance Monitoring

## Overview

| Owner  | Date      |
| ------ | --------- |
| Ferris | 6/25/2020 |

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

Performance profiling can only be enabled in the dev environment. Caseflow will only capture performance metrics if you start the server with `PERFORMANCE_PROFILE=1`. *Note: the environment variable can be set to anything, since the server just checks if the environment variable is set*.

```bash
$ PERFORMANCE_PROFILE=1 make -f Makefile.example run-backend
```

Profiling data gets dumped into `./tmp/profile`. You'll see a bunch of files get created each time the application calls a backend route. The names of each file should reflect the route that was called and the time it was accessed:

![Screenshot of KCachegrind files with labeling](images/KCachegrind-Files.png)

## Output

### General Approach

When you open a data profile in KCachegrind, you should see something like this:

![Screenshot of KCachegrind after opening a data profile file](images/KCachegrind-Overview.png)

Ensure that you have "Relative" toggled, which shows the time in each function relative to the total time. Occasionally you'll see functions that show that their relative time exceeds 100%, which I think is a side-effect of how threaded functions are captured. I will generally ignore these since they have rarely been useful for me.

The best place to start is usually by trying to find the controller function that corresponds to the route you're profiling. Because the relative time represents the cumulative time of a function, the controller function is usually among the top records in the list:

![Screenshot of controller function selected in KCachegrind](images/KCachegrind-Controller-Function.png)

When you find the controller function, you can drill into the functions that it calls, and look for any bottlenecks by looking at the relative time for each function. One example that I've run into is finding places where a good chunk of time is spent in the serializer code. I've traced that down to the serializer causing different pieces of associated data to be loaded. Focusing the serializer down to only what is needed by the frontend is a good way to optimize cases where you run into that.

### External Services

In many cases, slow performance in production can be traced to slowness in external systems (e.g. VACOLS). If you suspect an external service is the culprit behind any slow routes in Caseflow, a good place to start is by confirming that in New Relic.

While it's difficult to replicate the slowness of external services in your development environment, you can use KCachegrind to identify places where BGS calls are happening, and figure out if a specific route is calling BGS too many times.

### Common Gotchas

  * Performance in Caseflow isn't that consistent. I've run into cases where I think something is causing the issue, but there's no evidence in the code that suggests that it *should* be an issue. If you run into that, sometimes the best approach is to generate a new profile. Also, this could also be an indicator that the slowness is being caused by an external system.

## Examples

Here are some PRs that have used this technique to diagnose bottlenecks in the application:

  * [PR to improve performance of scheduled veterans page](https://github.com/department-of-veterans-affairs/caseflow/pull/13668)
  * [PR to improve performance of hearing days index](https://github.com/department-of-veterans-affairs/caseflow/pull/12084)
  * [PR to improve performance of most recently held hearing route](https://github.com/department-of-veterans-affairs/caseflow/pull/12090)
  * [PR to improve performance of daily docket](https://github.com/department-of-veterans-affairs/caseflow/pull/14594)
