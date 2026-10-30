*As of 19 October 2026: each release is described as tagged; `main` has moved on since.*

Book I opens with two circles, each drawn through the other's centre, and closes with Pythagoras' theorem and its converse. Heath sees three sections in it (vol. 1, p. 308): triangles, and how their sides and angles compare, up to I.26; parallels, from I.27; and from I.35 on, areas that are equal without being congruent.

All 48 are proved in Lean, and the tag [`book-I`](https://github.com/dodecaplex-co/stoicheia/releases/tag/book-I) keeps them as released on 15 October 2026. Start with [the definitions and postulates](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/front.md) and [I.1](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/01.md).

## Three propositions to open first

**A square root in the first proposition.** The two circles of [I.1](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/01.md) cross by a named rule, `circles_meet` ([Home](Home)), and the rule does real work. In the plane of points with rational coordinates all five postulates hold, yet these two circles slip past each other without meeting, for C's coordinates need √3, as Robin Hartshorne shows in *Geometry: Euclid and Beyond* (2000). So the rule says the plane has the square roots that ruler and compass need.

**Twenty-eight propositions before the parallel postulate.** Euclid first calls on Postulate 5 in [I.29](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/29.md), and our proofs hold it back as long. The [certificate](https://github.com/dodecaplex-co/stoicheia/blob/main/CERTIFICATE.md#book-i) bears it out: the proofs of I.1–I.28 do not use it, and an automatic check fails if any of them does. I.31's proof does without it too: I.23 copies the angle, and I.27 proves the straight lines parallel. Heath, looking back on twenty centuries of attempts to prove the postulate, honours the choice: "we cannot but admire the genius of the man who concluded that such a hypothesis, which he found necessary to the validity of his whole system of geometry, was really indemonstrable" (vol. 1, p. 202).

**One parallel, and a windmill.** In [I.47](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/47.md) Euclid describes a square on each side of a right-angled triangle, the figure often called the windmill, and draws one straight line, AL, through A parallel to the sides BD and CE of the square on BC. It cuts that square into two parallelograms, each equal to one of the smaller squares. In the figure at a glance, count the little squares: 9 in yellow and 16 in blue make 25 in red. Euclid's proof holds for every right triangle, and never counts. Arthur Schopenhauer called it "a mouse-trap proof"; Heath calls it "a veritable *tour de force* which compels admiration, notwithstanding the ignorant strictures of Schopenhauer" (vol. 1, p. 354).

## Two statements that said less than Euclid

As released, [I.40](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/40.md) took two equal bases meeting end to end, with the vertices apart, though its enunciation allows any equal bases on one straight line. [I.45](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/45.md) made a parallelogram equal to two triangles without checking that they make up a figure. Companion theorems beside them on `main` now say all that Euclid says.

**A proposition from another hand.** Heath prints all of I.40 in square brackets. A papyrus fragment of the second or third century runs straight from I.39 to I.41, and from it J. L. Heiberg showed that I.40 was added by someone who thought I.39 should have a partner, "although Euclid nowhere uses I. 40" (Heath, vol. 1, pp. 51 and 338). Our `Prop40.general` takes the equal bases anywhere on the line, even overlapping, and lets the two vertices be one point. Where the proof Heath prints ends "the greater to the less: which is impossible", ours, as in I.39, argues directly: the equal areas put F at D.

**One triangle after another.** Euclid cuts his four-sided figure into two triangles, makes a parallelogram equal to the first by I.42, and applies a second, equal to the other, by I.44. Oliver Byrne draws it for three. Our companions repeat that second step for every further triangle, and `Prop45.apart` takes any figure given with triangles that lie apart, even a figure with a hole. A figure comes with its triangles here: we do not prove that every rectilineal figure can be so cut, or that another cutting gives the same area. David Hilbert proved the second, for his measure of area.

## Where a rule already says what Euclid proves

**A triangle picked up and laid down.** In [I.4](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/04.md) and [I.8](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/08.md) Euclid lifts a triangle and lays it on another, and Heath thinks he did it unwillingly: "Euclid obviously used the method of superposition with reluctance". Jacques Peletier saw the danger in 1557: if superposition were allowed as a proof, it "could equally well have been used in I. 2, 3" (Heath, vol. 1, p. 249). We take the move as one named rule, in LeanEuclid's form, and a policy of the certificate allows it in I.4 and I.8 alone. The formal model shows that the rule holds in the ordinary plane, so it brings no contradiction.

The rule is strong, all the same. It lets a proof build on the corners it places, as System E's own rule does not, and so it could carry the content of I.2 and I.3 ([the overlap catalogue](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/reports/overlaps.md#i2-and-i3)); code that imports `Elements` is bound by no policy. Our [I.23](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/23.md) goes Euclid's way: I.20 supplies the inequalities for I.22 to build the triangle, and I.8 gives the equal angles. It rests on the rule through I.8 and I.20, so it shows his argument works within our rules, not that I.23 holds without them.

**A point at random, but not too far.** In [I.5](https://github.com/dodecaplex-co/stoicheia/blob/main/book/I/05.md), the *pons asinorum*, Euclid takes F "at random" on BD, and in the next breath cuts off from AE "the greater" a straight line equal to AF "the less". So F must be nearer A than E is. Our first proof got that from Circle 2, a rule of System E that already says what III.2 proves. Now a circle about A through E, and the order of the points, keep F near, and no proposition of Book I rests on Circle 2.

## In your own Lean

Pin `book-I` for Book I as first released, or `book-III`, which holds it too ([Home](Home)); [Releases](Releases) gives what has changed since.

[← All releases](Releases) · [Next: Book II →](Book-II)
