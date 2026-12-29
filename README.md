# persona-debate-lab

<!-- bnitech:card -->
- **Problem:** Multi-persona AI debates end in a transcript, and nobody checks whose ideas held up or got used.
- **Who it helps:** Anyone who uses Claude Code to think a decision through from several sides.
- **Try it (about 10 minutes):** Clone this repo, copy `skill/` to `~/.claude/skills/idea-debate/`, give it the two paths in the Settings table of `skill/SKILL.md` (your clone, and a private folder for notes), then ask Claude Code to debate a decision you face.
<!-- /bnitech:card -->

A method for running multi-persona AI debates as meetings with the user in the room, and scoring
the personas against what actually happened afterwards.

Most persona debates stop at the transcript. This repo keeps the parts that make the next debate
better: one roster of personas with their known biases, a scorecard per persona (did their ideas
survive rebuttal, did they misread facts, did the user end up using their ideas, did it work),
the protocol, and the lessons learned.

- `METHOD.md`: how a meeting runs, step by step
- `personas/roster.md`: the cast
- `scorecards/rounds.csv`: one row per persona per round, counts only
- `scorecards/outcomes.csv`: one row per round, with the user's 1 to 5 rating of how useful it was
- `lessons/LESSONS.md`: what changed the method and why
- `reports/`: dated progress reports on what changed and whether the ratings moved, latest
  [2026-10-31](reports/2026-10-31-progress.md)
- `skill/`: the Claude Code skill that runs meetings, its templates, `score.py` and a chat mirror
- `guard/`: the privacy guard that keeps personal details out of this repo

## How a meeting runs

```mermaid
flowchart LR
    C["Cast 3 to 5<br/>by track record"] --> O["Opening<br/>statements"]
    O --> T["Turns: object, support,<br/>answer, ask"]
    T -- "a question only<br/>the user can answer" --> U["The user<br/>answers"]
    U --> T
    T --> E["Closing<br/>statements"]
    E --> M["Minutes"]
    M --> D["The user<br/>decides"]
    D --> S["Outcome<br/>scored"]
    S -. scorecards .-> C
```

The personas talk to each other in turns, and each one keeps its memory for the whole meeting.
When one needs a fact or a decision only the user has, the meeting stops and asks the user, and
the answer goes to everyone. The moderator has no opinion: it gives the floor, flags misread facts
as they happen, and writes minutes that hold only what was said in the room. When the real event
has happened, the outcome goes back into each persona's scorecard, so the next cast picks better.
`METHOD.md` has every step.

A meeting that looks for new ideas fills five seats. One user seat holds the persona that knows the
user's experience: it reads the user's material first and brings ideas from it. Four far seats hold
personas whose working lives are far from the user's: each is dealt two far fields at random,
starts there, reads the user's material last, and rotates out after two meetings in a row. Every
idea carries a seed line saying where it came from. The seats changed to this on 2026-11-15, so
that most ideas start somewhere the user has not been.

## Track record

