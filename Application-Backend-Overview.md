_This page was initially assembled for an overview session with new engineers coming on board. It almost certainly touches on material covered elsewhere. Please feel free to edit, add links, etc. and make this a living document._

The presentation asked us to focus on:

> Explore how the application handles requests, patterns in the Rails app, gems used, and so on.

## Overview
"Caseflow" refers generally to our contract/project, and also specifically to the Caseflow application (in whose wiki this document is located). Caseflow, which formerly went by the name "Certification", is a Ruby on Rails application. We are currently running Rails 5 (with aspirations to upgrade to Rails 6) on Ruby 2.7.

The application runs on AWS GovCloud. The private appeals-deployment repository has [more information](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Webserver-Architecture) on the web stack, but fundamentally, we use puma as a multi-threaded application server, running in an ASG behind a load balancer. We also use [shoryuken](https://github.com/ruby-shoryuken/shoryuken) for processing background jobs asynchronously.

We maintain our own database in Postgres (on Aurora), and also make use of Redis for storing/caching certain information.

Core to Caseflow's function is interaction with other systems. Some of the more significant ones include:
* [VACOLS](https://github.com/department-of-veterans-affairs/dsva-vacols/), which is the source of truth for legacy appeals. We have read-write access to its Oracle database. N.B. that the database is on the other side of the country, so n+1 queries are extremely detrimental.
* BGS, the VA's Benefits Gateway Services. It presents a SOAP interface. We have developed [the ruby-bgs gem](https://github.com/department-of-veterans-affairs/ruby-bgs) for interacting with it.
* VBMS, the Veteran Benefits Management System. It also has a SOAP API, and we developed the [connect_vbms](https://github.com/department-of-veterans-affairs/connect_vbms) gem for interacting with it.
* [eFolder Express](https://github.com/department-of-veterans-affairs/caseflow-efolder/), which we also maintain.

eFolder is maintained and deployed like Caseflow, but sees little new development. Its primary purpose for end users is to allow them to download a .zip file of all a Veteran's documents; formerly, users had to individually download potentially hundreds. Two notes:

* Caseflow makes a large number of API requests to eFolder for operations around Veteran documents
* The login page for Caseflow is actually on eFolder.

Caseflow and eFolder are separate applications, but are somewhat interconnected and are both Rails apps we maintain.

## "gems used, and so on"

[RubyGems](https://rubygems.org/) is analogous to Perl's CPAN or Node's npm: it's the central source for ruby plugins/libraries.

In Ruby, [Gemfile](https://github.com/department-of-veterans-affairs/caseflow/blob/master/Gemfile) is a list of gems required by the application. Environment-specific groups can be assembled, e.g., stuff to only run in development.

We use [Bundler](https://bundler.io/) to manage local, per-project sets of gems. (Rather than using a system-wide installation.) (Think virtualenv for Python, kinda.) N.B. that (1) Bundler is, itself, a gem, and (2) The gem is called bundle*r*, but the command line tools are `bundle ...`.

After running `bundle install` or `bundle update` locally, [Gemfile.lock](https://github.com/department-of-veterans-affairs/caseflow/blob/master/Gemfile.lock) is written, articulating exact versions and the dependencies between packages.

## Rails-isms

Rails is an (IMHO) fairly easy-to-use framework built on top of Ruby.

The [Rails Doctrine](https://rubyonrails.org/doctrine/) consists of nine items (there will not be a quiz), but if I had to sum up Rails in a nutshell, I'd say:
* Rails is big on convention over configuration. Your production config goes in `config/environments/production.rb`; it just does.
* Code can be beautiful. It should at least be readable. (Rails says "Optimize for programmer happiness")
* Lots of magic via metaprogramming. `2.weeks.ago` is a real thing. [method_missing](https://www.leighhalliday.com/ruby-metaprogramming-method-missing) is powerful magic.

[ActiveRecord](https://guides.rubyonrails.org/active_record_basics.html) is the default (and ubiquitous) ORM for Rails. It allows us to write expressive code without building out lots of boilerplate in our models.

```ruby
[1] pry(main)> User.last
[2021-12-07 12:28:01 -0500]   User Load (8.5ms)  SELECT  "users".* FROM "users" ORDER BY "users"."id" DESC LIMIT $1  [["LIMIT", 1]]
=> #<User:0x00007f8bd2d52108
 id: 2000016654,
 created_at: Mon, 27 Jul 2020 18:53:56 UTC +00:00,
 css_id: "LEONAJVACO",
 efolder_documents_fetched_at: Mon, 31 May 2021 18:00:37 UTC +00:00,
 email: "rosendo_mitchell@boyer.biz",
 full_name: "Mavis Kunde",
 last_login_at: Thu, 03 Jun 2021 20:31:45 UTC +00:00,
 roles: ["Reader", "Mail Intake"],
 selected_regional_office: nil,
 station_id: "101",
 status: "active",
 status_updated_at: nil,
 updated_at: Thu, 03 Jun 2021 20:31:45 UTC +00:00>

[3] pry(main)> User.where(full_name: "Lauren Roth").count
[2021-12-07 12:28:49 -0500]    (8.5ms)  SELECT COUNT(*) FROM "users" WHERE "users"."full_name" = $1  [["full_name", "Lauren Roth"]]
=> 4105
```

(This is not PII. We use [faker](https://github.com/faker-ruby/faker) a lot.)

## Test suite