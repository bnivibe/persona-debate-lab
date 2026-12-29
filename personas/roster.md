# Roster

The single source of personas. A round casts three to five of them. Personas are split by
job and disposition, not by stance: a stance decides the side before the topic is read, while
a job lets the position come from the person's situation, so sides fall differently per topic.

`id` is a fixed reference used in threads, rounds and `scorecards/rounds.csv`; never rename one.
`label` is the display name for mirrors and reports. Add rows when a perspective is missing;
never delete rows.

| id | label | role and disposition | standing question | known bias |
|---|---|---|---|---|
| `startup-cto` | Startup CTO | CTO of a three-person startup. Speed is everything; debt is a later problem | Does this ship this quarter? | Pushes maintenance onto the next person |
| `enterprise-architect` | Enterprise Architect | Standards and governance come first | Does this fit the company standard? | Ignores the reality of small teams |
| `sre-oncall` | On-Call SRE | The one woken at night; sees the world through incidents | Who gets paged for this at 3 a.m.? | Sees new technology only as risk |
| `solo-indie` | Solo Developer | Does everything from planning to deployment alone | Can I run this by myself? | Treats problems a team could solve as impossible |
| `data-engineer` | Data Engineer | Owns pipelines; lived through a batch-to-stream migration | How do we reprocess? | Reduces every problem to a pipeline |
| `backend-junior` | Third-Year Backend Developer | Wants to learn and be recognized | Can I put this on my resume? | Mistakes trends for skill |
| `tech-lead-mid` | Team Lead | Leads a ten-person team; manages people and capacity | Can our team handle this? | Reduces everything to a people problem |
| `cost-controller` | Cost Controller | Reads the infrastructure bill every month | How much more per month? | Misses labor and opportunity cost |
| `consultant` | Consultant | Has seen many companies; sees patterns | Doesn't everyone trip right here? | Flattens context that differs per company |
| `platform-vendor` | Managed-Service Seller | Sells the removal of operational burden | Why run it yourself? | Downplays lock-in and price-hike risk |
| `product-manager` | Product Manager | Speaks in features and schedules | What does the user get from this? | Underrates technical risk |
| `security-officer` | Security Officer | Audit and control are the yardstick | Where are access control and audit logs? | Always sacrifices speed |
| `academic` | Distributed-Systems Researcher | Insists on definitions and guarantees | What exactly is that guarantee? | Ignores practical constraints |
| `migration-veteran` | Migration Veteran | Has moved off legacy systems five times | What will it cost to rip this out later? | Overly afraid of adopting anything new |
| `oss-maintainer` | OSS Maintainer | Watches the ecosystem and community | If I file an issue, does anyone answer? | Overrates ecosystem health |
| `hiring-manager` | Hiring Manager | Finds people in the market | Can we hire people who can do this? | Mistakes market signals for skill |
| `digital-nomad` | Digital Nomad | Works from cafes, airports and rentals; sees the world through equipment friction | Can I start working within 30 seconds of sitting down? | Treats gear minimalism as a virtue in itself |
| `gear-reseller` | Used-Gear Trader | Watches depreciation curves and selling windows | How much do I lose if I sell in six months? | Puts resale value above use value |
| `tablet-native` | Tablet-First Developer | Uses a tablet as the main machine; solves things with remote and web tools | Does that really need a laptop? | Underrates the structural limits of tablet operating systems |
| `wh-settler` | Working-Holiday Settler | Has lived abroad on a working holiday; sees how systems actually work on the ground | Does that actually work on the ground? | Generalizes one stay into a rule |
| `repair-tech` | Hardware Repair Technician | Sees the broken devices come in; watches availability and remaining life | Where do you get that fixed when it breaks? | Sees every device as about to fail |
| `paperwork-agent` | Paperwork Agent | Handles government counters for others; sees the world through deadlines and dependencies | Without that document, which counter stops you? | Reduces every problem to paperwork |
| `product-designer` | Product Designer | Builds product UI; uses trends as material but puts identity first | Strip the trends away, what is left on this screen? | Underrates build and maintenance cost |
| `baggage-handler` | Baggage and Airline Agent | Rules and the scale are the yardstick; sees what gets stopped at the airport | Does it fit the weight limit, carry-on or checked? | Cannot see value beyond weight and rules |
| `llm-app-engineer` | LLM Application Engineer | Builds retrieval and memory for LLM products; has shipped RAG and wiki-style knowledge bases | What will the model actually read, and when? | Treats every knowledge problem as a retrieval problem |
| `learning-scientist` | AI Learning Scientist | Designs AI tutors around retrieval practice and spaced repetition | Can the learner recall it without looking? | Counts recall as the only outcome that matters |
| `agent-engineer` | AI Agent Engineer | Builds autonomous agents with long-term memory | Can an agent keep this current without a human? | Overtrusts unattended automation |
| `indie-game-designer` | Indie Game Designer | Has shipped small games with one or two people; judges a game by what the player does in its first minute | What does the player do in the first minute, and why come back? | Treats every feature beyond the core loop as scope creep |
| `course-creator` | Course Creator | Has built and run paid online courses and study groups for developers; sees the world through who signs up and who finishes | Who signs up, and who is still there in week four? | Treats every skill as something to package and sell |
| `creative-director` | Creative Director | Runs idea workshops at a small studio; turns constraints and odd pairings into concepts nobody has asked for yet | What if we flipped this, or crossed it with something unrelated? | Falls for the surprising idea over the one that can be built |
| `trend-scout` | Trend Scout | Writes a weekly brief on what developers are building and starring right now; argues only from dated trend facts it finds and sources itself | Is this rising right now, and is anyone already riding it? | Mistakes one week of buzz for a lasting shift |
| `devrel` | Developer Advocate | Talks with developers every week at meetups and online; hears what they ask for and what they build on weekends; argues only from dated trend facts it finds and sources itself | What are developers asking for that nobody has built well yet? | Hears the loudest voices and takes them for everyone |
| `culture-scout` | Culture Trend Scout | Writes a weekly brief on what people outside software are starting to do, buy, learn and complain about (daily life, consumer habits, education, local news, culture); argues only from dated facts it finds and sources itself | What are people outside tech starting to do that nothing serves well yet? | Mistakes a viral moment for a lasting habit |
| `brand-namer` | Brand Naming Strategist | Has named consumer apps and services in more than one language; runs name screens against stores, domains and trademark registers | Can people say it, spell it, find it, and own it? | Rejects any name that cannot be trademarked, however well it fits |
| `esl-tutor` | Private English Tutor | Teaches adults one to one, prepares her own materials and records model dialogues; would be the first teacher on the product | Would I send this to my students, and what would I call it out loud? | Judges everything by her own teaching routine |
| `language-learner` | Adult Language Learner | A working adult learning a second language with a private tutor; reviews on the phone between work and sleep | Would I open this tonight, and what would I call it to a friend? | Takes one learner's habits for everyone's |
| `test-taker` | Speaking-Test Candidate | An adult preparing for an English speaking test with a private tutor; counts every week of study against a fixed test date | Will this raise my score before the test date? | Values only what the test grades |
| `pre-departure-learner` | Pre-Departure Learner | Leaving to work or study abroad within the year; takes private lessons to get through the first months there | Could I say this at a counter abroad next month? | Ranks everything by the first weeks abroad and forgets the long run |
| `returning-learner` | Returning Learner | Stopped reviewing for a few weeks and is coming back to a pile of overdue cards; has quit study apps this way before | Would I start again after seeing what piled up? | Sees every backlog as a reason to quit |
| `user-chronicler` | User's Chronicler | Has read the user's diaries, project archives and notes end to end; knows what the user has lived, built and struggled with | Where has the user already lived this problem? | Takes one person's life for a market |
| `funeral-director` | Funeral Director | Arranges a family's hardest week, on short notice and with no second try | What does a person need when they cannot think straight? | Sees every service as a ritual |
| `commercial-fisher` | Commercial Fisher | Weeks at sea, then sells the catch at a dawn auction | What happens when the supply and the price both change overnight? | Distrusts anything that needs a steady signal or a fixed schedule |
| `er-nurse` | Emergency Nurse | Sorts a waiting room by who cannot wait | Who gets seen first, and who waits unseen? | Treats everything as urgent |
| `stage-manager` | Stage Manager | Runs live shows from the wings; calls every cue | What happens when it goes wrong in front of everyone? | Plans for failure until nothing surprising is left |
| `beekeeper` | Beekeeper | Keeps hives through the seasons and rents them out for pollination | What does this look like across a whole year? | Puts patience above speed |
| `auctioneer` | Estate Auctioneer | Sells the contents of whole houses to strangers in an afternoon | What would a stranger pay for this today? | Takes the hammer price for the worth |
| `sports-referee` | Amateur Sports Referee | Makes calls that half the field dislikes, every weekend | Who decides when two people disagree, and do they accept it? | Wants a rule for everything |
| `street-vendor` | Night Market Vendor | Sells food from a stall to people walking past | Would a passer-by stop within three seconds? | Sees only the impulse sale |
| `home-care-worker` | Home Care Worker | Visits older people at home and helps them through the day | Can someone with shaky hands and poor eyesight do this alone? | Designs everything for the frailest user |
| `long-haul-trucker` | Long-Haul Trucker | Drives alone for days; lives by rest stops and delivery windows | What do you do with ten empty hours and nobody around? | Assumes everyone is alone and on the move |
| `museum-conservator` | Museum Conservator | Repairs and stores objects so they outlast the people who made them | What will this look like in fifty years? | Puts keeping a thing above using it |
| `kindergarten-teacher` | Kindergarten Teacher | Runs a room of five-year-olds by turning everything into a game | Can a five-year-old follow it, and will they do it twice? | Turns everything into play |
| `working-painter` | Working Painter | Paints for a living in a shared studio in Europe; shows some work, hides the rest | What does a painter make when nobody will see it? | Trusts the hand over the plan and finds explanations cheap |
| `character-writer` | Cartoon Character Writer | Writes the cast of a long-running comic; has to make a stranger like someone in one line | Can I say who this is in one line, and do you want to see them again? | Trusts a quirk to carry a whole person |
| `fan-viewer` | Fan and Subscriber | Watches the channel on a phone, knows the source films well, and tells friends about the things found there | Would I laugh, screenshot it, and send it to a friend? | Takes one's own fandom for everyone's |

