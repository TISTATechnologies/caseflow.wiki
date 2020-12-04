This page provides information about Caseflow's data model, data dictionary, and resources to help understand Caseflow's database contents ([terminology](https://dataedo.com/blog/data-model-data-dictionary-database-schema-erd) and [example data-dictionaries](https://www.usgs.gov/products/data-and-tools/data-management/data-dictionaries)).
The main audience are Caseflow engineers, BVA's Reporting Team, those who know SQL, and onboarders.

This page consists of these major sections:
   * [By product](#by-product)
   * [By workflow](#by-workflow)
   * [By page](by-page)
   * (Feel free to add another section if desired)

Also check out [[Caseflow Database Schema Documentation]].

**Instructions:**
* Document any non-obvious semantics or logic that would be useful when interpreting database tables and constituent data.
   * Reference other relevant wiki pages to provide context/background.
   * Link to relevant code (in case it changes in the future).
* To create tables diagram, go to http://dbdiagram.io/, click "Import", and paste table definition excerpts from [`schema.rb`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/db/schema.rb); then add cross-table links using the mouse and move the boxes around to your liking. Click "Save" and copy the URL to this page. 
   * Note: you can only import once; try it a couple of times to get a hang of it before spending too much time. 
   * Pro-tip: Open another browser tab, paste the new excerpt, then copy-and-paste the resulting Table definition into the original tab.
   * To insert a screenshot of the diagram, paste the image into a comment on [ticket #15510](https://github.com/department-of-veterans-affairs/caseflow/issues/15510), which will upload the image to GitHub and provide a URL for the image, which can then be linked from this page.

# By product

## Caseflow Certification
* [Certification tables diagram](https://dbdiagram.io/d/5fc6a0143a78976d7b7e2059)

### Certifications
Caseflow Certification ensures accurate Veteran and appeal information are transferred from the Veterans Benefits Administration to the Board of Veterans Appeals. The Certifications table facilitates this process by ensuring necessary documentation has been submitted with an Appeal and is consistent between [VBMS](https://github.com/department-of-veterans-affairs/caseflow/wiki/Data%3A-where-and-why) and [VACOLS](https://github.com/department-of-veterans-affairs/caseflow/wiki/VACOLS-DB-Schema). Caseflow Certification is also responsible for verifying the veteran's representation and hearings request are accurate and ready to be sent to the Board. 

### Form8s
Once an Appeal has been certified, the information on a Form8 form will be sent to the Board and the representation and hearing information will be updated in VACOLS accordingly.
* `_initial` appellant, representation, and hearing information before the appeal was submitted
*  Current appellant, representation, and hearing information
* `power_of_attorney` information pulled from [BGS](https://github.com/department-of-veterans-affairs/caseflow/wiki/Data%3A-where-and-why)

### LegacyAppeals
[LegacyAppeals](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#legacyappeal) are non-AMA appeals but can be opted-in to an AMA [DecisionReview](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#decisionreview) during the Intake process, which is what this table represents in Caseflow. 
* `changed_request_type` is either the value of `R` representing a virtual hearing or `V` representing a video hearing. Those are the only two options when updating a hearing request
* `vbms_id` is either the Veteran's file number + "C" or the veteran's SSN + "S"

### CertificationCancellations
The CertificationCancellation table stores instances of cancelled certifications.
* `cancellation_reason` can be one of the following:
   * `VBMS and VACOLS dates didn't match and couldn't be changed`
   * `Missing document could not be found`
   * `Pending FOIA request`

### Relationships
In the diagram below you will see the `certifications` table's `id` is stored on the `certification_cancellations` table as well as the `form8s` table. 

The `form8s` table connects with the `certifications` table through the `certification_date`, `representative_name`, `representative_type`, and `vacols_id`, which also connects it with the `legacy_appeals` table. It is connected with a veteran by storing the `veteran_file_number`. 

<br/>[<img src=https://user-images.githubusercontent.com/63597932/101089410-1db01900-3583-11eb-8578-f3574e101d14.png width=800>](https://user-images.githubusercontent.com/63597932/101089410-1db01900-3583-11eb-8578-f3574e101d14.png)

## eFolder Express
* [eFolder Express tables diagram](https://dbdiagram.io/d/5ed6741c39d18f555300202a)

Caseflow eFolder Express (EE) serves the specific role of allowing users to bulk download all of a Veteran's files at once. It is the only Caseflow product that has a separate [code repository](https://github.com/department-of-veterans-affairs/caseflow-efolder) and runs on separate servers. 

### Records
When mentioning a Veteran's files in EE, those can vary between PDFs, TIFFs, and IMGs. The Records table stores all of these files. 

### Manifests
As mentioned above, the purpose of EE is to allow users to download all of a Veteran's files at once. The reasoning for this is to reduce the need for the user to select and download files individually. A `Manifest` represents the collection of all of a Veteran's files and consists of a `ManifestSource` for each file, pointing to its source. 

### ManifestSources
The sources for files made available for download in EE are [VBMS](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/VA-API-services#vbms) and [Virtual VA(VVA)](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/VA-API-services#vva). A `ManifestSource` groups a set of `Records` to allow all of a Veteran's files to be downloaded at the same time. 
* `name`: Either "VBMS" or "VVA"
* `status`: Stores whether a `Record` was successfully added to a `Manifest`

### FilesDownloads
When a user searches for the Veteran they are looking for in EE, they are presented with a view of all files available for download. The FilesDownloads table stores each time a user downloads all of a Veteran's files.

### Relationships
In the diagram below you can see that every `FileDownload` will store a `manifest_id`, as well as every `ManifestSource`. This makes sense given the fact that a `Manifest` is a collection of `ManifestSources`, with each `ManifestSource` containing a `Record`. The files indirectly referenced by a `Manifest` can be downloaded as many times as needed. 

  <br/>[<img src="https://user-images.githubusercontent.com/63597932/101203241-64137f80-3638-11eb-98b7-ebdc95a39533.png" width=800>](https://user-images.githubusercontent.com/63597932/101203241-64137f80-3638-11eb-98b7-ebdc95a39533.png)

## Caseflow Dispatch
* [BVA Dispatch](https://github.com/department-of-veterans-affairs/caseflow/wiki/BVA-Dispatch)
* [Dispatch tables diagram](https://dbdiagram.io/d/5f790ba03a78976d7b763c6d)

<br/><img width="756" alt="Screen Shot 2020-12-04 at 12 32 06 PM" src="https://user-images.githubusercontent.com/18618189/101195511-85bb3980-362d-11eb-91e4-7013d62502c3.png">


## Caseflow Intake
* [Intake](https://github.com/department-of-veterans-affairs/appeals-team/wiki/Intake)
* [Caseflow Intake](https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Intake)
* [Intake Data Model](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model)
* [Intake tables diagram](https://dbdiagram.io/d/5fc9027b3a78976d7b7e6700)

### Decision Reviews
Intake is the source of all AMA decision review request submissions. There are three decision review lanes: Appeals, HigherLevelReviews, and SupplementalClaims. 

Class diagram of relevant terminology:
* [DecisionReview](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#decisionreview)
   - [Appeal](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#appeal)
   - [ClaimReview](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#claimreview) 
      - [SupplementalClaim](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#supplementalclaim)
      - [HigherLevelReview](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#higherlevelreview)

#### Appeals
[Appeals](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#appeal) represent an AMA review that gets filed with the Board of Veterans' Appeals (BVA). Refer to Intake tables diagram below.
* `docket_type` can be one of the following:
   * `direct_review` - No new evidence and not requesting a hearing 
   * `evidence_submission` - New evidence but not requesting a hearing
   * `hearing` - Submit new evidence and want to testify before a VLJ
* `poa_participant_id`: Power of Attorney (POA) is connected to legacy appeals in VACOLS and veterans in BGS. Since this model represents AMA appeals, we are getting this data from [BGS](https://github.com/department-of-veterans-affairs/caseflow/wiki/Data%3A-where-and-why)
* `veteran_is_not_claimant`: A claimant on an appeal does not have to be the Veteran. It can be a spouse, child, or even an attorney.

### Claim Reviews (i.e., HigherLevelReviews and SupplementalClaims)
A [HigherLevelReview](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#higher-level-review) and [SupplementalClaim](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#supplementalclaim) are a type of [ClaimReviews](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#claimreview). These ClaimReviews are sent to the Veterans Benefit Administration (VBA) and differentiate from Appeals in that they include a benefit type. Benefit types of `compensation` and `pension` are processed in VBMS, where as the rest are processed in Caseflow. 

### RequestIssues
[RequestIssues](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#requestissue) are submitted as part of a DecisionReview and represent a specific issue a Veteran is facing, such as hearing loss or sleep apnea. There are three categories of RequestIssues: `rating`, `non-rating`, and `unidentified`. 
 
### EndProductEstablishments
The [EndProductEstablishment](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#endproductestablishment) model exists in Caseflow to represent [EndProducts](https://github.com/department-of-veterans-affairs/caseflow/wiki/Intake-Data-Model#endproduct) created in VBMS. EndProducts are created upon the completion of a ClaimReview and are used to create DecisionIssues, either granting or denying a Veteran's claim. 

### Relationships
In the diagram below you can see that the `appeals`, `supplemental_claims`, and `higher_level_reviews` table's `id` will correspond with the `request_issues` table's `decision_review_id` as well as the `end_product_establishments` table's `source_id`. 

Also note that the `request_issues` table's `id` is referenced by the `end_product_establishments` table. The `end_product_establishments` table's `source_type` is the same as the `request_issues` table's `decision_review_type`.

  <br/>[<img src="https://user-images.githubusercontent.com/55255674/101051408-14a35580-354b-11eb-97c4-3ce3950babda.png" width=800>](https://user-images.githubusercontent.com/55255674/101051408-14a35580-354b-11eb-97c4-3ce3950babda.png)

## Caseflow Hearings
* [Caseflow Hearings](https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Hearings)
* [Hearings tables diagram](https://dbdiagram.io/d/5f98b2073a78976d7b796fa2)
  * Hearing
  * Hearing Day
  * Hearing Task Association
  * Legacy Hearing
  * Task
  * Virtual Hearing

### Hearings
>
Veterans have the option to have a hearing with Veterans Law Judge (VLJ) as part of the appeals process. At these hearings, a VLJ meets with a veteran or representative to go over the case. It is not a defense but a chance for a Veteran to provide additional details. After a hearing is conducted, the recordings are sent to the transcription office, and then entered into VBMS.
>
There are four types of hearings:
* Central Hearing: An in-person hearing at BVA's central office (425 I st.)
* Video Hearing: A hearing over video conference conducted between a regional office or alternate hearing location and central office
* Virtual Hearing: a hearing over video conference conducted between any location (sometimes the representative's office) and central office
* Travel Board: An in person hearing where judge travels to regional office. These are not currently supported by Caseflow and are handled in VACOLS. If Caseflow serves Travel Board hearings it will be only through converting them to video or virtual hearings.

### Hearing Days
>
A `HearingDay` organizes `Hearings` and `LegacyHearings` by regional office and hearing room.
* A hearing day is assigned to one judge, although hearing coordinators have the ability to override the hearing day's judge on the [Hearings table](https://github.com/department-of-veterans-affairs/caseflow/blob/622210e52cff4b468385b2396bf4ca105546a04b/db/schema.rb#L628) or in [VACOLS](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/repositories/hearing_repository.rb#L177) by editing the [hearing details](https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Hearings#for-hearing-coordinators).
* Each room / HearingDay has a maximum number of hearings that can be held (slots) that are determined by the regional office's [timezone](https://github.com/department-of-veterans-affairs/caseflow/blob/622210e52cff4b468385b2396bf4ca105546a04b/app/models/hearing_day.rb#L27-L39). If a hearing day's slots are filled, the coordinator will receive a warning when scheduling a Veteran ("You are about to schedule this Veteran on a full docket. Please verify before scheduling") but will still be able to schedule if they so choose.

### Hearing Request Type
> 
With the incorporation of virtual hearings, the logic to retrieve the hearing request type is complex -- [here is why](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/117#issuecomment-621331588).
> 
> #### Unscheduled hearings
> 
> A case waiting for a hearing to be scheduled will have an _open_ [`ScheduleHearingTask`](https://github.com/department-of-veterans-affairs/appeals-team/blob/master/Project%20Folders/Tasks/tasktrees/descr/ScheduleHearingTask_Organization.md), meaning the `status` field of the task record should be `assigned`, `in_progress`, or `on_hold`. 
>
> For AMA cases, Caseflow does not know the hearing request type until it is scheduled by the Hearing Coordinator.
> 
> ##### Schedule Veterans page
> 
> As user BVASYELLOW, go to [Schedule Veterans demo page](https://www.caseflowdemo.com/hearings/schedule/assign?tab=amaAssignHearingsTab&regional_office_key=RO17&page=1).
> 
> From the Regional Office dropdown, Hearing Coordinator selects an RO or Central, which determines the hearing type (either `Video` or `Central`). Select an unscheduled case to go to the Case Details page; select "Schedule Veteran" action; and choose another hearing type (such as `Virtual`) if desired by Appellant.
> 
> ##### Case Details page
> 
> For unscheduled AMA appeals, the hearing type in the Case Details page will show as `Video` or `Central` depending on the Veteran’s closest Regional Office (`closest_regional_office`), which is stored in the `appeals` table. This `closest_regional_office` is set by a hourly job that geomatches the veteran address against the available ROs. 
> 
> For an AMA case:
> * If the appellant’s closest regional office is `C` (Central Office), the hearing type defaults to `Central`.
> * If the appellant’s closest regional office is `ROxx` (e.g., RO01), the hearing type defaults to `Video`.
> * If the appellant’s closest regional office is null , then hearing request type is not shown -- [appeal.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/0324c07738bcfc62ca997e8850965bc27243f498/app/models/appeal.rb#L517).
> 
> For a Legacy case -- [legacy_appeal.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/ecd819c09696ceba80e1597231d6a3c48bcc01b1/app/models/legacy_appeal.rb#L437-L447):
> * If `legacy_appeals.changed_request_type` is not `null`, then the Case Details page shows this value. **Note:** This is set only when the previous requested hearing type is travel board and a ChangeHearingRequestTypeTask is created (by a hearing coordinator in the Case Details page) - [ChangeHearingRequestTypeTask code](https://github.com/department-of-veterans-affairs/caseflow/blob/98ba90d1b07af8f2e71c18d37d6e143888445817/app/models/tasks/change_hearing_request_type_task.rb#L89). The new hearing type would be video or virtual. 
> * Otherwise VACOLS is queried for the `hearing_request_type` (`VACOLS::Case::HEARING_REQUEST_TYPES[case_record.bfhr]` [appeal_repository.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/aec6a6a130402ca04a9330adbc60a70547af9005/app/repositories/appeal_repository.rb#L210-L213) and [case.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/4065f138db5d862731f892d9dbff86dd0be46d9c/app/models/vacols/case.rb#L84-L90))
>   * If VACOLS returns `2` (aka `travel_board`) and `case_record.bfdocind == "V"` (`.video_hearing_requested` is true), then the Case Details page shows `Video`.
>   * If VACOLS returns `2` (aka `travel_board`) and `case_record.bfdocind != "V"` (`.video_hearing_requested` is false), then the Case Details page shows `Travel`.
>   * IF VACOLS returns `1` (aka `central_office`), then the case details page shows `Central`
>   * If VACOLS returns `5` (aka `none`), then the Case Details page does not show a hearing type.
>   * Rails code for exploration
>   ```ruby
>   sql="LEFT JOIN legacy_appeals ON legacy_appeals.id=tasks.appeal_id"
>   tasks=ScheduleHearingTask.joins(sql).active.where(appeal_type: :LegacyAppeal).where("legacy_appeals.closest_regional_office IS NULL").first(10)
>   tasks.map{|t| [t.appeal.closest_regional_office, t.appeal.hearing_request_type, t.appeal.video_hearing_requested, t.appeal.vacols_id, t.appeal.id]}
>   ```
> 
> #### Scheduled hearings
> For an AMA case:
> Once a hearing is scheduled, check the `hearings` record associated with the completed `ScheduleHearingTask` via the `hearing_task_associations` table. 
> * The hearing request type is `virtual` if there is a `virtual_hearings` record associated the `hearings` record and the `request_cancelled` field on the virtual hearing record is set to `false`. If it is `true`, then the virtual hearing was cancelled, and the hearing type is determined by the the associated `hearing_days` record -- see next bullet.
> * Otherwise, use the `request_type` value (`video` or `central`) of the associated `hearing_days` record.
> * Note: Caseflow does not currently support `travel` hearing types for AMA cases. 
> 
> For a Legacy case:
> * VACOLS is queried
>   * `legacy_hearings#request_type` = current value of `HEARSCHED.HEARING_TYPE` in VACOLS; 'R', 'T', 'V', 'C' [case_hearing.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/689300c737ae8799f23c4731d09a378db5321cea/app/models/vacols/case_hearing.rb#L22-L27) 
> * Notes
>   * `legacy_hearings.original_vacols_request_type` = the original request type of the hearing in VACOLS; the value of `HEARSCHED.HEARING_TYPE` before type was changed to `virtual`
> 
> ##### Hearing Disposition
> Scheduled hearings can have a disposition of `nil`, `held`, `no_show`, `cancelled` or `postponed.` A hearing with `nil` disposition means that the hearing is scheduled for future date and the disposition has not been set yet. A hearing with `held` disposition would indicate that it's a completed hearing.
> * For an AMA case, 
>   * this is a field (`disposition`) on `hearings`
> * For a Legacy Case, 
>   * this is a field (`hearing_disp`) that we write to and read from in VACOLS 
>   * `legacy_hearings#disposition` = current value of `HEARSCHED.HEARING_DISP` in VACOLS; 'H', 'C', 'P', 'N' ([hearing_repository.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/dc0f11dd0415ee4e9d5569b0e70341342a257eb7/app/repositories/hearing_repository.rb#L199) and [case_hearing.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/dc0f11dd0415ee4e9d5569b0e70341342a257eb7/app/models/vacols/case_hearing.rb#L31))
> 
> #### Virtual hearing
> Once a virtual hearing is scheduled, the associated record in `hearing_days` is not changed because a record in the `hearing_days` table represents the whole day, which consists of different types of hearings (e.g., video and virtual). In other words, many hearing types are associated with that `hearing_days` record, so `hearing_days.request_type` should not be changed. This is an artifact of how the virtual hearings feature was introduced into Caseflow, i.e., as a conversion of video hearings into virtual hearings.
> 
> [`virtual_hearings`, `virtual_hearing_establishments`, and `sent_hearing_email_events` table descriptions](https://github.com/department-of-veterans-affairs/caseflow/issues/14067#issuecomment-620792309)
> 
>  
> #### Travel Board hearing
> Caseflow does not support Travel Board hearing type for AMA appeals.
> 
> For Legacy appeals, if a Travel Board is requested, then `Travel` will be displayed but travel board hearings are not scheduled in Caseflow. Recently, we've allowed users to convert the hearing type of travel board requested appeals to `Virtual` which allows them to schedule former travel board requested appeals for virtual hearings if requested by Appellant.
>

### Legacy Hearings
Legacy Appeals are those appeals which originated inside of VACOLS and VACOLS is considered the authoritative source for those appeals.  Added here are additional information on the [VACOLS Schema](https://github.com/department-of-veterans-affairs/caseflow/wiki/VACOLS-DB-Schema) and the related [Caseflow VACOLS models](https://github.com/department-of-veterans-affairs/caseflow/tree/master/app/models/vacols).

### Task
All appeals on the hearing docket have a series of tasks that can be divided into five groups.  Here is a brief summary of what those are, full description can be found [here](https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Hearings#hearings-task-model).
* Initial tasks - these include creating a `HearingTask` with a child `ScheduleHearingTask`. For AMA cases, the initial hearing tasks are created as a children of the `DistributionTask` after intake. For Legacy cases, a geomatching job finds all appeals in VACOLS that are ready to be scheduled and creates a hearing task tree as a child of the `RootTask`.
* Schedule Veteran tasks - schedule hearing tasks are shown on the assign hearings page (see this [page](https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Hearings#hearings-pages-overview). A coordinator can block scheduling by adding a `HearingAdminActionTask` and can also withdraw the hearing.  After scheduling, a `AssignHearingDispositionTask` and a new hearing is created and that hearing is associated to the `HearingTask` with an `HearingTaskAssociation`.
* Assign a Disposition - Postponing cancels the current hearing task and recreates the initial hearing task tree. If a coordinator or judge changes the hearing's disposition on the daily docket, the `HearingDispositionChangeJob` finds all appeals with hearings in the last 24 hours and creates a `AssignHearingDispositionTask` and completes the task based on the disposition.  No-show hearings are given a `NoShowHearingTask`.
* Transcription/Evidence submission - After a disposition is assigned, AMA appeals must complete a `TranscriptionTask` and an `EvidenceSubmissionWindowTask`. The evidence task gives the veteran an additional 90 days to submit evidence before the case is distributed.
* Case Distribution - When all other hearing tasks are completed, a case is ready for distribution to judge because its `DistributionTask` is moved from on_hold to assigned (AMA cases) or the case is in case storage location 81 (legacy cases). See also [automatic case distribution](https://github.com/department-of-veterans-affairs/caseflow/wiki/Automatic-Case-Distribution).

### Virtual hearing
Once a virtual hearing is scheduled, the associated record in `hearing_days` is not changed because a record in the `hearing_days` table represents the whole day, which consists of different types of hearings (e.g., video and virtual). In other words, many hearing types are associated with that `hearing_days` record, so `hearing_days.request_type` should not be changed. This is an artifact of how the virtual hearings feature was introduced into Caseflow, i.e., as a conversion of video hearings into virtual hearings.
 
[`virtual_hearings`, `virtual_hearing_establishments`, and `sent_hearing_email_events` table descriptions](https://github.com/department-of-veterans-affairs/caseflow/issues/14067#issuecomment-620792309)

### Relationships
In the diagram below you can see the following relationships between various hearing-related tables:
* The `hearings` and `legacy_hearings` table's `id` corresponds with the `hearings_tasks_assocations` and `virtual_hearings` table's `hearing_id`.
* The `hearings` and `legacy_hearings` table's `hearing_day_id` corresponds with the `hearing_days` table's `id`.
* The `hearings_tasks_assocations` table's hearing_task_id corresponds with the `tasks` table's `id`.
<br/>[<img src="https://user-images.githubusercontent.com/55255674/97455675-19e70200-1906-11eb-9005-d5d66d4968a2.png">](https://user-images.githubusercontent.com/55255674/97455675-19e70200-1906-11eb-9005-d5d66d4968a2.png)


## Caseflow Queue
* [Caseflow Queue](https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Queue)
  * [Organizations](https://github.com/department-of-veterans-affairs/caseflow/wiki/Organizations)
  * [Tasks](https://github.com/department-of-veterans-affairs/caseflow/wiki/Tasks)
    * [Tasks talk](https://github.com/department-of-veterans-affairs/caseflow/wiki/2019-12-04-Wisdom-Wednesday---Tasks-and-their-Trees)
* [Queue tables diagram](https://dbdiagram.io/d/5f790a8f3a78976d7b763c61)
  * Appeal, Task
  * User, OrganizationsUser, Organization, JudgeTeam organizations

### Appeals
Queue is the portion of Caseflow users utilize when an appeal has reached the [Decision](https://github.com/department-of-veterans-affairs/appeals-team/blob/master/Project%20Folders/Tasks/tasktrees/descr/tasks-overview.md#decision-phase) phase and is ready to be reviewed by judges and attorneys for processing. Queue services both AMA and Legacy appeals, the behavior of each varying slightly. One of the main differences is that AMAs are contained within Caseflow whereas much of the data for Legacy appeals is extracted from [VACOLS](https://github.com/department-of-veterans-affairs/caseflow/wiki/VACOLS-DB-Schema).


### Tasks
User interaction with specific appeals is dependent on the type of task on the appeal that's been assigned to them. For instance, a [`JudgeAssignTask`](https://github.com/department-of-veterans-affairs/appeals-team/blob/master/Project%20Folders/Tasks/tasktrees/descr/JudgeAssignTask_User.md) is given to a judge so that they may assign an [`AttorneyTask`](https://github.com/department-of-veterans-affairs/appeals-team/blob/master/Project%20Folders/Tasks/tasktrees/descr/AttorneyTask_User.md) to an attorney on their team to draft a decision.

A more thorough breakdown of Queue tasks can be found in the Decision phase portion of the task tree [documentation](https://github.com/department-of-veterans-affairs/appeals-team/blob/master/Project%20Folders/Tasks/tasktrees/descr/tasks-overview.md#decision-phase)

### Organizations
Users can be added to organizations so that we can control the types of permissions and task action options alotted to them.  For instance, [`JudgeTeams`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/organizations/judge_team.rb) are comprised of a judge along with their team of attorneys.  This allows the judge to assign cases to these individuals in the same flow mentioned in the Task description.   

### Relationships

In the following diagram, you can see that an `id` on an AMA or Legacy appeal will correspond with the `appeal_id` on a task created on that appeal.  

An `assigned_by_id` or `assigned_to_id` will correspond with the `id` of the user who has either assigned or been assigned a task

Finally, `organization_users` is representative of a users relationship to a particular type of organization.  Therefore the users table's `id` will correspond with the `user_id` and the organizations table's `id` will correspond with the `organization_id`. 
  <br/>[<img src="https://user-images.githubusercontent.com/55255674/97456273-b3aeaf00-1906-11eb-8d4c-6e8bebc77e36.png">](https://user-images.githubusercontent.com/55255674/97456273-b3aeaf00-1906-11eb-8d4c-6e8bebc77e36.png)

## Caseflow Reader
* [Caseflow Reader](https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Reader) and [Reader Backend](https://github.com/department-of-veterans-affairs/caseflow/wiki/Reader-Backend)
* [Reader tables diagram](https://dbdiagram.io/d/5ed6793d39d18f5553002077) 

### Documents
[Caseflow Reader](https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Reader) allows users to access all of the documents related to the Veteran for an appeal. Users first interact with a *document list* page which presents a list of the documents.  Upon selection of a particular document, they are redirected to the *document view* page where they can view and interact with the document. Documents are populated by [eFolder](https://github.com/department-of-veterans-affairs/caseflow-efolder#caseflow---efolder-express), which retrieves them from two upstream dependencies: VBMS & VVA -- see [Reader Backend](https://github.com/department-of-veterans-affairs/caseflow/wiki/Reader-Backend) for details.  

### Annotations/Comments
On the document view page, users have the ability to add comments to documents via the "Add a comment" button.  A comment is stored in the `annotations` table.  Once a comment is created, it can be edited, shared via a link or deleted. In addition, comments can be seen on the document list page under the "Comment" column for the related document and also by selecting the "Comments" button which shows all comments.

### Tags
Tags can be added by the user to further label and categorize documents based on issues that they identify.  On the document view page, users may create a tag within the sidebar under the "Issue tags" dropdown section. Once a tag is created, it is saved (in the `tags` table) so that it is available for use on other documents.  Tags can also be deleted by the user.

### Document views
Caseflow keeps track of when a user has viewed a document so the user is aware of which ones they have already opened.  To do this, documents in the document list are initially shown in bold text, however once a user has viewed a document, the text will no longer be bold. 

### Relationships
When a tag is created for a document, the user can apply it on other documents that may be relevant.  The `document_tags` table keeps track of which tags apply to which documents.  The `id` of the `tags` table corresponds to the `tag_id`, and the `id` of the documents table corresponds to the `documents_id`.

To track which document a comment/annotation is created for, the `id` from the `documents` table corresponds with the `document_id` on the `annotations` table.

To track when a document has been viewed by a user we have the `document_views` table, the `id` from the `documents` table corresponds with the `document_id` in the `document_views` table, and the `user_id` refers to the `id` in the `users` table.

<br/>[<img src="https://user-images.githubusercontent.com/55255674/97455894-54509f00-1906-11eb-8104-b409bc4d777a.png" height="600">](https://user-images.githubusercontent.com/55255674/97455894-54509f00-1906-11eb-8104-b409bc4d777a.png)



# By workflow

## Case Distribution workflow
* Distribution, CaseDistribution, Task
* [Case Distribution tables diagram](https://dbdiagram.io/d/5f7928353a78976d7b763d6d)

## Judge and Attorney Checkout workflow
* RequestIssue, DecisionIssue, RequestDecisionIssue
* SpecialIssuesList
* JudgeCaseReview, AttorneyCaseReview
* [JudgeTeam Checkout tables diagram](https://dbdiagram.io/d/5f790c8f3a78976d7b763c75)

## Appeals caching
(TBD)

## BGS caching
(TBD)

# By page

## Case Details page

(TBD)
