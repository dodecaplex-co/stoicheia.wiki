*As of 19 October 2026: each release is described as tagged; `main` has moved on since.*

**A pentagon in a circle.** Book IV's sixteen propositions fit rectilineal figures and circles to one another. Give Euclid a circle, and he draws in it and about it a triangle with the angles of any triangle you name, a square, and an equilateral and equiangular pentagon, and in it a hexagon, whose side is the radius, and a fifteen-angled figure. About and in each of the first three he draws a circle. None of Book IV is in Lean yet: it begins after the [consolidation release](Consolidation-Release).

## The pentagon, from Books II and III

**"Double of the remaining one."** The pentagon starts from IV.10's triangle, whose two angles at the base are each double the angle at the top (Heath, vol. 2, p. 96). Its three angles make five top angles, and also two right angles (I.32), so the top angle is a fifth of two right angles; in a circle it stands on a fifth of the circumference.

To build the triangle, Euclid cuts a straight line AB at C so that the rectangle AB, BC equals the square on CA, the golden section of [II.11](https://github.com/dodecaplex-co/stoicheia/blob/main/book/II/11.md). He draws the circle about A through B, fits into it BD equal to AC (IV.1), and draws the circle through A, C and D (IV.5). The square on BD now equals the rectangle AB, BC, so [III.37](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/37.md) shows that BD touches that circle, and [III.32](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/32.md) turns the touching into equal angles in the alternate segment. IV.1 and IV.5 are Book IV's own; the rest are proved already.

IV.11 inscribes in the circle a triangle ACD with those angles (IV.2), then bisects its angles at C and D by CE and DB. The three angles have become five equal ones, and equal angles stand on equal circumferences (III.26), subtended by equal straight lines (III.29): the pentagon ABCDE is equilateral. For its angles Euclid adds circumferences: AB equals DE, so "let BCD be added to each" (Heath, vol. 2, p. 101), and the angles standing on the wholes are equal (III.27).

Augustus De Morgan, as Heath reports, found Euclid's method "not so natural". Heath looks at the figure, which shows the whole pentagram but one line, BE: "I think we shall conclude", he writes, that the method is "nearer to that used by the Pythagoreans, and therefore of much more historical interest" (vol. 2, p. 101).

**Adding is a theorem here.** We measure a circumference by twice the angle standing on it, so "added to each" takes a proof: `Circumference.add`, proved and waiting in `Staging`, from I.32 and III.22.

## A figure for the astronomers

IV.16 closes the book. From a point A of a circle Euclid fits in AC, the side of an equilateral triangle, and AB, the side of an equilateral pentagon, and counts the circle in fifteenths. The circumference ABC, a third of the circle, holds five of them, and AB, a fifth, holds three, so BC holds two. [III.30](https://github.com/dodecaplex-co/stoicheia/blob/main/book/III/30.md) bisects BC at E, and BE is a fifteenth of the circle.

**Why fifteen?** Proclus, as Heath reports, saw astronomy in it. Inscribe the figure "in the circle through the poles", and the poles of the equator and the zodiac "are distant from one another by the side of the fifteen-angled figure". The straight side subtends a fifteenth of the circle, an angle of 24 degrees at the centre. Until Eratosthenes, Heath adds, this angle was "generally accepted as the correct measurement of the obliquity of the ecliptic" (vol. 2, p. 111). Euclid's methods give regular figures of 3, 4, 5, 6 and 15 sides, and their doublings; Carl Friedrich Gauss showed that one of 17 can be drawn too, and Felix Klein's [*Famous Problems*](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/reading.md#klein1897famous) gives his construction.

## Words before proofs

Book IV will open with its brief, fixing what Euclid's new words mean in Lean, approved before any proof begins ([#97](https://github.com/dodecaplex-co/stoicheia/issues/97)). A figure is circumscribed about a circle when "each side of the circumscribed figure touches the circumference of the circle" (Def. IV.4; Heath, vol. 2, p. 78). Book III's touching is said of a whole straight line, so the brief must keep the point of contact on the side itself. Then each proposition is stated in Lean, with `sorry` where its proof will go, and anyone may [take one up](https://github.com/dodecaplex-co/stoicheia/blob/main/CONTRIBUTING.md).

[← All releases](Releases) · [Back to Home](Home)
