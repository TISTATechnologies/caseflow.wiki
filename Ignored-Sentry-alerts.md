Running list of Sentry alerts that can be ignored. This page can be updated and deleted once the alert notifications are removed.

## VBMS::DocumentTooBig, app/services/external_api/vbms_request.rb in block in call

Not actionable.

[Peter's msg](https://dsva.slack.com/archives/CHX8FMP28/p1576596892062800): any time you see a VBMS::DocumentTooBig  error from Sentry you can ignore. It’s a known issue I am working on. See https://github.com/department-of-veterans-affairs/caseflow/issues/10901

Examples
* https://sentry.ds.va.gov/department-of-veterans-affairs/caseflow/issues/7538/

## DuplicateOrgTask: app/models/task.rb in verify_org_task_unique

Examples
* https://sentry.ds.va.gov/department-of-veterans-affairs/caseflow/issues/7390/
* https://sentry.ds.va.gov/department-of-veterans-affairs/caseflow/issues/6856/

Error message: `Caseflow::Error::DuplicateOrgTask: Appeal XXXXX already has an open task of type ______Task assigned to ____. No action necessary`

Not actionable, so ignoring.
There's a ticket for this: [#13018](https://github.com/department-of-veterans-affairs/caseflow/issues/13018)

## RedistributedCase::CannotRedistribute: DistributedCase already exists
Consider adding code to prevent causing a Sentry alert if last VACOLS location is correct.
https://github.com/department-of-veterans-affairs/caseflow/wiki/Bat-Team#redistributedcasecannotredistribute-sentry-alert


