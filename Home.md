*This wiki describes the edition as of 19 October 2026. Each release it names is described as tagged; `main` has moved on since, and the pages are refreshed at each release.*

Stoicheia carries Euclid's *Elements*, his Στοιχεῖα, into Lean book by book; Books I to III are released. Euclid's first proposition draws two circles, each through the other's centre, and takes C, where they cross, for the third corner of an equilateral triangle. He never says why they must cross. Sir Thomas Heath, whose 1908 translation every page uses, is plain: "It is a commonplace that Euclid has no right to assume, without premising some postulate, that the two circles *will* meet in a point C" (vol. 1, p. 242). We state the crossing as an axiom, `circles_meet`, a rule of System E.

Our foundations hold 87 axioms: Euclid's five postulates, his definition of the circle, and 81 tacit rules for what he reads off his figures and how magnitudes add and compare ([the list](https://github.com/dodecaplex-co/stoicheia/blob/main/Certificate/axioms.lock)). The proofs of all 99 propositions use 77 of them. His five common notions are theorems here: we prove them. An 88th, that every circle has a centre, is approved and not yet added ([Book III](Book-III)).

The edition was made by AI models. OpenAI's Codex proved 71 of the propositions, and for each drew Heath's figure and drafted the commentary. Anthropic's Claude wrote every statement, proved the rest, and edited every page. The edition's owner, a person, decides its foundations and approves each release. Lean's kernel, the small program at its core, accepts a proof or refuses it, whoever wrote it.

## The releases

- **[Book I](Book-I)**, 15 October 2026: 48 propositions, from two circles to Pythagoras.
- **[Book II](Book-II)**, 16 October: 14, on squares and rectangles.
- **[Book III](Book-III)**, 17 October: 37, on the circle itself.
- **[Consolidation Release](Consolidation-Release)**, planned: Books I to III, every narrow statement widened but perhaps the mixed angles of III.16 and III.31.
- **[Book IV](Book-IV)**, planned: the regular pentagon in its circle.

## What a ✅ proves

A ✅ means the kernel has checked the proof, and all it cites, down to the axioms ([certificate](https://github.com/dodecaplex-co/stoicheia/blob/main/CERTIFICATE.md)). But whether a statement says what Euclid says, no machine decides. Each proposition has a [review record](https://github.com/dodecaplex-co/stoicheia/blob/main/review/SCHEMA.md). For Books I and II every record now accounts for each passage of Euclid's proof, carried by the Lean or, if not, why not: OpenAI's Codex drafted them, and Claude, which wrote none of them, read and signed each. Book III's records still list only the departures from Euclid, and an outside reader caught one called whole, in III.15. An audit by a model of a third family is under way. If a statement says less than Euclid, [tell us](https://github.com/dodecaplex-co/stoicheia/blob/main/CONTRIBUTING.md#what-you-can-do).

Lean also checks, in a [package of its own](https://github.com/dodecaplex-co/stoicheia/blob/main/model/README.md) built on Mathlib, that the ordinary plane satisfies all 87 axioms, so they are consistent if Lean and Mathlib's real numbers are. That Postulate 5 does not follow from the rest is supported, for now, only by a numerical check in the hyperbolic plane ([the checks](https://github.com/dodecaplex-co/stoicheia/blob/main/README.md#what-the-checks-show)).

## Reading a page

Under Euclid's enunciation a line says how much of it the Lean covers. Then come two figures. The one at a glance wears Oliver Byrne's colours of 1847: in I.1's each side of the triangle takes the colour of the circle it is a radius of, and the base, a radius of both, takes both. The other is Heath's, with his letters; the Lean uses them too, under his sentences:

```lean
  -- Now, since the point A is the centre of the circle CDB,
  -- AC is equal to AB. [Def. 15]
  have hAC : ‖A C‖ = ‖A B‖ := Definition15 hA_BCD hC_BCD hB_BCD
```

`‖A C‖` is the length AC; `hA_BCD` says A is the centre of BCD. Cite the circle about B instead, and Lean refuses: its radii are the wrong ones ([try it](https://github.com/dodecaplex-co/stoicheia/blob/main/README.md#run-it)). Last come what the proof rests on and the commentary, the edition's mishnah.

## Building on it in Lean

Plain Lean 4.35, nothing else to download; Apache 2.0 for the Lean, CC BY 4.0 for our own prose and figures, Heath's translation in the public domain. With `leanprover/lean4:v4.35.0` in your `lean-toolchain`, pin a release (then, with a manifest, `lake update stoicheia`):

```toml
[[require]]
name = "stoicheia"
git = "https://github.com/dodecaplex-co/stoicheia"
rev = "book-III"
```

I.20 is `Elements.BookI.Prop20`; the [table of names](https://github.com/dodecaplex-co/stoicheia/blob/main/book/names.md) gives the rest. The theorems speak of opaque `Point`, `Line` and `Circle`, known only through the axioms (`#print axioms` lists those a theorem of yours uses), not of Mathlib's `EuclideanSpace ℝ (Fin 2)`. The library imports no Mathlib, and its notation `‖A B‖`, `∠ A B C`, `△ A B C` is global.

Nineteen companion theorems widen seven propositions on `main`; they are not in `book-III`. [Releases](Releases) lists the seven and every changed statement.

## Standing on shoulders

Jeremy Avigad, Edward Dean and John Mumma's System E gave us our tacit rules, and Logan Murphy, Kaiyu Yang, Jialiang Sun, Zhaoyu Li, Anima Anandkumar and Xujie Si brought it to Lean in LeanEuclid; we kept their careful rendering open beside the paper the whole time. To them, to Heath and Byrne, and to everyone the README names in [Standing on shoulders](https://github.com/dodecaplex-co/stoicheia/blob/main/README.md#standing-on-shoulders), our warmest thanks.
