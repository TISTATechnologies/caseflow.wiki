Also check out [[Flakey Test Remedies]].

## High level guidelines
- Keep tests fast. 
- Don't use the DB if you don't have to. 
- Prefer the FactoryBot `build_stubbed` method.
- Don't write a feature spec if you're not testing user-facing changes.
- Don't write a feature spec for every scenario.
- Don't rely on order in tests.
- Don't create more entries in the DB than necessary.

### Testing messages between objects
- Avoid `allow_any_instance_of` and `expect_any_instance_of`:
https://relishapp.com/rspec/rspec-mocks/docs/working-with-legacy-code/any-instance

### Controller tests

To avoid creating a new user, most controller specs that only require a user to be authenticated, but isn’t specifically testing authentication, we should be using 

```ruby
allow(controller).to receive(:verify_authentication).and_return(true)
```

as opposed to `User.authenticate!`
 
### Ordering in tests
It is not guaranteed that the order in which you create factories will be the same order in the result.

Examples:

- Testing that a DB query sorts results by `created_at` or some other timestamp. Don't assume that if you create 2 factories in the test, the first one will always come first. Instead, specify a specific timestamp for each factory to ensure the test will be idempotent.

- Testing that the JSON rendered by the controller has certain attributes for some of the entries. Don't assume that if you create multiple factories, the JSON will return them in the same order. Instead of doing something like this:
```ruby
create(:hearing)
create(:hearing)
hearings = JSON.parse(response.body)["hearings"]
expect(hearings[0]["judge_last_name"]).to eq "Smith"
```
do this instead:
```ruby
first_hearing = create(:hearing)
hearings = JSON.parse(response.body)["hearings"]
first_hearing_result = hearings.find { |hash| hash["id"] == first_hearing.id }
expect(first_hearing_result["judge_last_name"]).to eq "Smith"
```

## Caseflow conventions
### Tests that write to the DB
- If a test only needs Postgres, add `require "support/database_cleaner"` at the top of the file (below the frozen string comment). Additionally, tag each test that needs Postgres with the `:postgres` tag. For example, if all the tests in a file write to the DB, add the tag like so:
```ruby
RSpec.describe SomeController, :postgres do
...
end
```
If the spec type is specified, put the tag before the type hash:
```ruby
RSpec.describe SomeController, :postgres, type: :controller do
...
end
```
- If a test needs both Postgres and VACOLS, add `require "support/vacols_database_cleaner"` at the top of the file (below the frozen string comment). Additionally, tag each test that needs the DB with the `:all_dbs` tag.
- Avoid VACOLS if you can because it makes tests slower. Currently, we have several tests where the only need for VACOLS is to create the `staff` factory. If possible, prefer to stub out the logic you need. For example, if the only reason the staff is needed is to check a user's `vacols_roles`, you can stub that out by doing something like this: 
```ruby
allow(UserRepository).to receive(:user_info_from_vacols).with(user.css_id).and_return(roles: ["attorney"])
```
- If you're not sure if a test writes to the DB, or to which DB, run `rm log/test.log`, then run the test, then look for any `INSERT` statements in `test.log`.

### Use `aggregate_failures` metadata

Setup for tests occupies a significant amount of time in Caseflow. If you have a group of tests for a particular `subject`, you can use [`aggregate_failures`](https://relishapp.com/rspec/rspec-core/docs/expectation-framework-integration/aggregating-failures) to avoid the cost of redundant setup time:

This:

```ruby
it { expect(subject.status).to eq 200 }
it { expect(JSON.parse(subject.body)["veteran"]["email_address"]).to eq "test@test.com" }
it { expect(JSON.parse(subject.body)["veteran"]["full_name"]).to eq "Test User" }
```

can become:

```ruby
it "returns expected response", :aggregate_failures do
  expect(subject.status).to eq 200
  expect(JSON.parse(subject.body)["veteran"]["email_address"]).to eq "test@test.com"
  expect(JSON.parse(subject.body)["veteran"]["full_name"]).to eq "Test User"
end
```

The `test-prof` gem also has a [RuboCop that can automatically apply this pattern to some of our tests](https://test-prof.evilmartians.io/#/rubocop). You can enable this in your development environment by modifying the `.rubocop.yml` file as described. [Unfortunately, this can't be enabled in Code Climate because they do not allow installing of gems.](https://github.com/codeclimate/codeclimate-rubocop/issues/199)
 
## Factories
- Default factories should only contain the minimum amount of attributes required. Create new factories for different scenarios. If some attribute or association doesn't apply globally, don't set it on the default factory. 
- Don't create associations with a block in factories. Example:
```ruby
factory :task do
  appeal { create(:legacy_appeal, vacols_case: create(:case)) }
end
```
Instead, use the [documented way of setting up associations](https://github.com/thoughtbot/factory_bot/blob/master/GETTING_STARTED.md#associations):
```ruby
# This will use the `appeal` factory
factory :task do
  appeal
end
```
or if you want a different class and attributes for the association:
```ruby
factory :legacy_task do
  association :appeal, factory: :legacy_appeal
end
```
The problem with using `create` for associations in factories is it prevents the parent factory from being stubbed. For example, if we don't need to use the DB, we can use `build_stubbed(:task)`, but if the `task` factory defines the `appeal` association by creating a new appeal, calling `build_stubbed(:task)` will write to the DB. We can get around that by specifying a stubbed appeal: `build_stubbed(:task, appeal: build_stubbed(:appeal)` but that is more verbose than necessary. The default should be to easily allow stubbing factories along with their associations.

## Feature specs
### Don't write a separate feature spec for each scenario
If we're testing that errors are being sent to the frontend and displayed, we only need one feature test with a failure scenario. If there are multiple failing scenarios, those should be unit tests on the class that performs the validations.

Similarly, if we're testing a dropdown that gets populated with different values in different scenarios, we only need one feature test to make sure the dropdown appears. The logic for the other scenarios should be tested at the unit level.

### Patterns to avoid

  - Avoid using sleep in tests
  - Avoid using a Capybara waiting finder with a negative matcher like:

    ```ruby
    expect(page).not_to have_content("Missing Documents")
    ```

    The above code will try to find `"Missing Documents"` for the full timeout duration.

    Instead use a Capybara finder that will return immediately like:

    ```ruby
    expect(page.has_no_content?("Activity for")).to eq(true)
    ```