When a veteran fills out their AMA form, they have the option to opt-in issues from their legacy appeals to move them from VACOLS to AMA.

When a claims assistant is first intaking an AMA review, they indicate whether the veteran selected the SOC/SSOC opt-in option.  Next when they add issues, they'll get the option to connect each issue to a legacy issue.  This is not available for unidentified issues.

The legacy issues that appear for selection depend on whether the veteran select yes to opt-in, or not.

When a request issue is connected to a legacy issue, the regular timeliness requirement that the decision date is within 372 days of the receipt date is waived, and instead the request issue is subject to the legacy issue eligibility requirements below.  See [[Request issue eligibility requirements]] for more information.

## Veteran did not select to opt-in their legacy issues
In this case, only the eligible issues are shown to the claims assistant for connecting to the AMA request issue. 
 Appeals that are not eligible but have active issues are not shown.  In this case, if an AMA issue gets connected to a legacy issue, the AMA issue is marked as ineligible with the reason: "legacy_issue_not_withdrawn".  This is to prevent the issue from being processed in both systems.

## Veteran selected to opt-in their legacy issues
In this case, the claims assistant will see issues for all legacy appeals that are eligible for opt-in, as well as all legacy appeals for the veteran that still have at least one active issue.  Both the legacy appeal and issue have to be eligible for opt-in, otherwise the AMA issue will be closed as ineligible with the reason: "legacy_appeal_not_eligible".

In order to opt-in an issue, both the legacy appeal **AND** the issue need to be eligible.

### Appeal level eligibility
- The appeal's eligibility can be determined with the SOC date **OR** the NOD date.
  - SOC date
    - The appeal is eligible if the SOC date was within 60 days before the receipt date, but not before AMA was launched on February 19, 2019.
    - If there's no SOC date, it is eligible if any SSOC dates meet this requirement.
  - NOD date
    - The appeal is eligible if the NOD date is within 372 days before the receipt date.

### Issue level eligibility
- Active issues are eligible
  - An issue is considered active if it's parent legacy appeal is still active (it does not have a status of "Complete")
  - AND the issue does not have a disposition, or it's remanded and the legacy appeal is remanded
  - To be in remand, the issue needs a disposition of "remanded" or "manlincon_remand", and the parent legacy appeal needs a status of "Remand"
- Closed issues
  - If the issue's disposition is "failure to respond", then it's eligible if the close date is after the legacy appeal's SOC date.
  - If there's no SOC date, it is eligible if any SSOC dates meet this requirement.
  - All other closed issues are ineligible.

## Timeliness exemptions
Currently, timeliness exemptions do not usually apply to legacy issue opt-in eligibility unless they are requested for "good cause".  There is currently one good cause timeliness exemption.

### Good Cause related to COVID-19
This applies to Higher Level Reviews and Supplemental Claims, but not Appeals.  If a timeliness exemption is requested for reasons related to COVID-19, the following timeliness eligibility changes occur:

**Legacy Appeal**
- If the NOD date is greater than 372 days old, the legacy appeal is still eligible if it is on or after March 1, 2019.
- If the SOC or SSOC dates are older than 60 days old, the legacy appeal is still eligible if one of those dates is on or after January 1, 2020.

**Legacy Issue**
- If an issue has a disposition of "failure to respond", it is eligible regardless of when that disposition was added relative to the SOC or SSOC dates.

Otherwise all the same eligibility checks still apply.