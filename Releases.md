*As of 19 October 2026: each release is described as tagged; `main` has moved on since.*

A release is a tag: the edition as it stood on its day, fixed, to cite, read or build on. There are three, one for each book, a day apart. `main` is the edition as it stands today, and the book pages here follow it.

## The three tags

### [`book-I`](https://github.com/dodecaplex-co/stoicheia/releases/tag/book-I), 15 October 2026

**Forty-eight propositions, each with its certificate.** All of [Book I](Book-I), each proof under Euclid's sentences in Heath's words, with two figures, a commentary, and a certificate listing every axiom it rests on. Two statements, I.40's and I.45's, said less than Euclid's; their pages now say so.

### [`book-II`](https://github.com/dodecaplex-co/stoicheia/releases/tag/book-II), 16 October 2026

**Fourteen propositions, stated before any was proved.** With [Book II](Book-II)'s statements fixed, its proofs could go forward side by side, since a proof needs only the statements it cites. Two statements, II.1's and II.14's, said less than Euclid's: they kept to the cases his figures draw.

### [`book-III`](https://github.com/dodecaplex-co/stoicheia/releases/tag/book-III), 17 October 2026

**Ninety-nine propositions, and a line under each.** [Book III](Book-III)'s 37 brought the edition to 99. Under every enunciation of the three books the tag set a line saying how much of it the Lean covers and whose argument the proof follows. Each porism, the corollary printed after a proposition, got its own certificate, after Astra found that a proposition's certificate left out the axioms its porism rests on.

## Since `book-III`

**Seven statements widened, one page corrected, a rule let go.** On `main`, companions take every case Euclid's words allow for I.40, II.1, III.7, III.8 and III.17, and for I.45 and II.14 they take any figure given with its triangles. III.15's page, which at the tag called its statement whole, now says it is restricted. No proposition, porism or companion now rests on Circle 2, a rule of System E that already says what III.2 proves. The [consolidation release](Consolidation-Release) will carry all of it.

## When a statement changes

A released name changes only with a deprecated alias kept for one release. A statement changes only by an approved correction and keeps its name; the release notes say where the old form stands. So far:

- **I.23**, at `book-III`: its two points traded roles to follow Heath's letters, so G, not F, now lies on the ray from A through B.
- **`exists_between_nearer`**, on `main`: this lemma of Book Zero, the small facts every figure needs, finds F between P and Q nearer to O than C is. It now also asks that P be O or lie between O and Q:

```lean
-- on main; at book-III the same, without hO
theorem exists_between_nearer {O P Q C : Point} (hPQ : P ≠ Q)
    (hO : O = P ∨ Between O P Q) (h : ‖O P‖ < ‖O C‖) :
    ∃ F : Point, Between P F Q ∧ ‖O F‖ < ‖O C‖
```

- **`Elements.BookIII.Prop8.on_diameter` and `Elements.BookIII.Prop32.sameSide`**, on `main`: these helpers now take `(hα : ∃ O : Point, Centre O α)` as their first explicit argument, a proof that the circle has a centre.
- **III.24 and III.25**, at the consolidation release: new statements under the old names, with today's kept as `Prop24.equalCircles` and `Prop25.of_circle`.
- **Nineteen propositions of Book III** will drop their hypothesis that the circle has a centre, once the approved axiom that every circle has one joins the foundations.

The [approved centre brief](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/briefs/0008-centre.md) changes a few more at the same time: III.33's conclusion no longer says the circle has a centre, `EqualCircles.refl` takes just a circle, III.5 asks that the circles cut one another, and circles touching within are defined afresh, the inner having a point within the outer. The brief lists every declaration that changes.

## How a book is made

**From the scans.** Every book starts from Heath's pages, transcribed from the 1908 scans, and its statements are tested before anyone proves them. The README's [How it was made](https://github.com/dodecaplex-co/stoicheia/blob/main/README.md#how-it-was-made) tells who did what.

**Read cold.** On 17 October Astra, an OpenAI model run in ChatGPT (Codex is OpenAI's too), surveyed all 99 statements, read selected proofs closely, and found the porism fault ([its review and our response](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/reports/outside-review-01.md)). On 18 October Argon, a second AI reviewer, read the `book-III` release twice and caught III.15's page claiming more than its statement proves, and a hole in the check that every sentence of Euclid's has Lean beneath it ([the decisions](https://github.com/dodecaplex-co/stoicheia/blob/main/docs/briefs/0002-decisions.md)).

**Checked, then approved.** At each tag Lean's kernel had checked every proof, and an automatic check had confirmed that the Lean still quotes Heath word for word. Then the owner approved the tag and its notes: passing every check does not by itself make a release.
