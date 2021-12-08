Some appeals are marked **AOD**, or **Advance on Docket**.

AOD cases represent the highest-priority cases. Veterans can be "advanced on the docket" due to age, financial hardship, terminal illness, etc., and therefore skip ahead in the line.

AOD status is automatic when a Veteran reaches 75 years of age, while other reasons require that the Veteran file a motion.

The logic for whether an appeal is considered AOD is mostly encapsulated in [Appeal#aod?](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/appeal.rb#L287-L296) (which also looks for [AdvanceOnDocketMotions](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/advance_on_docket_motion.rb), and in [LegacyAppeal#aod?](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/legacy_appeal.rb#L92-L98) (which ultimately [comes from VACOLS through AppealRepository](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/repositories/appeal_repository.rb#L671-L673)).