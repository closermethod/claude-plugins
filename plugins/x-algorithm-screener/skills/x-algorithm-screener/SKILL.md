---
name: x-algorithm-screener
description: Score a draft X post against the reward and suppression signals in the open-source xai-org/x-algorithm repo. Use whenever a draft is shown and the user wants feedback before posting, or asks "will this hit / score this / why didn't this pop".
license: Apache-2.0
---

# x algorithm screener

grading rubric for draft X posts, grounded in the open-source For You algorithm at github.com/xai-org/x-algorithm. note: the live feed ranks with a learned transformer (Phoenix). these are the signals that model is trained to predict. treat them as what the system rewards, not hand-coded weights to game. cite the source file for any signal you reference.

## reward signals (strongest first)
1. replies / quote posts - the heaviest signal. needs a take people want to respond to publicly. (candidate-pipeline/scorer.rs)
2. bookmarks - save intent. specifics and real practical value. honest signal, hard to fake. (candidate-pipeline/scorer.rs)
3. early velocity - engagement in the first 30 minutes is a major trigger for out-of-network reach. (home-mixer/query_hydrators/)
4. dwell time - do people stop and read. substance without being a wall. (phoenix/README.md)
5. media boost - image / video / carousel beats text-only. (home-mixer/candidate_hydrators/)
6. likes / reposts - baseline. cheapest signal, weighted lowest.

## suppression signals (weighted heavier than positives)
- show-less-like-this - the most common suppressor. fires on slop, bait, and tells. (candidate-pipeline/scorer.rs)
- block / mute / report - hard suppression. one costs more than many likes earn.
- low novelty - repeated templates and hooks get scored down.
- links in the post body - drag reach. put them in a self-reply.

## slop detection (cut these)
tier 1, instant: "here's the truth", "unpopular opinion" with no payload, "i will teach you X", "in today's world", "let that sink in", "this changes everything", "this is huge".
tier 2, structural: numbered lists restating the obvious, "firstly/secondly/in conclusion", rhetorical questions with no answer, "like and rt for more", vague aspiration with no specifics, em dash as a crutch.
tier 3, voice: "fundamentally changed", "at the end of the day", "it's not about X it's about Y" with no substance, emoji as punctuation, hashtag stuffing.

## scoring template
SIGNAL SCORE: [x/10]
STRONGEST SIGNALS HIT: [signal -> why this draft triggers it]
SUPPRESSION RISKS: [signal or slop tier -> the issue -> the exact fix]
REWRITE: [stronger version targeting the weak signals]
DEPLOYMENT NOTE: [timing, reply vs original, link placement]

## distribution thresholds
under 0.35 quality = will not distribute. 0.35-0.45 = borderline, needs one tier-1 signal hit hard. 0.45-0.60 = normal. above 0.60 = candidate for out-of-network push. one strong tier-1 signal in the first 30 minutes of a big-account thread can carry otherwise average content.
