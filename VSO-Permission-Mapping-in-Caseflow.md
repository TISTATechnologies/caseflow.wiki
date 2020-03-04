# VSO Permission Mapping in Caseflow

## Overview

This page documents how a VSO's permissions in BGS get mapped to capabilities in Caseflow.

*(Ferris) I am creating this page to document my knowledge of how Caseflow knows what a Power of Attorney user can see.*

## Process

### Glossary

  * VSO: Veteran Service Organization.
    - `"VSO"` is also a role for users in Caseflow.
    - `Vso` is also a kind of `Representative`, and by extension, a kind of `Organization` in Caseflow.

  * POA: Power of Attorney. A person that represents a veteran. Part of a VSO.

  * `User`: A user in Caseflow.

  * `Organization`: A grouping of users in Caseflow.

  * `Representative`: A Caseflow `Representative` is a kind of `Organization` that groups together users from a VSO. There is a `Representative` record for each VSO in Caseflow.

  * `Representative#user_has_access?`: Tests through BGS if a user is a POA representing the VSO.

  * `BgsService#fetch_poas_by_participant_id`: Fetches POAs related to a BGS participant ID. The participant ID here refers to VSO, which is modeled as a `Representative` (`Organization`) in Caseflow.

### Identifying a VSO user in Caseflow

From the Rails console, a VSO `User` can be identified by their roles. All VSO users will have a `VSO` role.

```pry
[22] pry(main)> User.where('? = ANY(roles)', ['VSO']).first
[2020-03-04 11:30:28 -0500]   User Load (1.1ms)  SELECT  "users".* FROM "users" WHERE ('VSO' = ANY(roles)) ORDER BY "users"."id" ASC LIMIT $1  [["LIMIT", 1]]
=> #<User:0x000055e219591b08
 id: 19,
 created_at: Mon, 24 Feb 2020 21:21:47 UTC +00:00,
 css_id: "BILLIE_VSO",
 efolder_documents_fetched_at: nil,
 email: nil,
 full_name: "BILLIE VSOUser Jones",
 last_login_at: nil,
 roles: ["VSO"],
 selected_regional_office: nil,
 station_id: "101",
 status: "active",
 status_updated_at: nil,
 updated_at: Mon, 24 Feb 2020 21:21:47 UTC +00:00>
```

### Creating a `VSO` in Caseflow

VSOs and their users can be managed by a team admin in Caseflow. The easiest way to do this is by accessing the UI, and using the team management page:

![VSO Section on Team Management Page](/images/VsoTeamManagement.png)

### Diagram

### Example

### Faking in Dev. Environment

