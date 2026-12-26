<picture>
  <source media="(max-width: 740px) and (prefers-color-scheme: dark)" srcset="./bonsai-mobile-dark.svg">
  <source media="(max-width: 740px)" srcset="./bonsai-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./bonsai-dark.svg">
  <img src="./bonsai-light.svg" width="100%" alt="Sujal Mishra, Pune to Vellore. Studies computer science at VIT, writes software and shoots concerts.">
</picture>

<details>
<summary>what’s been keeping me curious lately?</summary>

**kafka reassigned the partition. who told the goroutine?**

lately, i’ve been thinking about consumer rebalances, stale workers, offset consistency and the uncomfortable gap between processing a message and guaranteeing its side effects.

somewhere between go’s concurrency model and kafka’s delivery semantics, things get interesting.

</details>

<details>
<summary>three go questions i keep coming back to</summary>

- if `ctx.Done()` and `jobs` are both ready, can a worker pick up one more job after cancellation?
- if the caller only needs the first result, who unblocks the other goroutines trying to send theirs?
- can keeping a 32-byte slice of a kafka message keep the entire 32 MiB batch alive?

</details>

<details>
<summary>what are you working on?</summary>

**“if i rename this column, what breaks?”**

i’m building a tool that finds the affected Python functions before i run a Postgres migration.

</details>

<details>
<summary>what’s in your camera roll?</summary>

mostly campus events. i’m usually the guy missing from the group photo.

</details>

<details>
<summary>what do you reach for?</summary>

Python for computer vision and code analysis. TypeScript and React for interfaces.

</details>

<details>
<summary>want to build something together?</summary>

tell me about the tiny inconvenience you’d happily spend an entire weekend fixing. [find me on LinkedIn](https://www.linkedin.com/in/sujal-mishra-5b549a277/)

</details>
