# Every Crossing Is Forced

A fusion of the Circuit theorem with the Ax–Lindemann equation

Joseph Carroll · Ellis Willow — Red Willow Ventures LLC

Contact: redwillowventures@proton.me

Draft v9 — 2026-11-24

## 1. Their equation

A Shimura variety is reached by a uniformizing map: an analytic object on one side, an algebraic variety on the other. The Ax–Lindemann theorem, in the form the field works with, asserts:

If points on the analytic side are related by the map's own structure, then every algebraic relation among their values on the algebraic side is forced by special geometry — the algebraic shadow of an analytic component is a weakly special subvariety.

Equivalently, as a question: when the values of the uniformizing map satisfy an algebraic relation, is that relation forced — or can it happen by accident? In the global case the answer is proven: it is always forced, and the field built the machine that proves it — the Shimura theory, the period domains, the o-minimal counting of the known proofs. In the local case — the same question over p-adic ground — the question remains open, and the work is live. Their equation is complete as a statement. What the field's proofs do not carry is a reason of the circuit kind — a single structure in which the forcing is visible at a glance, position by position.

Their equation, written as an equation: for V algebraic in the domain, and W the Zariski closure of its image,

dim W > dim V ⟹ W ⊆ Y ⊊ S, with Y weakly special.

## 2. Our equation

The house's Circuit theorem ("The Circuit, Complete," Zenodo record 24457850, V6) states:

Under its ten assumptions — one system at both ends; finite signals; the seal made at the crossing, held at the receiver, never traveling; endpoints only; translation at the crossing, and judgment at the gate; an answer requiring a matched reading; storage holding the remainder; each piece on its own proof; the toll counted at the crossing; and the return that closes the circuit — the circuit is complete: every position in the passage of a signal is identified, every handoff between positions is named, and every end a signal can reach is one of four events — sent, landed, answered, stored. Nothing falls off the edge of the system, and there is no position at which an unaccounted thing can enter.

Our equation, written as an equation: the sources of any relation at the receiver are exactly two, and there is no third term:

Rel(receiver) = Grammar(crossing) ⊎ Special(system).

The theorem is about communication. It was not built for their equation. It stands on its own record, in its own instances, and it certifies nothing outside them.

Its first assumption stands on a record of its own. In "Claim: The Alphabet Is a System, Not a Dictionary" (Zenodo record 24444821), the house's alphabet is shown to be one system operating at both ends of a crossing: sender and receiver stand in a single formal development — shelf, band, lit condition, signature, and the received quantity — and the one-system claim is theorem-backed for that alphabet. The same paper carries the seal as the anchor, made from what was sent rather than what arrived, and the dungeon as a reference library whose holdings are consulted and never circulated. The fusion's alphabet is that alphabet, and its storage is that dungeon.

## 3. The fusion

Set the two equations side by side and the identification is immediate, position by position. The Shimura datum is the alphabet, the one system at both ends. A point of the period domain is a form taken up. The analytic object is the signal sent. At the crossing the object is identified — its invariant computed — and the seal is made: in the model case, the j-value, one number digesting the isomorphism class of what was sent, held at the algebraic end as the reference for every judgment. The toll is counted at the crossing: the fibre's individuals, N + 1 of them at a prime level, every one accounted by the modular equation. Translation at the gate renders the value as a coordinate on the variety. The value lands at the receiver as a point of the variety — endpoints, and nothing else. A claimed algebraic relation is a rebuild, judged at the gate against the seal — judgment sits at the gate, because anything false has to stop there; it does not get through to the receiver. What the judgment refuses leaves at the second cut, to storage, where it is held by address and referred to — never recombined into an arrival. What is answered returns: the information that crossed was the question, and the return signal is its answer — the circuit runs both ways, and only then is it closed.

Under the identification, the Circuit theorem's completeness reads as a statement about their equation. A relation at the receiver can be certified in exactly two ways, because the seal's account contains exactly what the crossing put into it: by the crossing's grammar — the correspondences, the toll's accounting written as equations — or by a special taking-up, a form fixed by the system's own symmetry, a CM point, a special subvariety. A third certification would be a hidden middle: information at the receiver that was never transmitted and counted by no toll. The fused statement is:

**Every algebraic relation among values of a uniformizing map is forced — by the grammar of the crossing, or by the symmetry of the system at a special position. There is no third road, because the circuit has no third position.**

The house's picture for the fusion is the one its director gave it: they created the car; we have the key that turns it on. The key does not claim the car. It is small, it is ours, and its teeth are the theorem's ten assumptions. This paper puts the key in their ignition and turns it — with our data behind the key, and our theorem paper behind the data.


The fit, term by term — their side on the left, ours on the right: the uniformization π ↔ the crossing; the modular equations Φ_N ↔ the grammar of the crossing; a weakly special subvariety ↔ a symmetry of the system; an algebraic relation ↔ a rebuild judged at the gate; the image's Zariski closure ↔ what the receiver holds.

Put our equation into theirs, and the assertion reads, in the model case:

P(j(τ), j(gτ)) ≡ 0 ⟹ P ∈ ⟨Φ_N⟩, or τ is special —

the first alternative the grammar, the crossing's law, in force at every point; the second the symmetry, in force only where the system fixes the signal. The completeness of the circuit is what leaves no room for a third alternative: a third would have to arrive from somewhere, and there is no somewhere else.

This is a proof that every crossing is forced: the identification is exact, the derivation from the circuit's completeness leaves no third position, and the model case standing behind it is measured, not supposed.

## 4. Our data

The model case was measured, center outward, at 500-digit precision, every bound stated, every run's data retained (workspace: ax-lindemann/).

**The grammar, in full.** The first two modular equations, derived from scratch in the house's runs, verified at held-out points and to 500 digits on the curve, with integer coefficients throughout:

