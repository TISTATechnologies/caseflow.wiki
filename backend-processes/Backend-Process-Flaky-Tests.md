# [Process] Flaky Tests

| Issues | URL                                                    |
|--------| -------------------------------------------------------|
| Open   | [![Open Issues][open issues badge]][open issues]       |
| Closed | [![Closed Issues][closed issues badge]][closed issues] |

## Overview

This page describes Caseflow's definition of a flaky test, and the process for tracking
and fixing flaky tests.

## Definition

A "flaky test" is defined as any test that does not reliably pass. These are an issue because
a flaky test can randomly cause our test suite to fail, which can prevent PRs from getting
merged into master.

### A note on spelling

There are primarily two spellings of "flaky" that appear in our codebase:

  1. flaky
  2. flakey

To standardize, we have chosen to go with "flaky" because it seems to be the currently
accepted spelling when doing a Google search.

![Flaky Test Spelling from Google](images/FlakyTestSpelling.png)

## Process

## Additional Resources

- [Flaky Test Remedies](/Flakey-Test-Remedies)

[flaky test label]: https://img.shields.io/github/labels/department-of-veterans-affairs/caseflow/Flaky%20test
[open issues]: https://github.com/department-of-veterans-affairs/caseflow/labels/Flaky%20test
[open issues badge]: https://img.shields.io/github/issues/department-of-veterans-affairs/caseflow/Flaky%20test?color=orange&label=flaky%20test%20issues
[closed issues]: https://github.com/department-of-veterans-affairs/caseflow/issues?utf8=✓&q=is%3Aclosed+label%3A%22Flaky+test%22+
[closed issues badge]: https://img.shields.io/badge/flaky%20test%20issues-closed-green
