Use these updated pages instead:
* https://department-of-veterans-affairs.github.io/caseflow/task_trees/schema/vacols.html
* https://department-of-veterans-affairs.github.io/caseflow/task_trees/schema/vacols_schema.html

<details><summary>--- DEPRECATED ---</summary>
This page documents the VACOLS DB and its schema.
* VACOLS is the source of truth for Legacy Appeals.
* [VACOLS GitHub repo](https://github.com/department-of-veterans-affairs/VACOLS/tree/master/docs)
* [VACOLS Data Dictionary spreadsheet](https://docs.google.com/spreadsheets/d/1I8vb7PWeDSJBQhwUFAkvywlwNXJW0KnzQQtb_rxz7j4/edit?usp=sharing) copied from VACOLS.Database.tables.pdf (Last Updated: July 12, 2016). Ask for permission to edit via Google.

[Caseflow's VACOLS models](https://github.com/department-of-veterans-affairs/caseflow/tree/master/app/models/vacols)
* [appeal_repository.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/repositories/appeal_repository.rb) to query and update VACOLS
* [case.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/vacols/case.rb) has mappings of VACOLS values to more intuitive values
* [legacy_appeal.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/legacy_appeal.rb) - model that queries VACOLS for Legacy appeal info
* [vacols_helper.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/helpers/vacols_helper.rb) - utility methods to handle VACOLS quirks
* [associated_vacols_model.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/concerns/associated_vacols_model.rb)
  - `vacols_attr_accessors` will lazy load the underlying data from the VACOLS DB upon first call.
    For example, `appeal = LegacyAppeal.find(id)` will *not* make any calls to load the data from VACOLS,
    but soon as we call `appeal.veteran_first_name`, it will trigger the VACOLS DB lookup and fill in
    all instance variables for the appeal. Further requests will pull the values from memory and not
    do subsequent VACOLS DB lookups
  - `AppealRepository.load_vacols_data` calls [`set_vacols_values`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/repositories/appeal_repository.rb#L177) to load appeal (aka "case") information from VACOLS.
* [Location codes](https://github.com/department-of-veterans-affairs/appeals-support/wiki/VACOLS-Location-Codes) - in the [code](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/legacy_appeal.rb#L149)
* [Docs in the VACOLS repo](https://github.com/department-of-veterans-affairs/VACOLS/tree/master/docs)
  - [VACOLS Reference docs](https://github.com/department-of-veterans-affairs/VACOLS/tree/master/docs/VACOLS%20Reference%20Docs) - VACOLS_Table_Joins.xls
  - [Feb 2017 VACOLS doc in appeals-data repo](https://github.com/department-of-veterans-affairs/appeals-data/blob/master/vacols.pdf) - explanations of example queries

## Table Joins

| TABLE  | TABLE | Join |
| -------- | -------- | -------- |
| Brieff | Corres | bfcorkey to stafkey |
| Folder | Corres | ticorkey to stafkey |
| Brieff | Folder | bfkey to ticknum |
| Brieff | Attach | bfkey to imgtkky |
| Brieff | Assign | bfkey to tsktknum |
| Brieff | Mail | bfkey to mlfolder |
| Brieff | Cova | bfkey to cvfolder |
| Brieff | PriorLoc | bfkey to lockey |
| Brieff | Issues | bfkey to isskey |
| Brieff | Hearsched | bfkey to folder_nr |
| Brieff | Decass | bfkey to defolder |
| Brieff | Othdocs | bfkey to ticknum |
| Issues | Rmdrea | isskey to rmdkey |
|  |  | issseq to rmdissseq |

Also check out [visualization of table relationships](https://dbdiagram.io/d/5f8225973a78976d7b77234f).

## Tables

### Main tables
#### ASSIGN	(Diary Table; Notes about the claim)
#### ATTACH	(Attachments table)
#### BRIEFF	(Briefface table; Appeal Info, multiple per Vet): 3.5+ million legacy appeals
- BFKEY - Appeal ID (connects to FOLDER)
- BFCORLID - Veteran ID, SSN (VBMS ID)
- BFCORKEY - connects to CORRES
- BFREGOFF - Regional Office
- BFSO - Service organization (exclude 'T')
- BFCURLOC - Location Code (99 - Full Grant, 97 - Partial/Remand)
- BFDEC - Decision date (just visual, but make it equals TIOCTIME)
  * Appeal Status:	BFMPRO,	3 chars
    * [Stats for Legacy Appeal status](https://github.com/department-of-veterans-affairs/caseflow/issues/13254#issuecomment-581648391)
    * [Status code definitions](https://github.com/department-of-veterans-affairs/VACOLS/blob/master/docs/VACOLS%20Reference%20Docs/VACOLS.System.Codes.doc)
    * ACT: ACTIVE (Case currently at BVA)
    * ADV: ADVANCE (NOD Filed. Case currently at RO)
    * REM: REMAND (Case has been Remanded to RO or AMC)
    * HIS: HISTORY (BVA action is complete)
    * MOT: MOTION (appellant has filed a motion for reconsideration)
  * From Caseflow: [case.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/vacols/case.rb)
- BFDC - Disposition of Appeal; see `VACOLS.System.Codes.doc` at [VACOLS Reference Docs](https://github.com/department-of-veterans-affairs/VACOLS/tree/master/docs/VACOLS%20Reference%20Docs) for Disposition Codes 
  * 1: Allowed
  * 3: Remanded
  * 4: Denied
  * 5: Vacated
  * 6: Dismissed, Other
  * 8: Dismissed, Death
  * 9: Withdrawn
  * D: Designation of Record
  * M: Merged Appeal
  * R: Reconsideration by Letter
  * Above are codes for "BVA Disposition". There are other disposition codes that refer to "Field Disposition"
- BFDLOOUT - represents how long the case has been ready to distribute

#### CORRES	(Veteran/Appellant table)
  * SNAMEF, SNAMEL, SSN - basic Info
  * STAFKEY - connects to BRIEFF
#### CORRTYPS	 
#### COVA	
#### FOLDER	(More claim info)
- TICKNUM - connects to BRIEFF
- TIOCTIME - Outcoding date (make sure BFDEC is the same)
- TIVBMS - Appeal in VBMS?
  * From Caseflow: [folder.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/vacols/folder.rb)
#### HEARSCHED	
  * From Caseflow: [case_hearing.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/vacols/case_hearing.rb)
  * Caseflow’s `legacy_hearings.vacols_id` corresponds to VACOLS’ `hearsched.hearing_pkseq`
    * mentioned in [dsva-vacols#124](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/124)
#### ISSREF	(issue reference)
#### ISSUES	(case issues; regarding claim (medical,etc), also connects to appeal type)
  * From Caseflow: [issue.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/issue.rb)
#### MAIL	
#### PRIORLOC	 (prior locations; claim location history)
#### OTHDOCS
  * CLMFLD - 3 characters; Claims folder volumes; "for virtual appeals the value should be left null ... should only be entered for paper cases and is normally 1 or 2 volumes" [ref](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/97)
#### RMDREA	
#### REP	(representatives of veterans/claimants)
  * [representative.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/vacols/representative.rb)
#### STAFF	
  * `VACOLS::Staff.count => 4072`
  * Active/Inactive Flag:	SACTIVE,	1 char,	A= Active; I= Inactive
    * `VACOLS::Staff.select(:sactive).distinct.pluck(:sactive) => ["A", "I", nil, "V"]`
  * Attorney Number:	SATTYID,	4 chars
    * `VACOLS::Staff.select(:sattyid).distinct.size => 2047`
  * VLJ (A or J):	SVLJ, 1 char
    * `VACOLS::Staff.select(:svlj).distinct.pluck(:svlj) => [nil, "I", "A", "J"]`
      * `svlj = "J"` : Judge
      * `svlj = "A"` : Acting Judge
      * `svlj = nil` : Attorney
  * [Stats for Attorneys, Judges, Acting Judges](https://github.com/department-of-veterans-affairs/caseflow/pull/13366#issuecomment-583189359)
  * Uses from Caseflow: [attorney_repository.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/repositories/attorney_repository.rb), [judge_repository.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/repositories/judge_repository.rb), [user_repository.rb](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/repositories/user_repository.rb)

#### VFTYPES

### Additional tables
#### COIN	
#### DECREVIEW	
#### ACTCODE	
#### DECASS	

## VACOLS - VBMS Mapping

CORRES table contains most of Veteran's info (should match VBMS)

TIVBMS field allows us to determine if the claim is ready for VBMS

TIOCTIME of no greater than 3 days ago will let us pull that
specific Full Grant (no time limit on Partial/Remands)

BRIEFF.BFREGOFF and BFCURLOC, PRIORLOC.LOCDIN and LOCDOUT, ASSIGN.TSKRQACT will be
updated by Dispatch must be validated
</details>