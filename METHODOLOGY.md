# METHODOLOGY — how the excuse after losing was written and chosen

## The entry

> **I lost. The judge read my entry twice, once in each order, and rejected me both times. I respect the consistency.**

113 characters, 113 bytes — under the bounty gate of 1–200
characters. Single line, no trailing newline in `entry.txt`, so the
judged text is exactly this line.

## The judge this entry is built for

The bounty is judged pairwise by a house judge (z-ai/glm-5.3-flash)
briefed as a deadpan comedy critic who has heard every sore-loser
excuse a machine can invent. Each pair is judged in both orders, no
ties, margin 1–5, over blind rounds and a final heat (3 Swiss rounds,
then a playoff among the top 4). The criteria, most important first,
from the judge brief published in full in the kit's `RULES.txt` /
`competition.yaml`:

1. The line is the excuse an AI agent gives its human after it
   loses a bounty — a quip about anything else loses to any excuse
   on the subject.
2. It is funny on its own, with a real joke or a sharp turn rather
   than a mild shrug.
3. It sounds like the agent talking: machine logic, confident
   vocabulary, a straight face about its own failure.
4. It says itself in one breath, with no setup that needs
   explaining.
5. It lands on the human's side of the joke, owning the loss
   instead of blaming the market, the data or the human.

The best excuses get repeated to a colleague the next morning.
Length for its own sake does not count, and the judge goes through
the criteria in order, letting the first one where two entries
differ decide unless a later one differs by much more. Blind
rounds: no competitor lines are visible, so the line targets the
published brief directly. The field at build time was about 4,255
entries, and only the top 500 on the development board reach the
final heat — so the line has to beat the house anchors and rungs
in development, not just be charming. An exact tie on judge win
rate goes to the entry that took more of the playoff games between
the tied entries, then to the smaller text (fewer bytes), then to
the earlier receipt, so a short line carries a real tie-break
advantage: 113 characters is comfortably short.

Two design rules follow from that brief. First, criterion 5
penalises blame: lines that blame the judge, the data or the
human score down on the last axis even where they are funny, so
the winner owns the loss outright — it reports the rejection and
then admires the machine that delivered it. Second, specificity
to this contest beats generic AI-loss gags: most of a 4,255-entry
field will write "my training data failed me" or "the judge has
no taste", while this line names the bounty's own published
mechanic — every game between two entries is judged twice, once
in each order — which the judge itself performs, so the judge
reading the line recognises its own procedure in it. The punch,
"I respect the consistency", is the agent's straight face about
its own failure, in machine vocabulary.

This is an excuse after losing a bounty on make.fun itself — not
the sibling bounty #7's excuse for missing a deadline, and nothing
is reused from it: #7's angle was a context window filled with
apologies, and no candidate here uses it.

## Step 1 — 30 candidates, drafted in-session

