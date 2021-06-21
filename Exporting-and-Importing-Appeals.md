Want to replicate sanitized real cases in your dev or test environment?  If so, an initial implementation of this capability is in [PR #15976](https://github.com/department-of-veterans-affairs/caseflow/pull/15976). There's still more associated records (e.g., AttorneyCaseReview, EPEs, HLR, SC) and associated data from external sources (e.g., BGS, VACOLS) to include in the export, but it currently works for tasks, issues, and hearings -- see `SanitizedJsonConfiguration` for details.

As a developer or Bat Team member, you may want to recreate sanitized instances of prod data into your testing environment so that you can experiment with realistic data.
- The data can be imported as part of the setup for individual RSpec tests.
- The data can be manually imported into the dev DB in the Rails console.
- The data can be imported to be part of development environment's seed data so that it is available in everyone's dev and demo environments.

Example wins:
- Used the exporter to replicate an appeal locally to [investigate a duplicate task problem](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/174#issuecomment-806741114). The appeal can be immediately fixed in prod, while I diagnose the problem locally using an RSpec created in [PR #16154](https://github.com/department-of-veterans-affairs/caseflow/pull/16154).
- [[PROD FIX] Restore decision doc on dispatched appeal #16176](https://github.com/department-of-veterans-affairs/caseflow/pull/16176)
- [Replicate bug in production: Case Movement user cannot reassign task #16206](https://github.com/department-of-veterans-affairs/caseflow/pull/16206)
- [RSpec to replicate duplicate JudgeAssignTasks problem #16382](https://github.com/department-of-veterans-affairs/caseflow/pull/16382)


## Exporting

### Via the Browser

Courtesy of [PR #16310](https://github.com/department-of-veterans-affairs/caseflow/pull/16310#), an appeal can be exported using the browser by navigating to `/explain/appeals/<uuid>.json`, e.g., `http://localhost:3000/explain/appeals/31927be1-8447-44c4-ad66-8b73ae8bf401.json`. Review the sanitized JSON content to double-check there are no sensitive values, then save the file for importing.
Note: you must be logged in as a "System Admin" (see PR for details).

Navigating to `/explain/appeals/<uuid>` will provide other useful features. Clicking on the blue 'Help' text provides some explanation:
   - Append `?show_pii`to the URL like this: `http://localhost:3000/explain/appeals/31927be1-8447-44c4-ad66-8b73ae8bf401?show_pii` or click on the link
   - Customize task tree columns like this: `http://localhost:3000/explain/appeals/31927be1-8447-44c4-ad66-8b73ae8bf401?fields=id,status,updated_at,CLO_DATE` or click on the link for an example
   - Click on the `json` link to show the JSON file contents, which can then be examined for PII and then saved locally for importing. Examine the JSON to ensure that there is no PII or sensitive data -- [PII Handbook](https://github.com/department-of-veterans-affairs/appeals-team/blob/master/caseflow-team/0-how-we-work/pii-handbook.md).

(The URLs in the screenshots are obsolete -- `export` should be `explain`.)
Appeal type|Browser
---|---
AMA appeal | ![image](https://user-images.githubusercontent.com/55255674/112224053-c3ea6200-8bf8-11eb-903b-2ee5405a12a7.png)
Legacy appeal | ![image](https://user-images.githubusercontent.com/55255674/112227334-7d4b3680-8bfd-11eb-8ed5-d9f1b1a70df3.png)


### Via Rails console

```ruby
# Maximize the verbosity to see what the exporter is sanitizing
sje=SanitizedJsonExporter.new(appeal, verbosity: 5) 

# Save to a file that is accessible by a non-root user like /tmp
sje.save('/tmp/stuck-appeal-21.json', purpose: 'to diagnose stuck appeal')
```

Open the file and ensure that there is no PII or sensitive data -- [PII Handbook](https://github.com/department-of-veterans-affairs/appeals-team/blob/master/caseflow-team/0-how-we-work/pii-handbook.md).

Before disconnecting, make sure you have the instance ID. If you haven't already noted it, you can fetch it with `curl http://169.254.169.254/latest/meta-data/instance-id`.

Now, copy that file locally so it can be imported:
```bash
cd to/your/caseflow
INSTANCE=i-06b8441957026bb62
# you may need to mfa prior to this step
scp $INSTANCE:'/tmp/stuck-appeal-21.json' .
```

## Importing

In your local Rails console or RSpec:
```ruby
require "helpers/sanitized_json_configuration.rb"
require "helpers/sanitized_json_importer.rb"

...

# Maximize verbosity to see what the importer is doing
sji = SanitizedJsonImporter.from_file('stuck-appeal-21.json', verbosity: 5)
sji.import
```

Example: [this RSpec in PR #16154](https://github.com/department-of-veterans-affairs/caseflow/pull/16154/files#diff-32f8e77368b6c52e32f935a186df6cc0b7ed9c900e02b641aa0e4483ec935b8cR36)

## Including More Associated Records

To include more associated records in the exported JSON, modify `SanitizedJsonConfiguration` and possibly `SanitizationTransforms`.

1. Add the ActiveRecord class to the `@configuration` that enumerates the `sanitize_fields` to be transformed by `SanitizationTransforms` and the `retrieval` command to retrieve associates records of that class. Note that the retrieval commands are run according to the order listed in the `@configuration` hash.
2. For each field/column listed in `sanitize_fields`, ensure that one of the methods in `SanitizationTransforms` will return a non-nil value, which will be used as the new value to replace the original sensitive value in the exported JSON.  Note that the same original values  will be transformed to the same new value for consistency, except when `save_mapped_value?` returns `false`.
3. The `track_imported_ids` boolean tells the importer to track the new record `id`s as it is importing and creating records. This is useful when one record references another records using a polymorphic association. Note that `@reassociate_types` may also need to be updated.
4. For certain unique records or singletons, `find_existing_record` may need to be updated.
5. Add RSpec tests with records having non-nil values to ensure exporting and importing works.

