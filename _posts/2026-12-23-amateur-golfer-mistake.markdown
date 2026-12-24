---
title: "The Amateur Golfer Mistake"
date: 2026-12-23
tags:
- Experimentation
- Statistics
- Storytelling
header:
  image: assets/2026-12-23-amateur-golfer-mistake.webp
  overlay_image: assets/2026-12-23-amateur-golfer-mistake.webp
  overlay_filter: 0.8
  teaser: assets/2026-12-23-amateur-golfer-mistake.webp
  alt: 'A detailed shot of a golf course. The green with a hole nd flag in the foreground; a golfcart, boy playing golf and the ocean in the background.'
  teaser_alt: 'A detailed shot of a golf course. The green with a hole nd flag in the foreground; a golfcart, boy playing golf and the ocean in the background.'
excerpt: A flat A/B test might mean you left the putt short, not that the idea missed the hole. Swing bigger than feels necessary, especially on the first try.
---

An experiment comes back flat. No significant difference, nothing to ship. The tempting conclusion is that the idea doesn't work. But very often, all we have actually learned is that we could not tell. This is a story about why that happens, and how to avoid it. It is intended to explain the risks of testing ideas that are too small to make a measurable impact.

## A story about a golfer and a hole

When putting the ball, there are essentially two kinds of mistakes a golfer can make. (No, not [these two](https://www.lukasvermeer.nl/publications/2026/07/18/the-boy-who-cried-type-i-and-type-ii-errors.html).)

The first potential mistake is to send the ball in the wrong direction, so that it moves in a trajectory which misses the hole entirely. The ball goes either too far to the left, or too far to the right of the hole.

The second potential mistake is to send the ball in the right direction, but not quite far enough. The ball moves closer to the hole but stops short of sinking the putt.

We call this second mistake "the amateur golfer mistake", because—or so I am told—professional golfers have trained themselves to avoid it. Golfers even have a saying for it: *never up, never in*. A ball that stops short of the hole has no chance of dropping. A well trained golfer will deliberately tap the ball a little harder than they expect will be necessary, to reduce the chances of making a mistake of the second kind.

This deliberate strategy is meaningfully different from expert golfers simply having more experience and knowing better how much force to apply, in the sense that it is a conscious decision to err on the side of safety. Because it is a deliberate strategy, it can conceivably also be applied by non-experts (although it is unclear how effective that will be).

## The moral of the story

The A/B testing equivalent of sending the ball in the wrong direction is a bad hypothesis: the change simply does not do what we hoped it would. That is a mistake, but at least it is one we can learn from.

The A/B testing equivalent of "almost-but-not-quite sinking the putt" is an experiment which may have positive impact, but does not achieve significance because of a lack of statistical power. In those cases, we cannot be sure there was no effect, only that there was no effect big enough to detect. We cannot say we failed to change customer behaviour, only that we failed to learn.

Every experiment has a [minimum detectable effect](https://www.evanmiller.org/ab-testing/sample-size.html): the smallest true effect it has a reasonable chance of picking up, given the traffic and the time we have. An idea whose real impact sits below that line is a putt that stops short of the hole. It may be heading in exactly the right direction, but the experiment will almost certainly come back flat. And we will be none the wiser.

The strategy described above can also be applied in online experimentation. Whenever we start experimenting in a new area, we should deliberately "tap a little harder" than we expect will be necessary. In statistical terms: aim for changes big enough that, if they work at all, their effect will comfortably clear the minimum detectable effect.

This might mean we take a bit more risk also to have a negative impact. We consider that the cost of learning. Better to have negative detectable impact than to have no detectable impact at all, because the former gives us many more opportunities to learn. That cost can also be kept in check. Guardrail metrics and automated circuit breakers exist precisely so that we can [stop an experiment that is doing real harm](https://www.lukasvermeer.nl/publications/2026/07/27/better-safe-than-significant.html) early. A safety net is what makes it reasonable to swing harder.

## How to avoid the amateur golfer mistake

Swing for the fences. Aim for the moon. Go big or go home. MAKE IT BIGGER. Or at the very least: do those things before you bother with trying to optimise the smaller things.

- Experiment with hiding an element entirely before you spend time trying to improve it.
- Experiment with reversing the order of a list before you apply fancy machine learning.
- Experiment with random recommendations before you build a neural network.
- Check if people click on a fake door before you spend time optimising whatever should be behind it.

Make sure you are not spending time rearranging the deckchairs on the Titanic.

The biggest risk isn't changing customer behaviour for the worse. Much worse is having no measurable impact and learning nothing as a result. Being back to square one, minus the opportunity cost.

Ironically, gutsy, low-effort changes like the ones suggested above are often easier and quicker to implement than so-called (micro-)optimisations. It is easier to hide an element than to improve it; easier to reverse a list than to implement machine learning.

## "But then we won't know what caused it"

A fair objection: if a gutsy, low-effort change moves the needle, we cannot tell which part of it did the work. That is true, and it is fine. A big swing answers a different, earlier question: *does this area matter at all?* If hiding an element entirely changes nothing, then polishing it is unlikely to change much either, and we have saved ourselves a lot of effort. If hiding it has a large effect, in either direction, we now know the element matters, and we have earned the right to break the change down into smaller, more targeted experiments. First find out whether you are on the right green; then worry about reading the slope.

This is closely related to the idea of testing your [riskiest assumption](https://hackernoon.com/the-mvp-is-dead-long-live-the-rat-233d5d16ab02) first. Deliberately avoiding the amateur golfer mistake thus helps us learn faster and better.

## Why (again) a story?

Similar to [previous](https://www.lukasvermeer.nl/publications/2022/11/15/pancakes-and-experimentation.html) [stories](https://www.lukasvermeer.nl/publications/2026/07/18/the-boy-who-cried-type-i-and-type-ii-errors.html) I've [shared](https://www.lukasvermeer.nl/publications/2026/07/27/better-safe-than-significant.html), this one is intended as a mnemonic device as well as a shared cultural artifact. A flat result is an awkward thing to talk about. The team put in the work, the idea seemed sensible, and the dashboard says nothing happened. It is easy for that conversation to turn into a verdict on the idea, or on the people who had it.

The golf story offers a gentler and more useful question: *did we miss the hole, or did we leave it short?* The first means our hypothesis was wrong. The second means our test was too timid to tell us anything either way. Those call for very different next steps, and having a shared picture for the difference makes it easier to ask which one happened without anyone feeling foolish.

Never up, never in.

---

*I first heard a short version of this story from David Vismans at an internal event for product owners at Booking.com. The above is not intended as unsolicited golfing advice from someone who does not actually play golf. It is intended as a helpful metaphor, not as a practical sports recommendation for improving your game. (Thanks to Erin Weigel for the feedback on the terminology!)*
