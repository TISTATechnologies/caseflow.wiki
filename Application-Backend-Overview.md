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

## Other stuff
* ActiveRecord
* Convention over configuration
* Test sutie
* Rails magic/metaprogramming; method_missing as an example