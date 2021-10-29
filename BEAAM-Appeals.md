The [Board’s Early Applicability of Appeals Modernization program](https://www.bva.va.gov/docs/Board_of_Veterans_Appeals_Test_Programs.pdf) (BEAAM or BEEAM) was a test program in the summer of 2018 to exercise the Board's business and technical processes for supporting AMA appeals prior to the full rollout of AMA in February 2019 (more details about BEAAM can be found in [this guide for representatives](https://github.com/department-of-veterans-affairs/appeals-team/blob/master/Project%20Folders/Other%20VA%20Projects/AMA%20research%20program/Forms/BEAAM%20Rep%20Packet.pdf)).

See [Tech Spec: Improve handling of BEAAM Appeals](https://github.com/department-of-veterans-affairs/caseflow/issues/16508).

A list of BEAAM appeals are [listed in this unmerged PR](https://github.com/department-of-veterans-affairs/caseflow/pull/8733/files) and recently discussed in [here](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/230#issuecomment-943519012).
PR #16853 enables Distinguishing BEAAM appeals programmatically.

* Appeals 31 and 38 were backfilled upon [the Board's request #118](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/118#issuecomment-657755102).
* Appeal 39 was backfilled due to [this request #203](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/203).
* The decision documents and dispatch tasks for the other BEAAM appeals were backfilled [here](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/118#issuecomment-943789432) based on decision document data [listed here](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/118#issuecomment-654855540). 
  - `BvaDispatchTask` was created so that an appeal reports a 'dispatched' status.
  - Judge and Attorney tasks were not created because the judge decision-drafting attorney are needed.
  - DecisionIssues were not created because they need to be extracted and confirmed.
  - Appeal 41 was backfilled [here](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/230#issuecomment-944311264)


```ruby
BeaamAppealConcern::BEAAM_CASE_IDS
=> [25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 50, 51, 53]
appeals = Appeal.where(id: BeaamAppealConcern::BEAAM_CASE_IDS);
appeals.map{|a| [a.id, a.intake.completed_at, a.request_issues.count, a.decision_issues.count, a.decision_document&.citation_number]}.sort
=> [
 [25, Tue, 31 Jul 2018 14:16:04 EDT -04:00, 1, 0, "18900013"],
 [26, Fri, 03 Aug 2018 14:22:30 EDT -04:00, 2, 0, "18900006"],
 [27, Fri, 03 Aug 2018 14:40:35 EDT -04:00, 2, 0, "18900014"],
 [28, Fri, 03 Aug 2018 14:51:46 EDT -04:00, 1, 0, "18900007"],
 [29, Mon, 06 Aug 2018 10:17:31 EDT -04:00, 3, 0, "18900005"],
 [30, Mon, 06 Aug 2018 10:23:21 EDT -04:00, 1, 0, "18900010"],
 [31, Mon, 06 Aug 2018 10:30:16 EDT -04:00, 1, 1, "18900015"],
 [32, Mon, 06 Aug 2018 10:32:23 EDT -04:00, 1, 0, "18900016"],
 [33, Mon, 06 Aug 2018 10:35:13 EDT -04:00, 1, 0, "18900012"],
 [34, Mon, 06 Aug 2018 10:38:17 EDT -04:00, 3, 0, "18900017"],
 [36, Mon, 06 Aug 2018 10:41:31 EDT -04:00, 1, 0, "18900011"],
 [37, Mon, 06 Aug 2018 10:49:17 EDT -04:00, 5, 0, "18900032"],
 [38, Mon, 06 Aug 2018 10:55:46 EDT -04:00, 1, 2, "18900021"],
 [39, Mon, 06 Aug 2018 10:58:01 EDT -04:00, 4, 4, "18900029"],
 [40, Mon, 06 Aug 2018 11:00:18 EDT -04:00, 1, 0, "18900030"],
 [41, Mon, 06 Aug 2018 11:01:52 EDT -04:00, 1, 0, "18900001"],
 [42, Mon, 06 Aug 2018 11:03:22 EDT -04:00, 1, 0, "18900008"],
 [43, Mon, 06 Aug 2018 11:08:29 EDT -04:00, 5, 0, "18900031"],
 [44, Mon, 06 Aug 2018 11:22:55 EDT -04:00, 5, 0, "18900003"],
 [45, Mon, 06 Aug 2018 11:26:17 EDT -04:00, 4, 0, "18900028"],
 [46, Tue, 07 Aug 2018 08:25:17 EDT -04:00, 3, 0, "18900009"],
 [50, Tue, 07 Aug 2018 15:01:02 EDT -04:00, 7, 0, "18900004"],
 [51, Tue, 07 Aug 2018 15:08:18 EDT -04:00, 1, 0, "18900002"],
 [53, Wed, 08 Aug 2018 13:36:58 EDT -04:00, 4, 0, "18900027"]]

appeals.map{|a| [a.id, a.status.status, a.tasks.pluck(:type,:status)]}.sort
=> [[25, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [26, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [27, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [28, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [29, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [30, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [31,
  :dispatched,
  [["JudgeDecisionReviewTask", "completed"], ["BvaDispatchTask", "completed"], ["BvaDispatchTask", "completed"], ["TrackVeteranTask", "completed"], ["RootTask", "completed"]]],
 [32, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [33, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [34, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [36, :dispatched, [["BvaDispatchTask", "completed"], ["RootTask", "completed"]]],
 [37, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [38,
  :dispatched,
  [["AttorneyTask", "completed"], ["JudgeDecisionReviewTask", "completed"], ["BvaDispatchTask", "completed"], ["BvaDispatchTask", "completed"], ["RootTask", "completed"]]],
 [39, :dispatched, [["AttorneyTask", "completed"], ["JudgeDecisionReviewTask", "completed"], ["BvaDispatchTask", "completed"], ["RootTask", "completed"]]],
 [40, :dispatched, [["BvaDispatchTask", "completed"], ["RootTask", "completed"]]],
 [41, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [42, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [43, :dispatched, [["BvaDispatchTask", "completed"], ["RootTask", "completed"]]],
 [44, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [45, :dispatched, [["BvaDispatchTask", "completed"], ["RootTask", "completed"]]],
 [46, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [50, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [51, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]],
 [53, :dispatched, [["BvaDispatchTask", "completed"], ["InformalHearingPresentationTask", "completed"], ["RootTask", "completed"]]]]
```