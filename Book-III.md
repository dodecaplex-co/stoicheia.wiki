*As of 19 October 2026: each release is described as tagged; `main` has moved on since.*

Book I drew circles to find points; [Book III](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/index.md) studies the circle itself. It opens by finding the centre of a given circle with Book I's two tools, a bisection and a right angle ([III.1](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/01.md)). It finds that the angle at the centre is double of the angle at the circumference, when the angles have the same circumference as base ([III.20](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/20.md)) and that the angle in a semicircle is right ([III.31](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/31.md)). It ends with the rectangles of [III.35](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/35.md) and [III.36](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/36.md), together what is now called the power of a point, and [III.37](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/37.md), which turns III.36 round.

The [`book-III` tag](https://github.com/dodecaplex-co/stoicheia/releases/tag/book-III), of 17 October 2026, proves all 37 beneath Heath's sentences, even III.12, which Heath brackets as not Euclid's: Heron's proof, he judges, made into a proposition by Theon or another editor (vol. 2, p. 28). On `main`, 31 statements say everything Euclid says; six fall short, as below.

## Three propositions to open first

**"Another straight line cannot be interposed."** In [III.16](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/16.md) the straight line AE, at right angles to the diameter at A, falls outside the circle, yet so close to it that, turned about A however little, it cuts the circle. Euclid's enunciation ends on the angle between AE and the circle, called horn-like by Proclus, less than any acute rectilineal angle. Why mention such angles at all? Heath's guess is that "Euclid thought that an allusion to them would be expected of him" (vol. 2, p. 39). Our angles have two straight arms, so our III.16 leaves that clause as Euclid's sentence, unchecked, and proves what he proves it by: every other straight line through A has a point within the circle.

**Why carry BA through to F?** In III.31 the radii EA, EB, EC cut the triangle ABC on the diameter BC into two isosceles triangles, so the angle BAC is equal to the other two angles of the triangle together. So is the exterior angle FAC. Two equal angles side by side on the straight line BF are right, by Definition I.10: the circle has brought us back to Book I.

**"This accounts for the form of III. 36."** III.36 steps outside the circle, to a point D: the rectangle contained by the whole of a straight line that cuts the circle and its part outside is equal to the square on the straight line DB that touches it. A modern text would take the touching line as a limit of cutting ones. Euclid proves it apart, and Heath explains why: "Euclid and the Greek geometers generally did not allow themselves to infer the truth of a proposition in a *limiting case* directly from the general case including it, but preferred a separate proof of the limiting case" (vol. 2, p. 75).

## Exactly what is proved

**How long is a circumference?** In Heath's English a circumference is usually an arc. With no length for a curve, we measure one by twice the angle standing on it, a measure with no radius in it: quarters of circles of radius 1 and 2 both measure a right angle, though one is twice as long. In one circle or in equal circles, where Euclid compares them, the measure says exactly when two are equal. Because the measure ignores the radius, III.26 and III.27 could be proved without "in equal circles"; we keep his hypothesis so that they say what he says.

**Where is the centre?** Euclid's Definitions I.15 and I.16 give every circle a centre. In our foundations a circle is a primitive object: Postulate 3 draws circles with centres, but no axiom yet says every circle has one, so most statements take the centre as a hypothesis. An approved axiom will give it ([#59](https://github.com/dodecaplex-co/stoicheia/issues/59)), and nineteen propositions will then drop the hypothesis ([Releases](Releases)).

**Where the statements stop short.** Three are restricted:

- [III.14](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/14.md) asks, as Euclid's proof does, that neither straight line pass through the centre, so it says nothing of diameters.
- [III.15](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/15.md) proves the diameter greatest only when a straight line farther from the centre than BC is also given, as in Euclid's figure; it never shows that one exists.
- [III.25](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/25.md) is handed the whole circle and its centre, where the problem gives only a segment, since our segment includes its circle.

Three are proved in part:

- III.16 and III.31 leave their angles made by a straight line and a circumference in Euclid's words.
- [III.24](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/24.md) proves the circles equal and the circumferences equal in measure, not that one segment laid on the other coincides with it.

**"One on each side of the least."** So III.8 ends, yet Euclid's figures compare the straight lines on one side of the diameter only, and at the tag so did our [III.7](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/07.md) and [III.8](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/08.md); our [III.17](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/17.md), like Euclid's proof, began only from a point outside the circle. On `main` a companion beside each takes every case his words allow.

**Whose argument?** Of the 37 proofs, 31 follow Euclid's argument, 5 follow it with one step changed (III.8, III.21, III.26, III.27, III.29), and III.24 argues by radii.

**When does the parallel postulate come in?** At III.14, through the squares of I.46 and I.47; III.1–III.13 and III.16–III.19 do without it.

**Does a rule already say it?** For three propositions, yes. System E's Circle 2 already contains III.2, and our tacit rules contain III.5 and III.6 (III.6 by two of them together). Our III.5 and III.6 rest on those rules, so they show that Euclid's argument works within them, not that the propositions hold without them; no proposition rests on Circle 2 ([the overlap catalogue](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/reports/overlaps.md)).

## In your own Lean

With `book-III` pinned ([Home](Home)), the angle in a semicircle is `Elements.BookIII.Prop31`, and Euclid's porisms to III.1 and III.16 are `Prop1.porism` and `Prop16.porism`. Wider statements of III.14, III.15, III.24 and III.25 are proved in `Staging`, the repository's library of new statements waiting to join the edition, which nothing in the edition imports. The mixed-angle prototype for III.16 and III.31 was challenged, independently verified and approved on 18 October; its proofs stay in `Staging` while [#57](https://github.com/dodecaplex-co/stoicheia/issues/57) decides adoption ([the consolidation release](Consolidation-Release)).

[← All releases](Releases) · [Next: the consolidation release →](Consolidation-Release)
