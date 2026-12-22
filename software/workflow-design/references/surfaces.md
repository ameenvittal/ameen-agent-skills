# Choose a surface by the decision it supports

Use these as competing hypotheses. Confirm them against the product's audience and constraints.

| Observed need | First candidate | Reason to change |
| --- | --- | --- |
| Same records, different subset or order | Filter, optionally saved as a view | Separate ownership or lifecycle may justify a queue |
| Process many similar items | List with stable order, row actions, detail preview | Mandatory evidence review favors full detail with next/previous |
| Compare items across fields | Table with aligned units and persistent headers | On phones prioritize identity and decisive fields, then disclose remaining data |
| Understand progress over time | Timeline or calendar | A simple due date can remain in a list |
| Revisit a complex task later | Addressable page with draft and resume | Quick local edits can stay inline |
| Occasional irreversible decision | Explicit confirmation naming object and consequence | Reversible low-risk changes may benefit from undo |
| Monitor exceptions | Actionable queue with owner and age | A count can suffice when existing work lists already handle resolution |
| Explain or sell a product | Show the actual task and result near the promise | Returning users may need direct entry into work |

## Worked rethink · failed invoice exports

Assume an existing invoice list, detail view and account settings. A finance clerk needs to resolve failures while processing invoices.

Current path — notice a dashboard count → settings → export log → copy invoice number → find invoice → correct it → return to log. Losing the record between views creates the problem.

Option A reuses the list. Zero new routes. Give the filter a shareable URL and restore it on Back.

    Invoices                    [New invoice]
    [All] [Needs attention 3]   [Search invoices]
    INV-41  Bay Bikes  $80   Missing tax code   [Fix tax code]
    INV-42  Oak Books  $45   Checking export    [View details]

    After Fix tax code
    INV-41 / Tax code     [Select code]
    [Cancel]              [Save and export]

Show the last action only if submission is safe. When remote acceptance is uncertain show the latest check and offer reconciliation instead. After success retain a short confirmation and move focus predictably before removing a resolved row. Keep the user’s position.

Option B adds one exception queue for a different operator.

    Export issues       [Assigned to me] [Oldest first]
    INV-41  Missing tax code  2h   | Evidence and invoice
    INV-63  Missing account   1h   | [Assign] [Open invoice]

    After Assign
    INV-41  Assigned to Jo         | [Next issue]

Choose A for the same clerk and object. Choose B when ownership, aging and handoffs are work in their own right. On a narrow screen replace the split pane with a detail step that preserves list filters and scroll.

## Multi-step forms

Group questions by dependency and what the user knows at that moment. Frequent expert entry can favor one compact form. Unfamiliar branching questions can favor a sequence. For consequential submission show a review step with specific edit links, restore answers on return, recompute dependent fields and ask newly required questions. Identify omitted answers clearly. Place validation beside the field and link a summary to invalid controls on long forms. Preserve valid input on failure.
