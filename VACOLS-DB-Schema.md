This page documents the VACOLS DB and its schema.
* VACOLS is the source of truth for Legacy Appeals.
* [VACOLS Data Dictionary spreadsheet](https://docs.google.com/spreadsheets/d/1I8vb7PWeDSJBQhwUFAkvywlwNXJW0KnzQQtb_rxz7j4/edit#gid=88522292) copied from VACOLS.Database.tables.pdf (Last Updated: July 12, 2016). Ask for permission to edit via Google.


### Tables

Main tables:
* ASSIGN	(Diary Table)
* ATTACH	(Attachments table)
* BRIEFF	(Briefface table): 3.5+ million legacy appeals
  * Appeal Status:	BFMPRO,	3 chars
    * [Stats for Legacy Appeal status](https://github.com/department-of-veterans-affairs/caseflow/issues/13254#issuecomment-581648391)
* CORRES	(Veteran/Appellant table)
* CORRTYPS	Primary key
* COVA	
* FOLDER	
* HEARSCHED	
* ISSREF	
* ISSUES	
* MAIL	
* PRIORLOC	
* OTHDOCS	
* RMDREA	
* REP	
* STAFF	
  * `VACOLS::Staff.count => 4072`
  * Active/Inactive Flag:	SACTIVE,	1 char,	A= Active; I= Inactive
    * `VACOLS::Staff.select(:sactive).distinct.pluck(:sactive) => ["A", "I", nil, "V"]`
  * Attorney Number:	SATTYID,	4 chars
    * `VACOLS::Staff.select(:sattyid).distinct.size => 2047`
  * VLJ (A or J):	SVLJ, 1 char
    * `VACOLS::Staff.select(:svlj).distinct.pluck(:svlj) => [nil, "I", "A", "J"]`
  * [Stats for Attorneys, Judges, Acting Judges](https://github.com/department-of-veterans-affairs/caseflow/pull/13366#issuecomment-583189359)
* VFTYPES

Additional tables:
* COIN	
* DECREVIEW	
* ACTCODE	
* DECASS	

