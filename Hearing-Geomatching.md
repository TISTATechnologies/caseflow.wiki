Caseflow Hearings conducts a process known as "geomatching" to match appeals with the regional office that's closest to the appellant within state lines. Caseflow geomatches by sending a VA.gov service the appellant's address and a list of potential facility IDs in the same state. That service returns the driving distances between the address and the provided facilities. Caseflow matches the appeal to the regional office queue for the facility from that list that's closest to the address and will show the appeal in the Veterans Waiting tab of the Schedule Veterans page when that regional office is selected.

# Notes
* Alternate hearing locations are not considered when geo-matching.
  * The only exception is for Veterans whose closest hearing location is San Antonio. They will be geo-matched to the Houston regional office queue, even if Waco is closer [(#9858)](https://github.com/department-of-veterans-affairs/caseflow/issues/9858).
* Only Veterans that have requested a Central Office hearing will be geo-matched to the Central Office [(#15415)](https://github.com/department-of-veterans-affairs/caseflow/issues/15415).
* Any appeal with a hearing request type of "Virtual" will appear in the Veterans Waiting tabs for "Virtual Hearings" *and* their closest regional office.
* Veterans with an address in the Philippines will be geo-matched to the Manila regional office.
* Any other Veteran with an overseas address will not be geo-matched automatically and will instead have a task generated for the Hearing Management Branch operations team to handle manually. There is [an open, un-prioritized request to geo-match overseas and APO addresses](https://vajira.max.gov/browse/CASEFLOW-221).
* Geo-matching across state lines was introduced in August 2019 [(#11063)](https://github.com/department-of-veterans-affairs/caseflow/issues/11063) and was stopped in July 2020 [(#14519)](https://github.com/department-of-veterans-affairs/caseflow/issues/14519).

## Relevant code
* https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/jobs/hearings/geomatch_and_cache_appeal_job.rb
* https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/services/geomatch_service.rb
* https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/services/va_dot_gov_address_validator.rb
* https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/jobs/fetch_hearing_locations_for_veterans_job.rb