<!-- scoreboard:start -->
| persona | rounds | proposals | survival | fact errors | adopted | hit rate |
|---|---|---|---|---|---|---|
| `startup-cto` | 5 | 11 | 55% | 2 | 0 | 0% |
| `sre-oncall` | 1 | 2 | 100% | 0 | 0 | n/a |
| `solo-indie` | 12 | 35 | 43% | 7 | 4 | 33% |
| `data-engineer` | 5 | 11 | 82% | 1 | 0 | n/a |
| `backend-junior` | 2 | 4 | 100% | 1 | 0 | n/a |
| `tech-lead-mid` | 1 | 2 | 100% | 0 | 0 | n/a |
| `cost-controller` | 2 | 4 | 50% | 0 | 1 | 100% |
| `consultant` | 5 | 10 | 80% | 2 | 1 | 33% |
| `platform-vendor` | 2 | 4 | 25% | 1 | 0 | n/a |
| `product-manager` | 3 | 9 | 56% | 1 | 1 | 100% |
| `security-officer` | 3 | 6 | 100% | 1 | 1 | 100% |
| `migration-veteran` | 6 | 12 | 58% | 0 | 0 | 0% |
| `oss-maintainer` | 2 | 4 | 75% | 0 | 1 | 0% |
| `hiring-manager` | 7 | 18 | 67% | 0 | 0 | 0% |
| `gear-reseller` | 1 | 2 | 100% | 1 | 0 | n/a |
| `wh-settler` | 3 | 6 | 50% | 0 | 0 | 0% |
| `paperwork-agent` | 1 | 2 | 50% | 0 | 0 | n/a |
| `product-designer` | 8 | 19 | 47% | 1 | 2 | 20% |
| `llm-app-engineer` | 4 | 9 | 78% | 0 | 0 | 0% |
| `learning-scientist` | 6 | 15 | 33% | 2 | 1 | 50% |
| `agent-engineer` | 6 | 12 | 75% | 1 | 1 | 50% |
| `indie-game-designer` | 4 | 14 | 86% | 1 | 2 | 25% |
| `course-creator` | 3 | 12 | 58% | 2 | 0 | 0% |
| `creative-director` | 7 | 18 | 39% | 1 | 1 | 25% |
| `trend-scout` | 4 | 8 | 38% | 1 | 3 | 100% |
| `devrel` | 2 | 4 | 50% | 1 | 2 | 50% |
| `culture-scout` | 7 | 21 | 43% | 2 | 1 | 20% |
| `brand-namer` | 1 | 4 | 50% | 1 | 1 | 100% |
| `esl-tutor` | 2 | 10 | 90% | 0 | 1 | 50% |
| `language-learner` | 2 | 9 | 67% | 0 | 0 | 0% |
| `returning-learner` | 1 | 6 | 100% | 0 | 0 | 0% |
| `user-chronicler` | 2 | 9 | 67% | 0 | 0 | 0% |
| `auctioneer` | 1 | 3 | 0% | 0 | 0 | 0% |
| `museum-conservator` | 1 | 3 | 0% | 0 | 0 | 0% |
| `kindergarten-teacher` | 1 | 4 | 100% | 0 | 0 | 0% |
| `working-painter` | 1 | 3 | 0% | 0 | 0 | 0% |
| `character-writer` | 1 | 4 | 100% | 0 | 1 | 100% |
| `fan-viewer` | 1 | 4 | 100% | 0 | 1 | 100% |

Method: 12 rated round(s), 13 awaiting an outcome; average rating 3.1 of 5; ideas used 17%.
<!-- scoreboard:end -->

## Privacy

Debates are about real decisions, so transcripts stay private. This repo holds only the method and
counts. `guard/check_public.py` blocks Hangul, contact details, money amounts, links outside an
allowlist, a private list of names, files it cannot read as text, and any path outside the expected
layout. It runs in the pre-commit, commit-msg and pre-push hooks (install them once per clone with
`sh guard/install-hooks.sh`) and in CI, which checks every commit of a push or pull request, not
only the final snapshot. Before a push it also checks the name of every branch and tag being pushed
and the message of every annotated tag, and CI checks the tag message again on a tag push. Pull
requests from forks fail the guard, because the private list is a repository secret that forks
cannot read.

What the guard cannot see:

- Only Hangul is blocked, not every script other than English. Text in another script passes the
  script check; only the private list of names still applies to it.
- It reads one line, or one name, at a time, so a value split into pieces and joined in code (a
  phone number built from string concatenation, for one) passes unseen. The tests build their
  fixtures exactly that way so the guard does not flag the tests themselves. That is why every
  fixture must be a reserved fiction value and nothing else: phone numbers 555-0100 to 555-0199,
  reserved example domains such as example.org or the .invalid ending, and plainly made-up amounts
  such as 4,321. Never put a value from anyone's records into a test, whole or split.

## License

MIT
