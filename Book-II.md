*As of 19 October 2026: each release is described as tagged; `main` has moved on since.*

Where we would multiply, Book II sets out rectangles. What we write as (a + b)² = a² + b² + 2ab, [II.4](https://github.com/dodecaplex-co/stoicheia/blob/main/book/II/04.md) states of a cut line: Euclid cuts a straight line AB at C, and the square on AB falls apart into the squares on AC and CB and two rectangles contained by AC, CB. The figure at a glance paints the two squares red and blue and the two rectangles yellow. Whether Book II is algebra in geometric dress has been argued since Sabetai Unguru's paper of 1975, and [the reading list](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/reading.md#was-book-ii-algebra) gives both sides. All fourteen propositions are proved in Lean beneath Heath's sentences, and the [`book-II` release](https://github.com/dodecaplex-co/stoicheia/releases/tag/book-II) brought them out on 16 October 2026.

## How the book ends

**Why cut a straight line so?** [II.11](https://github.com/dodecaplex-co/stoicheia/blob/main/book/II/11.md) cuts AB at H so that the rectangle contained by AB, BH equals the square on AH, the cut later called the golden section. Euclid needs it for a pentagon in Book IV, and Heath, in 1908, reads history in that: "As the solution of this problem is necessary to that of inscribing a regular pentagon in a circle (Eucl. IV. 10, 11), we must necessarily conclude that it was solved by the Pythagoreans" (vol. 1, p. 403). The figure at a glance draws AB 144 long and AH 89, two neighbours among the Fibonacci numbers, so its yellow rectangle is 144 by 55, or 7,920, and its yellow square 89 by 89, or 7,921. They miss by one, as near as whole numbers come, for none make the cut exactly; Euclid's construction does.

**"Whether right-angled or not."** I.47 settles the right-angled triangle; [II.12](https://github.com/dodecaplex-co/stoicheia/blob/main/book/II/12.md) and [II.13](https://github.com/dodecaplex-co/stoicheia/blob/main/book/II/13.md) take the obtuse angle and the acute, and say exactly how much the square on the third side gains or loses. When the angle BAC is obtuse and BD is drawn perpendicular to CA produced, the square on BC is greater than the squares on BA, AC by twice the rectangle contained by CA, AD. At an acute angle it falls short, by twice a like rectangle. Together they are what we call the law of cosines, and Heath calls them "supplementary to I. 47" (vol. 1, p. 409). Heron turned II.12 round, as I.48 turns I.47, so that a square too great makes the angle obtuse (Heath, from an-Nairīzī, vol. 1, p. 405).

**How do you square a figure?** [II.14](https://github.com/dodecaplex-co/stoicheia/blob/main/book/II/14.md) ends the book. Euclid makes a rectangle BD equal to the figure by I.45, produces BE to F so that EF equals ED, bisects BF at G, describes the semicircle BHF about G, and produces DE to meet it at H. The square on EH is equal to the rectangle. Heath calls this "the equivalent of the extraction of the square root", and says that II.14 "completes the theory of *transformation of areas* so far as it can be carried without the use of proportions" (vol. 1, p. 410). Where Euclid draws a semicircle, our proof draws the whole circle about G.

## The rectangle contained by two straight lines

**Euclid never asks whether two rectangles contained by equal straight lines are equal.** He takes it for granted each time he says, as in II.1, "BH is the rectangle A, BC, for it is contained by GB, BC, and BG is equal to A". In our foundations "the rectangle contained by AB, CD" is an area, `rect A B C D`, defined from the two lengths, not assumed, and "the square on AB" is `sq A B`. We prove once, from I.4 and I.34, that rectangles contained by equal straight lines are equal, and that a rectangle Euclid draws is the rectangle contained by its sides, a step Book II takes again and again.

**"HF, CK, AG, GE are the whole ADEB."** Euclid sees the four pieces of II.4 fill the square; Lean sees no figure. Our areas add by one rule, System E's Diagram-area 2: a straight line from a corner of a triangle to a point between the ends of the opposite side cuts it into two that make up the whole. So our proof says where each point lies (G, where CF crosses BD, lies between B and D) and names each piece by its corners in order; in another order the same letters could name figures that overlap, or reach outside the square ([Book II's introduction](https://github.com/dodecaplex-co/stoicheia/blob/main/book/II/index.md#areas)).

Book I held the parallel postulate back until I.29; Book II uses it in every proof: II.10's directly, where Euclid calls on it, and the others through the propositions they cite ([certificate](https://github.com/dodecaplex-co/stoicheia/blob/main/CERTIFICATE.md#book-ii)).

## Two statements that said less than Euclid

Euclid's [II.1](https://github.com/dodecaplex-co/stoicheia/blob/main/book/II/01.md) cuts a straight line into "any number of segments whatever"; his figure cuts it at two points, D and E, and so did the released theorem. His II.14 squares any rectilineal figure; the released theorem took two triangles, the figure of I.45's proof, and stopped where Euclid stops, at "the square which can be described on EH", with no corner of it drawn.

On `main` a companion beside II.1 cuts the line at any number of points, in order, and companions beside II.14 square any figure given with its triangles, even one with a hole or in several pieces; one draws all four corners of the square. Heath says any rectilineal area "can of course be resolved into triangles" (vol. 1, p. 347); we do not prove that, nor that another cutting gives the same sum ([II.14's gaps](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/reports/gaps-book-II.md#ii14)).

## In your own Lean

With `book-III` pinned as [Home](Home) shows, II.11 cuts a straight line in the golden section:

```lean
import Elements.BookII.Prop11

example {A B : Elements.Point} (h : A ≠ B) :
    ∃ H : Elements.Point, Elements.Between A H B ∧
      Elements.rect A B B H = Elements.sq A H :=
  Elements.BookII.Prop11 h
```

The companions of II.1 and II.14, `Prop1.general` and `Prop14.square` among them, wait for the [consolidation release](Consolidation-Release).

[← All releases](Releases) · [Next: Book III →](Book-III)
