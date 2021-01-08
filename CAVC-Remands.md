# Summary

After a decision has been drafted at the Board and the appellant believes the Board erred in it's decision, the appellant has the option to appeal that decision with the United States Court of Appeals for Veterans Claims (CAVC). CAVC then reviews the Board's decision. CAVC's review is based on the record before the agency and arguments of the parties, which are presented in written brief. CAVC does not review new evidence. 

When an ama cavc remand is processed in caseflow, a new appeal stream off of the original is created with the type `Court Remand`. This appeal shares the same docket number as the original appeal. A `CavcTask` is immediately created to handle all cavc related tasks that need to be completed before the case can be sent to distribution. The first task that the CAVC Litigation Support team is the `SendCavcRemandProcessedLetterTask`. Once this letter has been sent to the veteran, the CAVC lit support team can mark this task complete, which puts the case on hold for 90 days while waiting for a response by opening a `CavcRemandProcessedLetterResponseWindowTask`. Once the veteran responds with how to proceed with the case, the CAVC Litigation Support team can send the case to appropriate branches or teams, grant an extension request, or send the case directly to distribution.

CAVC Cases are considered to be high priority in caseflow. These cases are marks with red lettering in users' queues and case details and are treated as [high priority when distributing cases to judges](https://github.com/department-of-veterans-affairs/caseflow/wiki/Automatic-Case-Distribution#priority).

## Supported CAVC Decision Types
1. Remand - When a case is remanded by CAVC, it means the VA has made errors in its decision that require the case to be sent back to the Board and corrected. There are a few types of remands detailed in the next section.

## Supported Remand Subtypes
1. JMR (Joint Motion for Remand) - All of the decisions on the original appeal are being remanded
1. JMPR (Joint Motion Partial Remand) - Some of the decisions on the original appeal are being remanded
1. MDR (Memorandum Decision on Remand) - The appeal is being remanded, but the Court has not returned the mandate to the Board yet. 

## Future Work
1. Supporting CAVC Straight Reversals
1. Supporting CAVC Death Dismissals
1. Supporting subsequent extension requests