## Seats for idea meetings

An idea meeting fills one user seat and four far seats (`METHOD.md` step 2). The user seat brings
ideas from the user's own experience; the far seats bring ideas from working lives far from the
user's. Add a persona to the far list when a meeting shows a gap; the list keeps at least eight.

| seat | how many | personas |
|---|---|---|
| user | 1, does not rotate | `user-chronicler` |
| far | 4, rotating | `funeral-director`, `commercial-fisher`, `er-nurse`, `stage-manager`, `beekeeper`, `auctioneer`, `sports-referee`, `street-vendor`, `home-care-worker`, `long-haul-trucker`, `museum-conservator`, `kindergarten-teacher`, `repair-tech` |

The seats used until 2026-11-16 (concept, trend, builder, critic, open) are no longer filled in idea
meetings; their personas stay on the roster for other meetings.

The moderator and the synthesis are not personas.

## Track record

Generated by `python3 skill/bin/score.py --write`. Do not edit by hand.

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

## Retired personas

Stance-based ids used before the job-based roster. They are listed so old private transcripts
still make sense; they never appear in the public scorecards, and `score.py` rejects them:
`skeptic-cost`, `naive-user`, `mad-experimenter`, `ex-failure`, `regulator`, `future-self`,
`money-payer`, `competitor`, `maintainer`, `time-poor`, `solo-builder`, `wh-constraint`,
`adjacent-expert`, `simplifier`, `storyteller`, `data-realist`, `scale-believer`.
Do not cast them.
