Oftentimes, developers, product, and training alike will find themselves needing something specific to test&mdash;maybe a case to dispatch, or an AOD appeal? Fear not: this document seeks to answer those questions!

## Some features you may want to use:
* **Add a substitute appellant**: Enable the `recognized_granted_substitution_after_dd` [[feature flag|Adding a Feature Flag with FeatureToggle]], log in as a Clerk of the Board user ("Clark Bard" in dev), and then visit [an appeal which has been dispatched](#an-appeal-which-has-been-dispatched).

## An appeal which has been dispatched

### In the UI
1. Log in as a [BVA Dispatch user](https://github.com/department-of-veterans-affairs/caseflow/wiki/BVA-Dispatch) like `BVAGWHITE`
2. Go to their queue and click on the "Completed" tab. [CaseflowDemo.com link](https://www.caseflowdemo.com/queue?tab=completed_person&page=1)
3. Pick a case and copy the link

### In the Rails console
```ruby
original_appeal = FactoryBot.create(:appeal, :dispatched,
  associated_judge: JudgeTeam.first.judge,
  associated_attorney: JudgeTeam.first.attorneys.first);
FactoryBot.create_list(:request_issue, 2, :rating, :with_rating_decision_issue,
  decision_review: original_appeal,
  veteran_participant_id: Veteran.first.participant_id
);
# Then go to /queue/appeals/THIS_UUID_BELOW
original_appeal.uuid
```