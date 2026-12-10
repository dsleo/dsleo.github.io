---
layout: post
title: "Islands and Bridges: Two Maps of Mathematics"
slug: islands and bridges
category: maths
published: true
image: /assets/images/mathlas_map.png
og_image: /assets/images/mathlas_map.png
---

Every mathematician has a favourite proof of the fundamental theorem of algebra. Some swear by Liouville and are done in three lines. Some prefer to watch a loop wind around the origin until it can't anymore. And some insist that a theorem of *algebra* deserves an algebraic proof, Galois theory and all[^1].

Same statement, very different journeys. This got me wondering how to measure proof diversity.

<div class="abstract">
<p>Two maps of the same territory. <em>Proofscape</em> follows the many routes leading to a single theorem while <em>Mathlas</em> digs into the land those routes cross: how the fields of mathematics surfaced, grew and got connected over 4,000 years.</p>
</div>

## Proofscape: one theorem, many routes

[Proofscape](https://dsleo.github.io/proofscape/) starts with 150 classic results, from high school to graduate courses, and 462 ways of proving them. Each domain is an island, the proof methods live on it, and a bridge appears whenever two proofs of the same theorem rely on methods from different islands.

<figure style="text-align: center;">
  <a href="https://dsleo.github.io/proofscape/" target="_blank" rel="noopener noreferrer">
    <img src="/assets/images/proofscape_map.png"
         alt="The Proofscape map: proof methods on five islands, Analysis, Geometry, Combinatorics, Logic and Algebra"
         style="max-width: 100%; height: auto;">
  </a>
  <figcaption>
  <a href="https://dsleo.github.io/proofscape/" target="_blank" rel="noopener noreferrer">→ Explore Proofscape</a>
  (try searching for your favourite theorem)
  </figcaption>
</figure>

Classics are a good start, but there are only so many of them. So next came [ProofWiki](https://proofwiki.org/), where contributors patiently write down proof after proof of the same statement. Then AI-generated proofs. And finally formal proofs, in Lean, where a human proof and an AI proof of the same statement can be read side by side.

This last flavour is where things get interesting. A formal library is not a neutral ground. It has made choices, this definition rather than that one, this lemma already proved, that theory still missing. A route that follows what is already in the library is cheap. A formal library therefore carries an **inherent bias** as it makes some proofs naturally easier to find than others.

And that bias travels. A human formalizing a theorem will often bend their argument to fit what [Mathlib](https://github.com/leanprover-community/mathlib4) offers. An AI prover trained on those proofs and rewarded for anything that compiles has less reason to look elsewhere. As more mathematics gets formalized, and more of it by AI, we may end up with many more proofs... that all take the same road.

## And what about whole fields?

If two proofs of a single theorem can travel through entirely different domains, then those domains must be connected somehow. Which ones are close? Which ones rarely talk to each other? And who built the bridges in the first place?

## Mathlas: a geology of mathematics

[Mathlas](https://dsleo.github.io/mathlas/) is an atlas of mathematics through time. There are 33 fields, each one an island that surfaces with its first recorded event and grows with every one after that, from 2000 BCE to 2025. In total, 553 events[^2], the most common kind being the *technique transfer*: a method built in one field solves a problem in another.

<figure style="text-align: center;">
  <a href="https://dsleo.github.io/mathlas/" target="_blank" rel="noopener noreferrer">
    <img src="/assets/images/mathlas_map.png"
         alt="The Mathlas map: fields of mathematics drawn as islands joined by many bridges"
         style="max-width: 100%; height: auto;">
  </a>
  <figcaption>
  <a href="https://dsleo.github.io/mathlas/" target="_blank" rel="noopener noreferrer">→ Explore Mathlas</a>
  (open the gear and replay 4,000 years)
  </figcaption>
</figure>

So who is the most connected? Analysis by far. It is linked to 25 of the 32 other fields. But the closest couple is algebra and number theory, with 22 links between them. It's a very long relationship, going from Babylonian quadratic problems to the [Langlands programme](https://en.wikipedia.org/wiki/Langlands_program).

The busiest one-way street for techniques goes from analysis to number theory. [Riemann's zeta function](https://en.wikipedia.org/wiki/Riemann_zeta_function) telling us how the primes are distributed, the [Hardy–Littlewood circle method](https://en.wikipedia.org/wiki/Hardy%E2%80%93Littlewood_circle_method), the [large sieve](https://en.wikipedia.org/wiki/Large_sieve)... Questions about the most discrete objects there are, answered with the tools of the continuum[^3].

If you spot a mistake, and there are surely some, every event has a little pencil to suggest a correction.

<div class="colophon">
<p>Both projects would have been daunting to take on without AI systems. I used Claude and Codex to identify and curate the data, structure it and, of course, design the websites. Everything is open source: <a href="https://github.com/dsleo/proofscape">proofscape</a> and <a href="https://github.com/dsleo/mathlas">mathlas</a>.</p>
</div>

---
{: data-content="footnotes"}

[^1]: Well, almost. Even the Galois route needs a pinch of analysis: every real polynomial of odd degree has a root.
[^2]: A curated selection and not a census, with a bias towards what is well documented in English and Western sources. Maps have biases too.
[^3]: Analogies across domains were already the heart of [an earlier post](https://dsleo.github.io/llm/2026/03/14/agi-analogy.html).
