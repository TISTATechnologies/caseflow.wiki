# [Process] Flaky Tests

[![Open Issues][open issues badge]][open issues]
[![Closed Issues][closed issues badge]][closed issues]

## Overview

This page describes Caseflow's definition of a flaky test, and the process for tracking
and fixing flaky tests.

## Definition

A "flaky test" is defined as any test that does not reliably pass. Flaky tests are an issue
because they intermittently cause Caseflow's test suite to fail, which can prevent PRs from
getting merged into master.

### A note on spelling

![Flaky Test Spelling from Google](images/FlakyTestSpelling.png)

There are primarily two spellings of "flaky" that appear in our codebase:

  1. flaky
  2. flakey

To standardize, we have chosen to go with the spelling "flaky" because it is the accepted
spelling when doing a Google search.

## Process

### Overview

![Flaky Test Decision Tree](images/FlakyTestDecisionTree.png)
![Flaky Test Decision Tree](images/FlakyTestDecisionTree.svg)

### Identifying

You can identify a flaky test by running a test that failed in CircleCI in your local environment. If
the test failed in the test environment, but succeeds in your local environment, it is most likely a
flaky test. More generally, any test that does not consistently pass or fail is considered a flaky
test. Sometimes, running the test suite again can be used as a workaround if you need your build to
succeed urgently, but this isn't always reliable.

For a more thorough description of how to identify and debug a flaky test see the documentation here:
https://github.com/department-of-veterans-affairs/caseflow/wiki/Flakey-Test-Remedies#debugging-flakey-tests

### Tracking

#### Context

*Written on 2/19/2020*

We used to track flaky tests on a [single GitHub issue][old github tracking issue].
The advantages of this process was that it was very lightweight and allowed
developers to quickly and easily track flaky tests and search for them in a centralized place.
The downside was that it was difficult to integrate the work of fixing flaky tests into
the sprint planning process, so the work was not being tracked or prioritized.

While developing this new process for tracking flaky tests, we wanted to preserve both of the
advantages of the old process, while also allowing sprint teams to easily find, estimate, and
incorporate fixing flaky tests into their sprint planning processes.

See the [notes from the backend workgroup discussion on 2/18/2020][notes from backend workgroup discussion].

#### Create Issue

When you encounter a flaky test, *check if there is an open flaky test ticket with the same error message*. If
there is not, create a new issue in GitHub using the "Flaky test task" template.

![Flaky Test Task GitHub Issue Option](images/FlakyTestTask.png)

Fill out the issue template, and make note of the error message and provide a link to the CircleCI build that is
failing.

If a CircleCI build is failing from multiple untracked flaky tests, create a separate ticket for each unless they
are failing from the same underlying issue. It can be challenging to determine if multiple issues are failing due to the
same underlying issue, so creating multiple tickets is appropriate for most cases. The issue template has a section where
you can document that the flaky tests might be related.

Tag the issue with the labels: ![Flaky Test Label][flaky test label] ![Tech Improvement Label][tech improvement label]
if they are not tagged by the template.

[Example of a GitHub issue for a flaky test][example pr for a flaky test]

### Integrate Work into Sprint

Tech leads for each sprint should aim to include flaky test tickets during sprint planning, and treat them separately
from tech improvement tickets.

Each ticket should be estimated and timeboxed.

### Can't Resolve in Allotted Time

If the developer hasn't made any progress on the ticket in the allotted time, they should mark the flaking tests in the
test suite as skipped, and create a follow up issue and check the appropriate check box for
`Has the test already been skipped in the code?`.

![Skipped Flaky Test Box Checked](images/FlakyTestSkipped.png)

[Example of a PR to skip flaking tests][example pr for skipped test]

## Additional Resources

- [Flaky Test Remedies](Flakey-Test-Remedies)

[flaky test label]: https://img.shields.io/github/labels/department-of-veterans-affairs/caseflow/Flaky%20test
[tech improvement label]: https://img.shields.io/github/labels/department-of-veterans-affairs/caseflow/tech-improvement
[open issues]: https://github.com/department-of-veterans-affairs/caseflow/labels/Flaky%20test
[open issues badge]: https://img.shields.io/github/issues/department-of-veterans-affairs/caseflow/Flaky%20test?color=orange&label=flaky%20test%20issues
[closed issues]: https://github.com/department-of-veterans-affairs/caseflow/issues?utf8=✓&q=is%3Aclosed+label%3A%22Flaky+test%22+
[closed issues badge]: https://img.shields.io/badge/flaky%20test%20issues-closed-green
[old github tracking issue]: https://github.com/department-of-veterans-affairs/caseflow/issues/10516
[notes from backend workgroup discussion]: https://docs.google.com/document/d/1TvDnY0JQ8T1TK1ccYUhC3o_gVF17xMEihIQekY1IhEo/edit?usp=sharing
[example pr for a flaky test]: https://github.com/department-of-veterans-affairs/caseflow/issues/13454
[example pr for skipped test]: https://github.com/department-of-veterans-affairs/caseflow/pull/12199
