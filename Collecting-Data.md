Want to collect metrics and data that will help inform your work or your team's work to ultimately increase timely, accurate appeals decisions and improve the Veteran experience?

This page provides guidance on using our current set of tools to collect data.
Feel free to add examples or links to your use cases for others to bask in your awesomeness!

## Guidelines

#### Want to test or run data queries manually?

Many data and metrics needs can be fulfilled using queries to Caseflow's DB and/or VACOLS. Manually running these queries as [Rails Queries](#rails-queries) or [Metabase Queries](#metabase-queries) will provide the requested data at the current point in time. Depending on the metric and its use, teams can manually save or publish the data for others to review.
You'll want to know the database schemas, which are available at [Data-Architecture#schemas](https://github.com/department-of-veterans-affairs/caseflow/wiki/Data-Architecture#schemas) and [[VACOLS DB Schema]].

#### Want to run queries periodically?

Once tested and refined, the queries could be implemented as an automated daily or weekly [CaseflowJob](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/jobs/caseflow_job.rb) (which reports metrics to DataDog) or [ApplicationJob](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/jobs/application_job.rb) -- see [DataDog Custom Metrics](#datadog-custom-metrics). Both report runtime errors to Sentry.

#### Want to show a dashboard or timeline?

For webpage and service performance charts, check out the [NewRelic](#newrelic) and [Google Analytics](#google-analytics) sections below.

If your metric doesn't rely on when your query is run, then create a [dashboard in Metabase](https://www.metabase.com/docs/latest/users-guide/07-dashboards.html).

If your query result changes depending on when your query is run (such as the current number of Veterans who have a POA representative), then the query result needs to be recorded so it can be later visualized.
Create a [DataDog Custom Metrics](#datadog-custom-metrics) that gets fed to DataDog.  Within DataDog, you can then generate dashboards and timelines using your new metric.

If you save your query results in a database table (such as in our ETL or Redshift DBs), then the results can be queried at any time and charted using any tool like Metabase.

#### Want to create an alert or notification when a condition occurs?

Perhaps implementing your query as a free-form [Sentry Alert](#sentry-alerts) is appropriate.
Sentry provides charts of alert frequency and timeline, along with contextual data for each alert.
Ensure your Sentry alert provides an actionable message and who to contact for inquiries in case Bat Team comes across the alert.

#### Want to do data analytics?

Other needs for metrics and alerting require more analytics (such as those requiring data collection, prep, analysis, testing, and automation).
These should be treated as one-off, longer-term projects requiring specific clustering, pattern recognition, or anomaly detection tools suited to the data and goal.

#### Are current tools insufficient?

Start a conversation and discuss your needs.

## Tools Overview

Data query tools:

* [Metabase](https://www.metabase.com/docs/latest/getting-started.html) - web-based database query and dashboard tool
* Rails console - make queries using [Rails' Active Record Query Interface](https://guides.rubyonrails.org/active_record_querying.html)

Monitoring tools for webpage and service performance:

* [Datadog](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Datadog) - performance, load, and other SLAs, including interactions with third-party services
* [NewRelic](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/New-Relic) - performance of various transactions to get a better understand what users are actually experiencing
* [Google Analytics](https://analytics.google.com/analytics/web/#/report-home/a74789258w149439647p154348723) - source of information that could inform periodic review to inform UX iteration

Other monitoring tools to be aware of:

* [Caseflow Monitor](https://monitor.cf.ds.va.gov/) - high-level status for third-party services that Caseflow depends on
* [Sentry](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Sentry) - primarily for security and identification of bugs
* [Cloudwatch](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Cloudwatch-Logs) collects Rails logs from AWS instances and [Kibana](https://caseflow-kibana.va.gov/) for searching those logs
* [Nessus](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Nessus) - "security and vulnerability Scanner ... the machine is just a 'proxy' to our infrastructure for them to run the reports"

## Appeals Databases

Besides the data collected by monitoring tools, Caseflow has the following [Appeals Databases](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Appeals-Databases). [Data Architecture](https://github.com/department-of-veterans-affairs/caseflow/wiki/Data-Architecture) describes these databases using slightly different DB labeling.

| Appeals Database | Data Architecture's DB label | Description |
| --- | --- | --- |
| Caseflow prod | Caseflow transactional DB | a Postgres DB |
| Caseflow prod replica | Caseflow transactional replica | copy of the Caseflow prod |
| Caseflow prod ETL | Caseflow ODS DB | a Postgres DB using a denormalized schema |
| Caseflow prod Redshift | Redshift | NoSQL DB with data from Caseflow prod, Caseflow prod ETL, and VACOLS |
| VACOLS | VACOLS transactional DB | a Oracle DB at the VA data center|
| VACOLS replica | VACOLS copy DB | copy of VACOLS and hosted in AWS GovCloud |

**Caution**: Avoid submitting intensive queries to Caseflow prod and VACOLS to prevent distruptions to end-users and potentially modifying production data.
Use the replicas, ETL, or Redshift instead.


## Rails Queries

Use [Rails' Active Record Query Interface](https://guides.rubyonrails.org/active_record_querying.html) in the Rails console.

First, [ssm](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/SSM-and-Proxy) into the production environment and start the Rails console.

Then, make queries like so:
```ruby
# Query Caseflow prod
Appeal.count
Task.where(status: "on_hold").select(:type).distinct.pluck(:type)

# Query Caseflow ETL/ODS
ETL::Appeal.count
ETL::Appeal.select(:veteran_id).where(poa_participant_id: nil).distinct.count

# Query VACOLS
VACOLS::Case.count
VACOLS::Staff.where(svlj: %w[J A], sactive: "A").count
```

Note the SQL query printed after each execution as this can be useful in [Metabase Queries](#metabase-queries).

Also check out:

* [repositories classes](https://github.com/department-of-veterans-affairs/caseflow/tree/master/app/repositories)
* [Caseflow Rails models](https://github.com/department-of-veterans-affairs/caseflow/tree/master/app/models)
* [VACOLS Rails models](https://github.com/department-of-veterans-affairs/caseflow/tree/master/app/models/vacols)
* [VACOLS AppealRepository.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/repositories/appeal_repository.rb)
* [[VACOLS DB Schema]]

### Running SQL queries in Rails

In addition to using Rails' Active Record Query Interface, you can query using SQL within the Rails console.

First, get a `connection` to the desired database:
```ruby
connection = ActiveRecord::Base.connection # for Caseflow prod
connection = ETL::Record.connection        # for Caseflow ETL/ODS
connection = VACOLS::Record.connection     # for VACOLS
```

Then execute your SQL query:
```ruby
sql = "SELECT status, count(*) FROM appeals GROUP BY status ORDER BY status"
result = connection.execute(sql)
```

Here's a helper method for converting results to CSV for Postgres databases, such as Caseflow or ETL:
```ruby
def sql_to_csv(raw_conn, sql)
  output = []
  raw_conn.copy_data("COPY (#{sql.chomp(';')}) TO STDOUT WITH (FORMAT CSV, HEADER TRUE);") do
    while row = raw_conn.get_copy_data
      output << row
    end
  end
  output
end

connection = ActiveRecord::Base.connection
sql = "SELECT status, count(*) FROM tasks GROUP BY status ORDER BY status"
csv_output = sql_to_csv(connection.raw_connection, sql)
puts csv_output
```

And a similar helper for Oracle databases, such as VACOLS:
```ruby
def oracle_sql_to_csv(conn, sql)
  output = []
  result = conn.execute(sql)
  while r = result.fetch_hash
    output << r.values.join(',') + "\n"
  end
  output
end

connection = VACOLS::Record.connection
sql = "SELECT bfmpro, count(*) FROM brieff GROUP BY bfmpro ORDER BY bfmpro"
csv_output = oracle_sql_to_csv(connection, sql)
puts csv_output
```


## Metabase Queries

(Our Metabase instance is currently in development. When ready, it will provide access to Caseflow prod replica, Caseflow prod ETL, and Redshift.)

Let's say we want to answer: "How many veterans have a POA and how many are representing themselves?"
There may be many ways to get the same answer; we'll walk through one possible method in this section.

The Veteran and POA are both available in the [Appeal model](https://github.com/department-of-veterans-affairs/caseflow/blob/master/db/schema.rb#L104).
This info is also available in the [ETL Appeal model](https://github.com/department-of-veterans-affairs/caseflow/blob/master/db/etl/schema.rb#L44).
We'll run SQL queries against the Caseflow ETL database using the Metabase UI.
You can use Metabase's UI to construct your query without using SQL (as shown in [this video](https://youtu.be/Abza9SKoWPs?t=256)), but it's easier to explain this example using SQL. 

First, click on the "Write SQL" icon on the upper-right, and select "Caseflow ETL". Then run the following queries:

```sql
SELECT COUNT(*) FROM "appeals"
```
Returns 42,977 (AMA) appeals. This provides a good reference point and sanity check -- we shouldn't get numbers bigger than this.

```sql
SELECT COUNT(DISTINCT "appeals"."veteran_id") FROM "appeals"
```
Returns 39,816 unique Veterans. Why is this lower than the number of appeals? Probably because a Veteran may submit multiple appeals.

Let's check for a POA:

```sql
SELECT COUNT(DISTINCT "appeals"."veteran_id") FROM "appeals" WHERE "appeals"."poa_participant_id" IS NOT NULL
```
Returns 4,542 Veterans who have a POA.

```sql
SELECT COUNT(DISTINCT "appeals"."veteran_id") FROM "appeals" WHERE "appeals"."poa_participant_id" IS NULL
```
Returns 35,696 Veterans who do not have a POA.

Let's check if these numbers make sense:
```sql
SELECT 4542 + 35696
```
Returns 40,238 Veterans. But that doesn't match the 39,816 unique Veterans!
A possible reason is a Veteran used a POA for one appeal and didn't use a POA for another appeal.
Let's check this hypothesis:

```sql
SELECT count(*) from (
  SELECT DISTINCT "appeals"."veteran_id" FROM "appeals" WHERE "appeals"."poa_participant_id" IS NOT NULL
  intersect
  SELECT DISTINCT "appeals"."veteran_id" FROM "appeals" WHERE "appeals"."poa_participant_id" IS NULL
) as my_subquery
```
Returns 422 Veterans who have submitted appeals with and without a POA.

```sql
SELECT 4542 + 35696 - 422
```
Returns 39,816. Great!
You should make further queries to ensure the numbers are accurate,
and check with others to make sure you're interpreting the database schema appropriately.

If you're more comfortable in Rails, you could make the same queries in the Rails console as follows:
```ruby
ETL::Appeal.count
ETL::Appeal.select(:veteran_id).distinct.count
ETL::Appeal.select(:veteran_id).where.not(poa_participant_id: nil).distinct.count
ETL::Appeal.select(:veteran_id).where(poa_participant_id: nil).distinct.count
4542 + 35696
does_have=ETL::Appeal.select(:veteran_id).where.not(poa_participant_id: nil).distinct
not_have=ETL::Appeal.select(:veteran_id).where(poa_participant_id: nil).distinct
overlap=does_have.pluck(:veteran_id) & not_have.pluck(:veteran_id);
overlap.count
4542 + 35696 - 422
```


## DataDog Custom Metrics

Log metrics data from Ruby (and other languages) directly to [DataDog via DogStatsD](https://docs.datadoghq.com/integrations/ruby/)

* For examples, see subclasses of [caseflow_job.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/jobs/caseflow_job.rb), [data_dog_service.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/services/data_dog_service.rb),
  [example job](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/jobs/fetch_hearing_locations_for_veterans_job.rb#L89), and
  [metrics_service.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/services/metrics_service.rb).
* Your metric should appear in [DataDog monitors](https://app.datadoghq.com/monitors/13682314).

Another option is [Custom Metrics](https://docs.datadoghq.com/developers/metrics/) using a [Custom Agent Check](https://docs.datadoghq.com/developers/metrics/agent_metrics_submission). However, this requires updating `conf.d/` folder at the root of the Agent’s configuration directory and restarting the Agent.  Example of Caseflow's use of this: [Clock in sync with NTP](https://app.datadoghq.com/monitors/3159647)

## Sentry Alerts

[Caseflow's Sentry](https://sentry.ds.va.gov/organizations/department-of-veterans-affairs/activity/)
* For example uses of logging to Sentry, search our codebase for `Raven`.
* [How Sentry works](https://blog.sentry.io/2018/03/06/the-sentry-workflow)
  * "reporting can be completely automatic or you can choose to send specific errors."


## NewRelic

NewRelic charts for Caseflow:

* [Web transactions report](https://rpm.newrelic.com/accounts/1788458/applications/80608544/optimize/controller_report#compare=yesterday%2Clast_week%2Caverage_this_week&sort=2%2C1) and [Transactions](https://rpm.newrelic.com/accounts/1788458/applications/80608544/transactions)
* VACOLS and Postgres query performance: [Database report](https://rpm.newrelic.com/accounts/1788458/applications/80608544/optimize/database_report#compare=yesterday%2Clast_week%2Caverage_this_week&sort=2%2C1) and [Database activity](https://rpm.newrelic.com/accounts/1788458/applications/80608544/datastores#/overview/Postgres/drilldown?metric=Datastore%252Fstatement%252FPostgres%252FEndProductEstablishment%252Ffind&value=total_call_time_per_minute)
* [Background jobs performance](https://rpm.newrelic.com/accounts/1788458/applications/80608544/optimize/backgrounds_report#compare=yesterday%2Clast_week%2Caverage_this_week&sort=2%2C1)
* [External services performance](https://rpm.newrelic.com/accounts/1788458/applications/80608544/externals)
* [Service map](https://rpm.newrelic.com/accounts/1788458/service_maps?app_id=80608544)


## Google Analytics

Google Analytics charts for Caseflow:

* [Traffic analysis](https://analytics.google.com/analytics/web/#/report-home/a74789258w149439647p154348723)
* [Active User counts, pages visited, Active users per page](https://analytics.google.com/analytics/web/#/realtime/rt-content/a74789258w149439647p154348723/), [UI event counts](https://analytics.google.com/analytics/web/#/realtime/rt-event/a74789258w149439647p154348723/)
* [User behavior flow](https://analytics.google.com/analytics/web/#/report/content-engagement-flow/a74789258w149439647p154348723/)
* [Page load performance](https://analytics.google.com/analytics/web/#/report/content-site-speed-suggestions/a74789258w149439647p154348723/)
* [User events](https://analytics.google.com/analytics/web/#/report/content-event-overview/a74789258w149439647p154348723/overview-dimensionSummary.selectedGroup=visitors&overview-dimensionSummary.selectedDimension=analytics.eventAction)

