## Support Issue Workflow

### Locate the appeal
* The URL format for queue is `https://appeals.cf.ds.va.gov/queue/appeals/<vacols_id or appeal_uuid>`
* Find an AMA appeal
  * Given appeal uuid: `Appeal.find_by(uuid: "b6a684f8-37f0-4856-a0ec-426d138545f6")`
  * Given a docket number for an AMA appeal, it is in the format `#{receipt_date.strftime('%y%m%d')}-#{id}` 
(see `def docket_number in appeal.rb`), so just use the `id` number after the hyphen to grab the appeal: `Appeal.find(id)`
* Find a Legacy appeal
  * Given docket number:
```ruby
docket_number = "1853273A"
vacols_id = VACOLS::Folder.find_by(tinum: docket_number).ticknum
appeal = LegacyAppeal.find_by(vacols_id: vacols_id)
```

### Search for existing solutions
* [[Bat Team]] wiki page
* Search Slack messages
* Previous Bat Team journals on [Bat Team handoffs page](https://github.com/department-of-veterans-affairs/appeals-team/wiki/Bat-Team-handoffs)
* Existing GitHub issues

## Sentry Alert Workflow

### Search for existing solutions
See "Search for existing solutions" above.

### Creating a GitHub issue/ticket
* See [[Bat Team#github-issue-creation]] wiki page

