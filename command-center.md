# Findversity Command Center

[Findversity](https://findversity.com/) helps students in Pakistan compare universities and follow admissions news. I built Command Center so our editors could see what the AI agents were working on, review drafts and decide what to publish.

[Compare two recorded runs](https://mianharis.vercel.app/#agent-evals) · [See the publishing system (PDF)](https://mianharis.vercel.app/Findversity.pdf)

## From a notice to a story

Take a scholarship announcement. Several sites might report the same opportunity. Before we spend time writing and illustrating it, a Python check compares the source links and headline with stories we’ve already published.

An editor chooses a topic from the remaining leads. An agent drafts the story, then code checks the format, source links and captions. Another duplicate check runs before image generation. The editor reviews the artwork in Studio and can send it back for changes.

I built the backend in Python with FastAPI and PostgreSQL. The React dashboard shows each stage, including the time a run spends waiting for an editor.

## What the evaluation bar measures

The bar gives the editor a quick summary across the app. Opening it shows the individual stages and runs behind the numbers.

![Findversity Command Center dashboard showing a 92.2% success rate across 51 completed runs and estimated costs by stage](./agent-evals.png)

In this snapshot from December 31, 2026, the dashboard tracked **53 runs**. Three numbers are worth unpacking.

| Metric | How to read it |
| --- | --- |
| 47 of 51 completed runs succeeded | A successful run can publish a story, archive approved work or catch a duplicate early. Two runs had no final outcome yet. |
| 274 of 333 checks passed | One run can have several checks. Passing them tells me the files meet our rules. An editor still needs to check the facts and usefulness. |
| $1.28 in estimated savings | I price the writing and image work we skipped using configured rates. This estimates avoided costs, so I keep it separate from actual billing. |

The **84.6 workflow score** combines automated checks, the outcome of each run and cost efficiency. A draft can pass every format check and still give the wrong deadline. That’s why editors rate accuracy and usefulness separately. No one had rated the work in this snapshot yet.

## Where the timer went wrong

A carousel with six slides took **14m 02s** from start to finish. The first timer counted 3m 42s of work and 4m 30s of review. That left 5m 50s unexplained.

I found the missing timestamp at the handoff from writing to design. The start, finish and both review windows were intact, so I could recover the time outside review without guessing how to divide it between the two stages.

| Run | Elapsed | Waiting for review | Active |
| --- | ---: | ---: | ---: |
| Carousel | 14m 02s | 4m 30s | 9m 32s |
| News article | 12m 36s | 4m 33s | 8m 03s |

Those two runs account for the **8m 47s** active average in the screenshot. I now record the handoff and exclude runs with incomplete totals from that average.

[Back to my profile](https://github.com/M-HARiS-2003) · [Launch post](https://www.linkedin.com/feed/update/urn:li:activity:7544291364184952832/)
