Some rules for writing migrations.

## Index creation should go in its own migration file

Because we turn transactions off for migrations that contain indexes, due to how long they can take to create in production, we must ensure that they finish successfully or they will block deployments and leave the database in a broken state.

In addition, we must set the `statement_timeout` to a long value.

Good example (but see below for simpler version):

```ruby
class ReferenceLegacyIssueInLegacyIssueOptins < ActiveRecord::Migration[5.1]
  disable_ddl_transaction!

  def change
    ActiveRecord::Base.connection.execute "SET statement_timeout = 1800000" # 30 minutes

    add_index :legacy_issue_optins, :legacy_issue_id, algorithm: :concurrently

  ensure
    # always restore the timeout value
    ActiveRecord::Base.connection.execute "SET statement_timeout = 30000" # 30 seconds
  end
end
```

To make this simple, use the [Caseflow::Migration](https://github.com/department-of-veterans-affairs/caseflow/pull/13082) class which handles all the timeouts for you:

```ruby
class ReferenceLegacyIssueInLegacyIssueOptins < Caseflow::Migration
  def change
    add_safe_index :legacy_issue_optins, :legacy_issue_id
  end
end
```