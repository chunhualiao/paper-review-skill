# Feature Matrices, System Diagrams, and Technical Assessment

Use this guidance when a paper compares approaches, describes a multi-stage
method, or presents distinct solutions. Scale the detail to the review scope.

## Motivation and Positioning

Choose specific capabilities that explain the gap and relate to the paper's
claimed contributions. Give each approach its own row, including the paper
under review. Give each capability its own column. Use the same status
vocabulary throughout and explain it beside the table. This fictional
scheduling example illustrates the format.

| Approach | Time zone conversion | Conflict detection | Recurring meetings |
| --- | --- | --- | --- |
| Calendar A | Yes | — | — |
| Calendar B | ? | Yes | — |
| Proposed scheduler | Yes | Yes | Limited |

**Yes** means the cited evidence shows the capability. **Limited** means
partial, narrower, or modeled coverage. **—** means outside the scope
described by the source. **?** means the available evidence is inconclusive.
Explain important qualifications below the table and cite the sources. Avoid
grouping tools in a row when their feature coverage differs. State which
combination of features prior work leaves open and what the paper demonstrates.
Limit claims about the field to the references actually checked.

## End-to-End System Diagram

Trace the inputs, main stages, handoffs, decisions, and outputs. Label arrows
with the data or control passed between stages when the labels clarify the
mechanism. Show separate measurement, tuning, or evaluation paths when the
paper uses them. Identify the source sections or figures in the caption and
label a reviewer reconstruction as such. Match orientation to the display
width and check that the labels are readable in the live review.

Store the diagram in the paper's artifact directory and reference it in
`final_review.md` with descriptive alt text and a relative image path. Follow
[the Markdown rendering guidance](markdown-rendering.md) for supported formats.
Keep the prose walkthrough for assumptions and details the diagram cannot show.

## Assess Each Solution

Identify the concrete challenge and the solution the authors use. For each
pair, answer three questions with paper anchors:

- **Technical appropriateness.** Does the solution fit the problem, constraints,
  and available interfaces?
- **Technical soundness.** Are the method, assumptions, controls, and reasoning
  valid? Identify failure cases and sources of error that matter.
- **Effectiveness.** What did the experiments demonstrate, for which conditions,
  and what remains uncertain? Distinguish measured outcomes from hypothesized
  mechanisms and claims that lack direct validation.

When the paper introduces methods and also uses them to make application
changes, assess those changes individually if they are central to the evidence.
Use the general Technical Soundness section for cross-cutting concerns and
interactions across methods.

## Revise a Delivered Review

For a targeted revision, update `final_review.md` and any affected visual and
audit artifacts. Use the existing source and stage evidence where it still
applies. Refresh the timing summary and rerender the HTML with the artifact
root. Preserve existing saved Q&A, including its provenance, if rendering would
replace it. Verify that the live page and embedded audit copy agree and that
the live page shows the requested table or diagram alongside one Q&A form.
Check table readability at the expected viewport widths.
