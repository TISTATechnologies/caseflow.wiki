## What are Caseflow organizations?
Organizations are how Caseflow groups members of various BVA (and beyond!) teams. Since members of the same team have similar responsibilities and levels of access, we are able to use organization membership as a form of access control. And since an appeal must visit multiple teams at the Board before being dispatched, we are able to use organizations to address members of those Board teams without the application code having to know explicitly who those individual members are. Organizing caseflow users into teams also allows similar tasks to be bulk assigned to individual users by admins of that organization.

### How do I add somebody to an existing organization?
![image](https://user-images.githubusercontent.com/32683958/60031152-2dc78780-9672-11e9-8ed5-2b37b50fb1cf.png)
* Visit `/organizations/{TEAM URL}/users` (or click the "{TEAM NAME} team management" link the dropdown that appears after you click your CSS ID in the top-right of each page).
    * You must be an admin of the selected organization or have the "System Admin" Caseflow function granted [in order to visit this page](https://github.com/department-of-veterans-affairs/caseflow/blob/87b42892191995bc72dba75bc38f1f89c3f9d291/app/controllers/organizations/users_controller.rb#L48).
* Search for the person you would like to add to the team in the "Select user to add" dropdown bar and click their name.
    * The you would like to add to the team must have already logged in to Caseflow in order to be selectable in this list.
* Their name should appear as an item in the list of names below the "{TEAM NAME} team" heading.

### How do I create a new Judge Team?
![image](https://user-images.githubusercontent.com/32683958/60032005-b7c42000-9673-11e9-84b4-32ff61f06420.png)
* Visit `/team_management` (or click the "Caseflow team management" link the dropdown that appears after you click your CSS ID in the top-right of each page).
    * You must be a member of the `Bva` organization in Caseflow [in order to visit this page](https://github.com/department-of-veterans-affairs/caseflow/blob/87b42892191995bc72dba75bc38f1f89c3f9d291/app/controllers/team_management_controller.rb#L66).
* Click the "+ Add Judge Team" button beside the "Judge teams" heading. A modal will appear.
* Search for the name of the judge you would like to create the judge team for, click on their name, and click "Submit".
* Their name should appear as a row at the bottom of the list of "Judge teams".

### How do I create a specific Board team organization?
In order to create an organization that maps directly to a specific Board team and can be addressed in the application code by calling `MyNewTeam.singleton`, you will need to create a new class for that team [in the models/organizations/ directory](https://github.com/department-of-veterans-affairs/caseflow/tree/master/app/models/organizations) following the pattern laid out by other organizations there.

### Existing Organizations 

* **AodTeam** - Advance on Docket Team. Responsible for marking veterans as [[AOD|Advance on Docket (AOD)]]. Strong overlap with litigation support.
* **BusinessLine** - e.g. National Cemetery, Education, Loan Guarantee. 
* **Bva** - Catch-all organization for Board of Veteran Appeals. Used for Caseflow superadmins and support team - people who can visit the team organization page.
* **BvaDispatch** - 
* **BvaIntake** - Team which oversees intake. 
* **CaseReview** -  
* **CavcLitigationSupport** - For Litigation Support team members who only works on CAVC cases -- see [#15278](https://github.com/department-of-veterans-affairs/caseflow/issues/15278)
* **ClerkOfTheBoard** - A team of a VLJ and attorneys who support the Intake team with intaking AMA appeals and handle complex workflows such as switching dockets or editing NOD dates.
* **Colocated** - now called "VLJ Support". Veteran Law Judge support staff.
* **FieldVso** - VSO which does _not_ write [[IHP|Informal Hearing Presentations (IHPs)]].
* **HearingAdmin** - 
* **HearingsManagement** - responsible for scheduling hearings
* **JudgeTeam** - Judge and attorneys.
* **LitigationSupport** - Responsible for all post-appeal decision motions (e.g. Motion To Vacate). Responsible for representing BVA before CAVC.
* **MailTeam** - Handles incoming mail.
* **PrivacyTeam** - Handles FOIA requests.  (Call themselves _Privacy Act Team_ now)
* **PrivateBar** - Private attorneys representing veterans.
* **PulacCerullo** - PC is one type of very specific post-decisional motion. One person is usually designated to handle. 
* **QualityReview** - QR on judge decisions.
* **SpecialCaseMovementTeam** - For extraordinary cases, requiring advancement on docket. 
* **TranscriptionTeam** - Transcription of hearings. 
* **Translation** - Translating documents into English.
* **Vso** - National Veteran Service Org.  IHP-writing VSO.  

(list created with `Organization.all.pluck(:type).uniq.sort`)

### Auto-assign Organizations

Some organizations [`automatically_assign_to_member`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/organization.rb#L90), i.e., tasks that are assigned to the organization are automatically assigned to one of the organization's members. Such organizations override the `next_assignee` method, for example:
* **BvaDispatch** - app/models/organizations/bva_dispatch.rb
* **Colocated** (VLJ Support) - app/models/organizations/colocated.rb
* **PulacCerullo** - app/models/organizations/pulac_cerullo.rb

See [[Automatic Task Distribution]] for details

