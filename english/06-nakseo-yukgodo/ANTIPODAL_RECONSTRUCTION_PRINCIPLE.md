# The Internal Antipodal-Complement Hypothesis

> **Interpretive stance (conservative)**: What the plate, the printed notes and the handwritten 來積法 alone support is a cell-count (積) calculation on a hexagonal grid. This repository follows the existing scholarly reading as the default: the commentary in the published translation of the *Gusuryak* Kun (坤) volume (tr. Jeong Hae-nam and Heo Min, Gyowusa) treats the diagram as a **Choyukche-ga (초육체가) series problem, 1+(6+12+18+…)**. Every value-placement reconstruction discussed in this document (antipodal complements, consecutive ring values, and others) is an **interesting hypothesis** that cannot be claimed to recover the author's intent. Where older wording below says "strong" or "high-probability", read it only as a comparison among hypotheses; this stance takes precedence.


## Assessment

No currently confirmed Yukgodo transcription contains the one-line position-to-value instruction `v(c)+v(-c)=271`. Judged from the plate and its notes alone, the diagram is best read, as existing scholarship reads it, as a Choyukche-ga (cell-count series) problem, and the antipodal-complement condition is treated as an **interesting hypothesis** compatible with some circumstances internal to the book. There is no basis for saying the author intended this placement; the circumstances below only explain why the hypothesis is interesting.

The essential distinction is:

\[
\text{no directly transcribed instruction}\;\not\Rightarrow\;\text{no internal textual basis}.
\]

## Independent grounds converging on one principle

| Ground | Status | Relevance to the antipodal-complement principle |
| --- | --- | --- |
| The author's title `洛書六觚圖` | Direct text | Primary naming evidence that the hexagon is to be read under the book's Lo Shu principles, not as an unrelated rod figure |
| `數原第一`: `併上下數共一十一` | Direct text | Direct Hetu arithmetic precedent: pair the extremes of 1…10 so each of five cells obtains complement sum 11 |
| The `數原第一` 3×3 Lo Shu | Direct diagram and text | `4+6=9+1=2+8=3+7=10` at opposing positions, with central 5 fixed: direct coupling of position-involution and value complement |
| `逓加洛書數六倍` | Direct text | Explicitly specifies the nine-ring structure as sixfold Lo Shu numbers |
| `54+6=60` | Confirmed by the Naejeok calculation | Uses the first and last rings of the sixfold lift of the Lo Shu complements: `6k+6(10-k)=60` |
| Complement-pair construction in other `洛書…圖` | Internal precedent | In the Lo Shu family, complement pairs are an actual construction method, not merely an after-the-fact pattern |
| Yukgodo geometry after `虛一` | Geometrically confirmed | The 270 positions split into exactly 135 centrally antipodal pairs |
| Value set `1…270` | Arithmetically confirmed if the value set is established | The values split into exactly 135 pairs `x↔271-x` |
| The vacant-centre 7-cell `圓束樣式` | Internal structural supporting evidence | Its `7-1=6=2×3` vacant-centre/antipodal-pair structure points in the same direction as Yukgodo's `271-1=270=2×135` |

The minimal common statement connecting positional opposition and value complementation is equivariance:

\[
v\circ\tau=\kappa_{271}\circ v,
\qquad \kappa_{271}(x)=271-x.
\]

Once this reconstruction principle is adopted, every filled position necessarily satisfies

\[
v(c)+v(-c)=271.
\]

There is neither surplus nor deficit between the 135 positional pairs and the 135 value pairs.

## What the countermodel audit actually establishes

With the antipodal condition removed, the solver finds countermodels that preserve the value set, ring sums, axis sums, side sums, and sector/ray balances while breaking antipodal complements. This establishes only

\[
\text{aggregate constraints}\;\not\Rightarrow\;v(c)+v(-c)=271.
\]

It shows that the complement condition is not an accidental by-product of other sum constraints: it must be adopted separately from the Lo Shu family's constructive grammar. It does not negate the historical evidence; it preserves the boundary that a literal cell-by-cell command has not yet been transcribed.

## Terminology used here

- Preferred: **antipodal-complement hypothesis**, **internal antipodal-complement hypothesis**.
- Avoid: "strong reconstruction principle", "high-probability reconstruction", numerical probability estimates, and wording that asserts the author's intent.
- Always retain: this is not an instruction transcribed in the Yukgodo text, and the default reading is the scholarly Choyukche-ga series reading.

The full chain from the `數原第一` Hetu pairs and Lo Shu antipodal complements to the sixfold Yukgodo lift is recorded in [HETU_LUOSHU_ORIGIN_EVIDENCE.md](HETU_LUOSHU_ORIGIN_EVIDENCE.md). The Bing parallel passage placing `包`, `添六`, and `六而一` in a vocabulary of hexagonal count calculation is recorded in [BING_PARALLEL_OCR.md](BING_PARALLEL_OCR.md). The countermodels establishing logical non-implication are recorded in [ANTIPODAL_AUDIT.md](ANTIPODAL_AUDIT.md).
