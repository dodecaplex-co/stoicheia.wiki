*As of 19 October 2026: each release is described as tagged; `main` has moved on since.*

The next release has no tag and no date yet ([#38](https://github.com/dodecaplex-co/stoicheia/issues/38)). It will publish Books I to III again, every statement that said less than Euclid widened to say what he says. Only the mixed angles of III.16 and III.31 may stay short, said plainly on their pages.

**"If the segment AEB be applied to CFD."** So Euclid proves III.24, that similar segments of circles on equal straight lines are equal: he lays one segment on the other, A on C and AB along CD, and they coincide. The III.24 released with [Book III](Book-III) lays nothing down; it compares radii. The new proof builds Euclid's application point by point, assuming no motion beyond the superposition of I.4 and I.8. For each point P on E's side of AB, I.22 builds a triangle on CD, on F's side, with its other sides equal to AP and BP. I.7 fixes the third corner: no other point on that side has those distances from C and D.

## Already on `main`

**Seven statements widened.** Nineteen companion theorems widen seven released statements ([Releases](Releases) lists them); a project pinned to `book-III` has only the released forms.

**"Instead of letters."** So Oliver Byrne's title of 1847 promised. Our figures at a glance now have both: Byrne's colours and Heath's letters, 599 of them on the 99 figures, so the yellow angle at B in I.5 is the angle ABC of the proof.

**Every proof checked twice more.** Lean's leanchecker, by Kim Morrison and Sebastian Ullrich, replays the whole library through Lean's kernel, and Chris Bailey's nanoda, written apart from Lean, checks the export that Henrik Böving's leanexport writes. Our warm thanks to all four.

## Waiting in `Staging`

`Staging` holds new statements waiting to join the edition, and nothing in the edition imports it. Those below are proved, and each needs its review record, page and commentary; others, written for the coming axiom that every circle has a centre, still carry `sorry`.

**"Given a segment of a circle."** Like Euclid's, the new III.25 is given only the segment, not the whole circle. It finds his E in each of his three cases, and `Prop25.complete` shows the circle drawn is the segment's own.

**Diameters too.** The new companion of III.14 measures each distance to the foot of the perpendicular, so a diameter, at no distance from the centre, is included, and III.15's two clauses hold for every straight line in the circle.

**An angle less than every acute angle.** A [prototype](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/reports/mixed-angles-prototype.md) makes the horn-like angle of III.16 an object of its own, compared with a rectilineal angle by small circles about its vertex, with no numbers. Astra, an OpenAI model run in ChatGPT, proposed the design, and it needs no new axiom. The prototype was challenged, independently verified and approved on 18 October. Its proofs stay in `Staging` while [#57](https://github.com/dodecaplex-co/stoicheia/issues/57) decides adoption. The move needs definitions in the foundations, wider statements, review records and pages.

## What the tag waits for

**Passage by passage.** A review record at the stage full accounts for every passage of Euclid's proof: carried by the Lean beneath it, or, if not, why not. Books I and II reached it on 19 October; Book III's 37 follow its last moves ([#29](https://github.com/dodecaplex-co/stoicheia/issues/29)).

**A checklist, a checker and an audit.** The [acceptance checklist](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/ACCEPTANCE.md) has a checker, whose [report](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/reports/acceptance-books-I-III.md) lists every item still failing, proposition by proposition; most now wait on Book III's records. Every proof still checks. Its test that every Lean name is declared follows Patrick Massot's `leanblueprint checkdecls`, with our thanks. An AI model of a third family, neither Anthropic's nor OpenAI's, is auditing the reviewers' verdicts, Books I and II first ([#36](https://github.com/dodecaplex-co/stoicheia/issues/36)).

**Read cold again.** Last, Astra and a reader new to the work will each score the finished books out of 100 against the README's goal, as Astra did on 17 October, when it gave Books I, II and III 90, 85 and 80. About 95 means a reader of any page can tell what Euclid claims, what the Lean proves, how each step of his appears in it, and what it added, changed or left out ([the standard](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/PROGRAM.md); [#47](https://github.com/dodecaplex-co/stoicheia/issues/47)). Book IV begins after this release.

[← All releases](Releases) · [Next: Book IV →](Book-IV)