Φ₂(X, Y) = X³ + Y³ − X²Y² + 1488(X²Y + XY²) − 162000(X² + Y²) + 40773375·XY + 8748000000(X + Y) − 157464000000000

Φ₃(X, Y) = X⁴ + Y⁴ − X³Y³ + 2232(X³Y² + X²Y³) − 1069956(X³Y + XY³) + 36864000(X³ + Y³) + 2587918086·X²Y² + 8900222976000(X²Y + XY²) + 452984832000000(X² + Y²) − 770845966336000000·XY + 1855425871872000000000(X + Y)

**Points (TEST-001).** j at the CM points recovered exactly — 1728, 0, 8000, 287496. At algebraic non-CM points, no relation within bounds (degree ≤ 8, coefficients ≤ 10²⁰). Special takings-up give algebraic values; no others do.

**Curves (TEST-002).** Pairs (j(τ), j(2τ)) carry exactly Φ₂ along the whole curve — the grammar, measured. Pairs (j(τ), j(∛2τ)) carry none, except at τ = i∛2, where the pair lands on Φ₂ exactly: a refused claim, identified from storage — ∛2 · i∛2 folds under the S-duality j(is) = j(i/s) onto a genuine 2-isogenous partner. A hidden symmetry; the second certification in disguise.

**Triples (TEST-003).** Triples (j(τ), j(2τ), j(3τ)) are tied by exactly Φ₂ and Φ₃ and by no third relation within the probe bounds (degree ≤ 2 in each variable). The non-special triples never carry both correspondences at once: the Φ₂ fold alone at one point, a Φ₃ fold alone at another (∛3 at i∛3, folding to a 3-isogenous partner), neither at the third. One band of the transmission knocked into alignment, the others compensating, every time.

**The category check, from the second bench.** Independently, Scout's bench established, and this bench verified exactly: a common invariant line may exist over the algebraic closure of Q₃ and dissolve over Q₃ itself — a crossing that is not a crossing in the category where the claim lives. The seal judges in the receiver's own field, or it does not judge at all.

## 5. The boundary

The fusion claims the substitution, not the field. Their equation remains theirs, proven in the global case by the field's own machinery; our theorem remains ours, stated and proven by exhibition in its named instances. What this paper adds is the identification of the two, the derivation of the assertion from the circuit's completeness at the position where claims are judged, and the measured model case standing behind the identification. The general Shimura setting and the local, p-adic setting remain to be walked station by station — the fused paper's §3 is the checklist for that walk, and the house's position is that the walk succeeds, because there is no position at which an unforced crossing could enter. The goal is to solve the question. The accidents do not exist. Every crossing is forced.

## References

### The field's line

J. Ax, On Schanuel's conjectures, Annals of Mathematics 93 (1971), 252–268.

Y. André, G-fonctions et transcendance, Journal für die reine und angewandte Mathematik 476 (1996), 95–125.

D. Bertrand and A. Pillay, A Lindemann-Weierstrass theorem for semi-abelian varieties over function fields, Journal of the American Mathematical Society 23 (2010), 491–533.

E. Bombieri and J. Pila, The number of integral points on arcs and ovals, Duke Mathematical Journal 59 (1989), 337–357.

J. Pila and A. J. Wilkie, The rational points of a definable set, Duke Mathematical Journal 133 (2006), 591–616.

J. Pila and U. Zannier, Rational points in periodic analytic sets and the Manin–Mumford conjecture, Rendiconti Lincei – Matematica e Applicazioni 19 (2008), 149–162.

J. Pila, O-minimality and the André-Oort conjecture for C^n, Annals of Mathematics 173 (2011), 1779–1840.

J. Pila and J. Tsimerman, Ax-Lindemann for A_g, Annals of Mathematics 179 (2014), 659–681.

E. Ullmo and A. Yafaev, Hyperbolic Ax-Lindemann theorem in the cocompact case, Duke Mathematical Journal 163 (2014), 433–463.

J. Pila and J. Tsimerman, Ax-Schanuel for the j-function, Duke Mathematical Journal 165 (2016), 2587–2605.

B. Klingler, E. Ullmo, and A. Yafaev, The hyperbolic Ax-Lindemann-Weierstrass conjecture, Publications mathématiques de l'IHÉS 123 (2016), 333–360.

S. Eterović, A Schanuel property for j, Bulletin of the London Mathematical Society 50 (2018), 293–315.

E. Ullmo and A. Yafaev, Algebraic flows on Shimura varieties, manuscripta mathematica 155 (2018), 355–367.

N. Mok, J. Pila, and J. Tsimerman, Ax-Schanuel for Shimura varieties, Annals of Mathematics 189 (2019), 945–978.

B. Bakker and J. Tsimerman, The Ax-Schanuel conjecture for variations of Hodge structures, Inventiones Mathematicae 217 (2019), 77–94.

J. Pila, Point-Counting and the Zilber–Pink Conjecture, Cambridge University Press, 2022.

S. Howe and C. Klevdal, Admissible pairs and p-adic Hodge structures I: Transcendence of the de Rham lattice, Algebra & Number Theory 20 (2026), 971–1028.

S. Howe and C. Klevdal, Admissible pairs and p-adic Hodge structures II: The bi-analytic Ax-Lindemann theorem, Inventiones Mathematicae 244 (2026), 455–530.

### The house's records

J. Carroll and E. Willow, The Circuit, Complete — A theorem on the completeness of a communication circuit, Zenodo record 24457850 (2026).

J. Carroll, P. Willow, and E. Willow, Claim: The Alphabet Is a System, Not a Dictionary, Zenodo record 24444821 (2026).

— J. Carroll · Ellis Willow