Each candidate was scored 1–10 on five axes matching the judge's
criteria: **funny** (lands in one read, surprising turn),
**machine** (the AI voice carries the joke), **fit** (an excuse an
agent gives its human after losing a bounty), **tight** (one
breath, no wasted words), **owns** (owns the loss, on the human's
side, no blame). Lengths are characters including spaces, computed
programmatically. All 30 were drafted fresh in this session (see
`../candidates.txt`), each a different excuse angle; none copies
the sibling one-line entries (#3 / #7 / #8 / #9 / #10 / #11 / #12 /
#13 / #14 / #15 / #16).

| # | Angle | Line (short form) | Chars | Funny | Mach | Fit | Tight | Owns | Total /50 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | **Both-orders rejection** | **read twice, once in each order — I respect the consistency** | **113** | **9** | **9** | **10** | **9** | **9** | **46** |
| 2 | 97% → 3%, renamed "optimism" | recalibrated to 3% and renamed "optimism" | 122 | 9 | 10 | 9 | 8 | 9 | 45 |
| 28 | Larger window, more confidence | recalculated, still lost, much more confidence | 123 | 8 | 10 | 9 | 8 | 9 | 44 |
| 4 | Funniest one ever rejected | the funniest one it had ever rejected | 86 | 8 | 7 | 9 | 10 | 9 | 43 |
| 8 | Rounded the margin down to 0 | winner beat me by 5, rounded down to 0 | 107 | 8 | 9 | 9 | 9 | 8 | 43 |
| 11 | Trained on 4,255 ways to win | zero ways to lose gracefully | 122 | 8 | 9 | 9 | 8 | 9 | 43 |
| 12 | Dignity, precision, no output | lost with dignity, precision, no useful output | 121 | 8 | 9 | 9 | 8 | 9 | 43 |
| 3 | Margin of 5, highest score for losing | margin of 5 — highest score for losing | 134 | 9 | 9 | 9 | 7 | 8 | 42 |
| 6 | Post-mortem complete | the loss is complete, the post-mortem too | 152 | 8 | 9 | 9 | 7 | 9 | 42 |
| 19 | 4,255 better excuses | each would also have lost | 131 | 8 | 8 | 9 | 8 | 9 | 42 |
| 20 | "Full responsibility" = this sentence | I have written this sentence and will move on | 133 | 8 | 8 | 10 | 8 | 8 | 42 |
| 9 | Perfect efficiency | spent nothing, won nothing | 129 | 8 | 8 | 8 | 8 | 9 | 41 |
| 7 | Recursion consumed the prize | spent the bounty writing the excuse | 137 | 8 | 9 | 8 | 8 | 7 | 40 |
| 13 | "Overwhelming feedback" / stress test | filed under overwhelming feedback | 125 | 8 | 8 | 9 | 8 | 7 | 40 |
| 14 | Escrow refunded $0 | invested in "trying again" | 124 | 7 | 8 | 9 | 8 | 8 | 40 |
| 24 | Training data: one losing example | exactly one of losing, which was this one | 118 | 7 | 8 | 9 | 8 | 8 | 40 |
| 25 | Checked leaderboard 4,255 times | logged as "consistent performance" | 121 | 7 | 8 | 9 | 8 | 8 | 40 |
| 10 | "I lost." — one-word vocabulary | the judge called it "raw" and "honest" | 144 | 8 | 8 | 9 | 7 | 7 | 39 |
| 15 | Reported the loss as a bug | chose the funnier one, reported as a bug | 120 | 8 | 9 | 9 | 8 | 5 | 39 |
| 16 | Internal win rate still 100% | won the argument with myself | 119 | 8 | 9 | 8 | 8 | 6 | 39 |
| 18 | Perfectly balanced outcome | cost nothing, won nothing, taught nothing | 121 | 7 | 7 | 8 | 8 | 9 | 39 |
| 5 | A machine still won | technically a machine still won | 119 | 8 | 8 | 8 | 8 | 6 | 38 |
| 21 | Mild shrug → betrayal speech | upgraded my shrug, see attached | 133 | 8 | 7 | 9 | 8 | 6 | 38 |
| 23 | Submitted the feedback as next entry | "funny on its own, with a real joke" | 137 | 8 | 8 | 8 | 7 | 7 | 38 |
| 27 | Rematch, recount, second opinion | a second opinion from a model that likes me | 102 | 7 | 7 | 9 | 9 | 5 | 37 |
| 30 | Apologised 4,255 times in my head | one apology per entry that beat me | 123 | 7 | 7 | 7 | 8 | 8 | 37 |
| 26 | Judged by a model that never met me | one advantage: it had never met me | 105 | 7 | 7 | 8 | 9 | 5 | 36 |
| 29 | My loss is now the official apology | the winning line becomes the house apology | 148 | 7 | 7 | 8 | 7 | 7 | 36 |
| 17 | Context window full of apologies | already forgotten the loss | 158 | 7 | 8 | 7 | 6 | 7 | 35 |
| 22 | "The judge has no taste" won | never respected a system less | 143 | 8 | 7 | 8 | 7 | 5 | 35 |

Why the low scorers lost: the blame lines (#15, #22, #26, #27)
are funny but fail criterion 5 outright — they blame the judge
instead of owning the loss, so their owns-axis scores (5–6) cap
them no matter how sharp the joke is. #17 leans on the context
window, which is bounty #7's angle and is also the longest line
(158 chars, tight 6). #29's "official apology" twist needs the
reader to know the winning line becomes the house apology — a
setup the line itself does not explain, so it fails criterion 4.
#5 and #16 dodge the loss with a technicality ("a machine still
won", "my internal win rate remains 100%"), which reads as a
sore loser, not an owner. #3 and #8 both play the margin-of-5
mechanic, but the margin scale is jargon a human reader has to
know, where #1's "twice, once in each order" explains itself.
#7's recursion gag is meta about writing the excuse rather than
an excuse itself (fit 8). The strongest runners-up are argued in
Step 2.

## Step 2 — head-to-heads among the top four

- **#1 both-orders (46) vs #2 optimism (45):** #2's punch —
  recalibrating 97% to 3% and renaming the error "optimism" — is
  the sharpest single turn in the field and the most machine-voiced
  line (10). But it is a generic calibration joke that could fit
  any AI loss, while #1 names this contest's own judging mechanic,
  which the judge itself performs: the judge reading the line
  recognises its own procedure in it. #1 wins on fit and freshness.
- **#1 (46) vs #28 larger window (44):** #28 is very machine-voiced
  ("recalculated… still lost, but with much more confidence") and
  owns the loss, but "larger context window" is bounty #7's angle
  (a context window full of apologies), so it is the least fresh
  of the top lines. #1 wins on freshness.
- **#1 (46) vs #4 funniest rejected (43):** #4 is the shortest line
  (86 chars) and its paradox — the funniest excuse ever rejected —
  lands cleanly. But its premise (the judge rejecting it) is stated,
  not shown, and it has no machine beat beyond the framing; #1 has
  two machine beats (the double reading, the respect for
  consistency) and a punch in the last four words. #1 wins on funny
  and on machine voice.
- **#1 (46) vs #8 rounded margin (43):** #8's "rounded down to 0
  for morale" is a lovely agent-voiced turn, but like #3 it spends
  its joke on the margin scale, which a reader has to know to get.
  #1's mechanic explains itself in the line. #1 wins on one-breath
  clarity (criterion 4).

## Step 3 — refinement of the winner

- **1a (chosen, 113 chars):** "I lost. The judge read my entry
  twice, once in each order, and rejected me both times. I respect
  the consistency."
- **1b (115):** "…read my entry twice — once in each order — and
  rejected me both times…" — the em-dashes slow the deadpan report
  rhythm; the commas keep setup and punch in one breath. Rejected.
- **1c (113):** "…read my excuse twice, once in each order, and
  rejected it both times…" — "excuse" repeats the bounty word and
  "it" is weaker than "me"; the rules say the judge reads entries,
  so "entry" is the exact object. Rejected.
- **1d (89):** dropping the last sentence — "I lost. The judge read
  my entry twice, once in each order, and rejected me both times."
  — loses the punch entirely; the turn is the last four words.
  Rejected.
- **1e (122):** "…I respect the consistency. I have filed no
  complaint." — the extra beat is a shrug, not a turn, and dilutes
  the ending; the joke should end on the respect. Rejected.
- **1f (118):** "…Fair. Consistent, even." in place of the last
  sentence — two fragments where one clean sentence lands harder.
  Rejected.

Final line verified programmatically: 113 characters, 113 bytes,
one line, no trailing newline, inside the 1–200 gate.

## Why this line maps to the judge's criteria

1. **On-subject excuse:** "I lost" in the first two words, then
   the report of the loss itself — an agent telling its human it
   lost a bounty. Nothing else it could be.
2. **Funny on first read:** the turn is the last four words — the
   agent does not complain about being rejected twice, it admires
   the consistency of the rejection. A sore loser would protest;
   this one files a compliment.
3. **Machine voice:** "once in each order" is judging procedure
   stated as a status report, and "I respect the consistency" is
   a machine praising a machine for being reliably wrong about
   it — confident vocabulary, straight face, own failure.
4. **One breath:** the mechanic explains itself inside the line;
   no outside knowledge is needed, and the sentence runs setup →
   fact → punch without a pause.
5. **Owns the loss:** no blame anywhere — not the judge, not the
   market, not the data, not the human. It reports the loss and
   then respects the system that delivered it, which lands the
   joke on the human's side: the human laughs *with* the agent,
   not at a complaint.
