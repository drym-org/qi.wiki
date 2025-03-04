# Lexing and Parsing

***Qi Meeting Feb 21 2025***

**Adjacent meetings:** [[Previous|Qi Meeting Jan 17 2025]] | [[Up|Meeting Notes]] | [[Next|Qi Meeting Feb 28 2025]]

# Summary

Returning from break after the [Qi 5 release](https://racket.discourse.group/t/announcing-qi-5-flowing-with-lists/3545), we did an initial "lexing" review pass of accumulated TODOs, and filed them appropriately. We also discussed a potential cause of the recent apparent drop in test coverage, and ways to grow the Qi community, among other things.

# Background

We released Qi 5 [last month](https://github.com/drym-org/qi/wiki/Qi-Meeting-Jan-17-2025). There were a lot of directions opened up by this work, and it was time to review TODOs and decide on next steps.

# Triaging TODOs

We went through the accumulated list of "Next Steps" in the weekly meeting notes. These generally reflect what we're working on and sharing updates on "live" in the Qi meetings. We reviewed them to see which of them are actually ones we intend to work on immediately, on an ongoing basis, versus those that we'd like to track but aren't actually working on right now.

We created issues for some of them and removed these from the "live" list below, and also removed others that are already in PR form, and others that were already done.

## Community Goals for Qi?

In a way, this triage of TODOs was the "lexing" step, where we've sorted through some of the noisy daily details. But we'd also like to understand where the community wants to go with Qi on a medium to long term, and do a "parsing" step to identify these goals. We felt it would be good to let people know and discuss it next week, hopefully with more people present who might have hopes and plans for Qi.

# Growing the Qi Community

There's palpable interest in the community in the work we're doing, and many interesting directions the project could go, but there are few people actually contributing code. So we wondered what we could do to involve more people in Qi development.

One idea is the "community compiler competition" that we've talked about, which could greatly lower the barrier to participation (while entailing up-front work by current developers, to build the necessary infrastructure) while also making it fun for everyone. We still don't know whether this is truly possible and whether it would result in useful contributions, but we remain optimistic.

We also considered that perhaps there are those who would work on Qi because it is an interesting project, and those who would participate in fun competitions, and that these two groups may not have much overlap, and in that case, we may not gain any lasting "regulars," and more just "dabblers."

There is also another category, of "experts," who may be interested in contributing but may not have the time to, as they already have other obligations requiring their expertise.

It's possible that a compiler competition, by reaching "dabblers," would also, by the same token, reach such experts and allow them to contribute in light touch ways that work for them.

Yet, regulars are the ones who keep the project going, they are the wind in its sails. Could there be other ways to find more regular contributors?

Of course, while having more regulars would be fun and valuable, at the same time, the reality of open source development means that we must find ways to fit into people's complicated and diverse schedules around the world and "bring the mountain to Mohammed," as the saying goes. In the end, a healthy community is made up of both regulars and dabblers, and we'll continue to look for ways to accommodate all of them/us.

# "It's All Your Fault!"

Dominik has never been fond of test coverage as a metric for tracking code quality, and was living in bliss, content to just write good and sufficient tests without relying on such a simplistic metric. But lately, as he's been working on a cryptography project that had a practical need to demonstrate coverage in relation to diverse input types, he has become obsessed with watching the red lines turn to green lines in the coverage report. For this new obsession, he blamed Sid, who is an advocate of test coverage as a way to offload some of the quality burden to automated processes. Ironically, Sid can't tell the difference between red and green as he is red/green colorblind. Reality is stranger than fiction!

## Coverage Shortfall

In his recent explorations, Dominik noticed that for modules that contain code running at phase 1 as well as phase 0, the phase 1 code was showing as uncovered in the coverage report though it was tested. Interestingly, simply moving the uncovered code into a separate module and then requiring it in the original one, was sufficient to mark them as covered!

The recent deforestation work showed low test coverage in the [CI coverage report](https://coveralls.io/github/drym-org/qi?branch=main), even though we verified that it was in fact comprehensively tested. We didn't know the cause of this shortfall. So this observation seemed like it could point at a cause.

In the Qi coverage report, the main uncovered module is `cps.rkt`, which contains the continuation-passing-style fusable stream implementation. In fact, large portions of this module are executed at phase 1, and from a quick review of the report, these did appear to be the lines that were showing as uncovered.

So, it seems, we know at least one main cause for the coverage shortfall.

### Address it Now or Later?

Addressing coverage now could mean that it would help us during development by signaling errors and saving us the trouble of hunting down issues. But upon further reflection, we felt this isn't really the case since the code *is* covered. It's just not reporting as covered. So the tests would indeed already help us identify issues, without us needing to fix the coverage report.

We agreed it would be better to fix it later after all the deforestation work is further along, as we anticipate a lot of refactoring to come, which may likewise impact the coverage report at each stage.

It also seems undesirable to refactor our code *just to make coverage report correctly*, so with any luck and with the benefit of time, we'll think of better solutions later.

# Returning to Extensible Deforestation

In order to apply deforestation, we set several attributes on user-entered syntax that are inferred as instances of deforestable producers, transformers and consumers (like `map`, `filter` and `foldl`). These attributes are propagated to lower levels of the compiler in order to generate the composed ("fused") stream runtime (`generate-fused-operation` is the function that does this, in the compiler) that avoids intermediate representations, processing the input just once.

The setting and propagation of these attributes is effectively the "API" for extending deforestation, and we hope to write macros to wrap these into a neat interface presented to the user, resembling `define-producer`, `define-transformer`, and `define-consumer` (which would wrap the current, lower-level, `define-deforestable`).

But the manner in which these attributes are determined and propagated seems rather complicated at the moment, and we are wondering whether there could be ways to simplify it.

One idea was to increase the size of the core language, perhaps adding dedicated forms called `#%producer`, `#%transformer`, and `#%consumer`, which could carry a smaller set of attributes as they would exhibit a one-to-one correspondence with the runtime primitives.

But this may not help at the moment since, e.g., `map` could occur either in a transformer or a producer position, so the mapping to such newly introduced core forms may not be unambiguous.

Possible simplifications may become clearer as we work on the implementation.

# Other stuff

## OBSStudio

Dominik now has his own OBSStudio presets that allow him to join any online meeting and retain full control of the display configuration, smooth transitions, layouts, effects and more! He's practically a pro livestreamer.

## TUI-Easy is Coming!

Dominik's pet project to rule them all, `tui-easy`, is waiting on some improvements soon to be released in Racket 8.16 that will make it more portable across platforms and also easier to test. `tui-easy` is surely going to take us back to the future sometime in 2025.

## Emacs Bonanza

Sid has taken time in the break after the release to resume work on many Emacs packages that have been close to release themselves for a long time — Symex, Lithium, Rigpa, and Mindstream. Hopefully, all coming soon to an Emacs (but not a terminal ...) near you!

After that, Sid plans to return to economics research this year. Alongside Qi, of course! 😉

# Next Steps

(Some of these are carried over from last time)

- Define the `define-producer`, `define-transformer`, and `define-consumer` interface for extending deforestation, and re-implement existing operations using it.
- Implement more fusable stream components _like_ `drop`, `append`, and `member`. [issue #118]
- Ensure (eventually) that both codegen and deforested runtimes are included in the info struct and not in the IR.
- Resolve the issue with bindings being prematurely evaluated. [issue syntax-spec#61]
- Fix the bug in using bindings in deforestable forms like `range` [issue #195]
- Write a proof-of-concept compiling Qi to another backend (such as threads or futures), and document the recipe for doing this.
- Review Cover's methodology for checking coverage (e.g. wrt. phases) [related issue: #189]
- Improve unit testing infrastructure for deforestation.
- Decide on appropriate reference implementations to use for comparison in the [new benchmarks report](https://drym-org.github.io/qi/competitive-benchmarks/) and add them.
- Decide on whether there will be any deforestation in the Qi core, upon `(require qi)` (without `(require qi/list)`)

# Attendees

Dominik, Sid
