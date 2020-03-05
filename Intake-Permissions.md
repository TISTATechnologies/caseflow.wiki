The Intake application includes the following
1. Intaking an Appeal, Higher-level Review, Supplemental Claim, RAMP Election, and RAMP refiling
1. Editing the issues on Decision Reviews
1. The queue for non-compensation or pension business lines
1. Seeing a job's detail page

Permissions for intake can be impacted by role, team, and user station.

# Mail Intake role
Users with the Mail Intake role can:
1. Create a new intake at `/intake`
1. Visit the edit page, for example at `/supplemental_claims/[uuid]/edit`
1. Add, remove and edit issues on the edit page

## Additional restrictions
**Appeal Intakes**
Only members of the BvaIntake (Case Reviews), or MailTeam organizations will be able to intake appeals. This work is still in development.

**Withdrawing issues**
In order to withdraw an issue, the user either needs to be at a regional office (their station is not NWQ or VACO), or they need to be a member of the BvaIntake (Case Reviews) organization.

# Admin Intake role
Users who are a System Admin, or have the Admin Intake role can do the same as a Mail Intake user, plus the following:
1. See the asyncable jobs page, restart jobs, or download a report
1. Seeing a job's details page
1. Viewing a non-compensation or pension organization's queue at `/decision_reviews/[organization_url]`

# Additional permissions
1. Members of a non-compensation or pension organization can also visit the organization's queue.
1. The user who submitted a job (such as by intaking a Supplemental Claim) can also view the job details page.