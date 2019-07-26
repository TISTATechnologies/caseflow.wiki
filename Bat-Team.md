## Frequently Asked Questions

#### Slack channels we monitor

* [ ] #appeals-app-alerts
* [ ] #appeals-certification
* [ ] #appeals-demo
* [ ] #appeals-dep-status
* [ ] #appeals-dispatch
* [ ] #appeals-efolder
* [ ] #appeals-hearings
* [ ] #appeals-idt
* [ ] #appeals-intake-alerts
* [ ] #appeals-queue-alerts
* [ ] #appeals-reader

#### If VBMS API is throwing an error, whom do I contact?
Use `#caseflow-vbms-dev` channel to post the error in question. Provide error GUID. Example can be found [here](https://dsva.slack.com/archives/CK466V65V/p1561997500004300)

#### If I have a question about VACOLS.
* Take a look at [VACOLS database tables](https://github.com/department-of-veterans-affairs/appeals-pm/blob/master/VA%20Tech%20System%20Documentation/VACOLS/VACOLS%20Database%20Tables.csv)
* If this question cannot be answered by the Caseflow team, create a Github issue in `dsva-vacols` [repo](https://github.com/department-of-veterans-affairs/dsva-vacols/issues)

#### If I receive a support issue regarding Dispatch claim being "stuck".
1. Look for a Sentry error in `#appeals-dispatch` channel.
1. If the error is related to `AASM::InvalidTransition`, that means the state transition is invalid.
1. Find the associated dispatch task in the `dispatch_tasks` table.
1. Choose the appropriate state for the task by referencing the `aasm` machine in `Dispatch::Task` model and update the task manually using production console.
1. Example of a similar problem can be found [here](https://dsva.slack.com/archives/CHX8FMP28/p1561996067122700).
