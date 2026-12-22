# Pecan Ridge: where to run the pilot

Simulated company. Not a real business or an investment document.

3 December 2026. From the operations chief, for the Board meeting on 10 December 2026.

## What we ask the Board to decide

1. **Approve a pilot at our Waxahachie bakery, from January to June 2027, costing no more than $0.6M.**
2. **Keep on hold the $3.6M** it would take to connect our other five bakeries.
3. **Set the test** that the pilot must pass before anyone asks for that money again.

We recommend all three. The pilot tests one thing: whether a warning from a machine can reliably lead to a decision, a repair and a full truck.

It may not pay for itself quickly, and we promise no saving. The fund plans to sell the company around the end of 2030. In the base case, the plan management and the fund work to, the fund would get back 2.05 times its money; its target is 2.5 times. The pilot will not close that gap. What it buys is an answer, by June, to whether $3.6M would be well spent.

*Tags: `plant` means counted from Waxahachie's records, 5 January to 30 November 2026. `assumed` means it rests on our estimates of that bakery's prices and costs. `invented` covers the rest of the simulated company and this proposal. A bag is one package as sold; for bread, one loaf. EBITDA is profit before interest, tax, depreciation and amortisation. Adjusted EBITDA also leaves out one-off items and the owner's fee.*

## The problem: bread we sold but could not deliver

We promise that no shelf goes empty because of us. Fresh bread cannot be stocked up, so when a line stops unexpectedly, that night's trucks leave light. We lose nearly the whole sale, and often dough already mixed.

| What sudden breakdowns cost | Amount | Tag |
|---|---:|---|
| Waxahachie, bags of bread, buns and rolls not delivered on days with a breakdown repair order, beyond a normal day's shortfall | 412,958 | `plant` |
| Waxahachie, profit lost on those bags, not counting dough thrown away | $652,600 | `assumed` |
| The same, as a share of the bakery's delivered sales, before credit for returned bread | 1.43% | `assumed` |
| Waxahachie, scaled to a full year | $0.72M | `assumed` |
| **Company, if every bakery lost at Waxahachie's rate** | **$5.8M a year** | `invented` |

**Please do not rely on the last line yet.** It would equal 14% of the adjusted EBITDA we expect for 2026, but it stretches one bakery's rate across nine. Our confidence in it is low. In November the finance chief declined to give a figure for stoppages because our bakeries still do not count them the same way. Testing this number is one of the pilot's first jobs.

Two more cautions. These losses are already in our results, not a new hole. And the figure is what breakdowns cost, not what we could save: some stores may have bought later, and no bakery stops every breakdown.

## One example: five breakdowns, five warnings

Before bread goes into the oven, the dough rises in a warm room called a proofer, and one chain carries every loaf through it. The machine raises an alarm when that chain goes slack. This year it broke down five times, and each time the alarm had been on for 5 to 19 days.

| The five breakdowns together | | Tag |
|---|---:|---|
| Bags of bread short on those days | 102,944 | `plant` |
| Share of the year's bread shortfall | 13.5% | `plant` |
| Bread orders that did not go out, by day | 22% to 40% | `plant` |
| Hours of repair | 29.8 | `plant` |
| Profit lost on the bags beyond a normal day's shortfall | about $0.14M | `assumed` |
| Dough thrown away | about $0.02M | `assumed` |

**Customers.** Every customer was probably hit. No record says which customer got which bag; shared out by store count, each chain, and the independent grocers together, got about 68% to 74% of its bread across the five days, against about 96% on average on all other days, which include other breakdowns (`plant`). We have no record of a customer leaving over it. But our largest customer buys 21% of everything we sell, and I would not want to explain a sixth breakdown.

**What was missed.** The alarm came on seven times this year. Five times it ended in a breakdown; planned chain work ended the other two, but both times the alarm returned weeks later, so that work must be repeated. A maintenance Saturday fell between every alarm and what ended it. While the alarm was on, mechanics adjusted the machine seven times, so people saw the chain misbehave; a work order has no space to say why, and none cleared the alarm. Chain stops logged in the business system came with the alarm on or off, so they did not single out the danger (`plant`).

**Why nobody planned the repair in time, we do not know.** I am responsible for our bakeries, and I will not guess at the reason or blame a shift. Our records do not show who had the job of turning that alarm into a decision.

The same weakness shows in our quality checks. This year nine metal detector tests were missed; each time, bags were held, screened again and released: 83,888 in all (`plant`). Another 45 runs have no test on record, so nothing triggered a hold, and they shipped. Two bread runs each had one core temperature below the 200 °F minimum, probed after a burner went out; the next probe passed. Of their 39,422 bags, 13,892 were held and released within four hours. Our procedure gives that decision to the bakery's food safety and quality manager, and destroys such bread unless the bake's records show the probe read low. The oven's zone 2 fell 65 °F and 47 °F around those probes, so the releases went against the written rule and the machine record (`plant`). The records keep each decision, not who made it or why, and cannot settle the safety of what shipped. A buyer would ask.

## Why not simply connect the other five?

Four bakeries already have a UNS (a unified namespace: one live layer where machines and business systems share their data). We have spent $1.9M on it (`invented`).

It was the right first step: it recorded every warning, which is how we can trace these breakdowns. But live data does not repair a chain. Someone has to own the warning, have the authority to plan the work, and check that it held. Connecting five more bakeries before fixing that may buy $3.6M of warnings nobody acts on.

## The choice of bakery

**Entry test:** the bakery must already have a UNS. Otherwise we would test the wiring and the way of working at once. Four bakeries pass. We scored each from 1 to 5.

| | Weight | Waxahachie | Texas Bakery 2 | Plains Bakery 1 | Gulf Bakery 1 |
|---|---:|---:|---:|---:|---:|
| Records complete and joined up | 20% | 5 | 4 | 3 | 2 |
| A recent failure we can trace | 20% | 5 | 4 | 3 | 3 |
| Customers at risk | 20% | 4 | 5 | 4 | 3 |
| Range of processes | 15% | 5 | 3 | 4 | 3 |
| Local leaders have time | 15% | 3 | 5 | 4 | 4 |
| Size and risk | 10% | 3 | 4 | 4 | 5 |
| **Total** | | **4.30** | **4.20** | **3.60** | **3.15** |
| Sales, 2026 outlook | | $48M | $61M | $52M | $49M |
| Complete order lines, worst month of 2026 | | 91.0% | 91.8% | 92.6% | 94.9% |

*Scores are management's judgment (`invented`). Waxahachie's sales are `assumed` and its worst month is `plant`. The other bakeries' figures are `invented`. "Size and risk" covers how busy a site is and what a disruption there would cost, as well as its size. On that line, a higher score means less risk.*

**The lead is narrow.** Take one point off Waxahachie on any line and it ties or loses. The scores support a judgment; they do not prove it.

### The case for Texas Bakery 2

A sensible director could choose it. It is our largest bakery, so success there would be worth more, and more of our customers' orders depend on it. Above all, its leaders have time; a pilot nobody has time for fails however good the data.

There is also a fair doubt: Waxahachie's records may be better than most, so a method that works there may not work elsewhere.

### Why we still choose Waxahachie

- **We can follow a failure from start to finish,** from the first warning to the store that went short. At Texas Bakery 2 we would spend part of the pilot building that picture.
- **It makes bread, buns and sweet rolls on one site,** so we learn about three kinds of line at once.
- **A failure would be contained.** It is the smallest of the four, about 12% of company sales, with 150 people (`assumed`). Its busy schedule is why it still scores only 3 on size and risk.

Its weak point is leaders' time. If they cannot free enough by 31 January, we stop and propose Texas Bakery 2.

## What the money buys

| | $ million | Tag |
|---|---:|---|
| One-off cost: software, setup and training | 0.45 | `invented` |
| Yearly running cost | 0.08 | `invented` |
| **Most we may spend without coming back to the Board** | **0.6** | `invented` |

**"Why not just tell someone to watch the alarm?"** We will: this month the bakery names an owner for the proofer alarm, at no cost, whatever the Board decides. So do not credit the pilot with every proofer breakdown avoided next year.

The money is for what a name on a list cannot do: every important machine, every shift. Each warning reaches its owner on one screen: for the proofer, the alarm, how long it has been on, the adjustments made and the stores that depend on it. A run closing with no metal detector test shows before the trucks load. The decision is recorded, and whether the repair held. Most machines have no alarm like the proofer's; there the pilot must find earlier signs, and may not find them all.

## What would have to be true for it to pay

This is arithmetic, not a forecast: the $0.45M one-off and $0.08M running costs, with yearly profit valued at 8.5 times, our base-case sale multiple.

| If the pilot were to prevent... | Losses avoided a year | After running cost | Years to pay back | Added value at sale |
|---|---:|---:|---:|---:|
| every proofer breakdown | $0.18M | $0.10M | 4.6 | $0.8M |
| a quarter of all breakdown losses at the bakery | $0.18M | $0.10M | 4.5 | $0.8M |
| half of all breakdown losses at the bakery | $0.36M | $0.28M | 1.6 | $2.4M |

*Profit lost is `assumed`; costs and the sale multiple are `invented`. The proofer row is the $0.14M of lost profit and $0.02M of dough above, scaled to a full year. The bakery rows leave out dough. Proofer losses are part of all breakdown losses, so never add the rows. We round each figure separately, so rows that look equal can show slightly different paybacks. Value at sale is before selling costs and management's share.*

**The proofer alone pays back slowly.** At 4.6 years, the cash would not be back before a sale around the end of 2030; at the sale multiple, its $0.8M only about matches the $0.77M spent by then. The pilot pays well only if it works across the bakery. Half of all breakdown losses is a demanding goal that we have not shown can be done.

For scale, each extra $0.1M of yearly EBITDA would add about $0.85M at sale, provided a buyer believes it. That is why the test asks for records a stranger can check.

## The test

The thresholds are ours, and the Board should challenge them.

| Question | What passes |
|---|---|
| **Does every warning have an owner?** | One named person for each, on every shift, with authority to plan the work |
| **Is a decision made quickly?** | At least nine in ten warnings get a recorded decision within one working day: fix now, fix by a date, or accept the risk and say why |
| **Did the repair hold?** | Each repair is checked after one week and again after four, and the share that held is reported. No pass mark is set yet; we will propose one at the March review. (In June 2026 the proofer alarm was back within seven days of a repair.) |
| **Do customers get more of their bread?** | Bags lost to breakdowns other than the proofer's, as a share of orders, at least half below the same months of 2026. The proofer is reported separately and does not count towards a pass |
| **Is the problem real elsewhere?** | The other three connected bakeries count breakdowns by one definition and the finance chief accepts the count, standing in for the five not connected. At the March review the finance chief proposes the loss that would justify the $3.6M; the Board judges whether the count meets it |

**What the answers would mean in June**

- **All five pass:** we would ask the Board to release the $3.6M, one bakery at a time.
- **Losses from breakdowns other than the proofer's fall by less than a quarter, or fewer than half of warnings get a decision in time:** we stop, and say so.
- **Anything in between:** the money stays on hold, and we say what we would change. That includes a low count at the other three bakeries, even if the other four questions pass.

Proofer breakdowns are reported beside these results but count towards neither a pass nor a stop, because naming an owner for that alarm is free.

**A limit on the evidence.** Breakdowns are few, and five good months could be luck. Only one of this year's five proofer breakdowns came between January and May, so the June figures cannot show whether the proofer is fixed. May was also an unusually bad month, which makes the comparison easier to beat. We will show the result with and without May. The first three questions are firmer: they show whether people work differently. We will also report causes of change unrelated to the pilot, such as new equipment or lower orders.

### Stop rules

| When | We stop if |
|---|---|
| 31 January 2027 | Warnings do not have named owners, or the bakery's leaders cannot free the time |
| March 2027, mid-term review | Fewer than half of warnings get a decision in time. The first count from the other three bakeries is also due |
| Any time | Spending would pass $0.6M, or the pilot makes work less safe or deliveries worse |
| June 2027 Board meeting | The Board is not satisfied. Figures will run to 31 May, with June's to follow |

No supplier contract will be signed until the finance chief has agreed the detailed budget.

## The other way to spend our effort: cut maintenance

The Board has a faster choice that deserves a fair hearing.

| | Cut planned maintenance at all nine bakeries | Run the pilot |
|---|---|---|
| Yearly gain | $0.9M | Not known. At most $0.10M to $0.28M in the cases above, which include proofer losses that a named owner might prevent for free |
| Added value at sale | $7.7M | At most $0.8M to $2.4M in those cases, for the same reason |
| How soon | At once | A decision in June 2027 |
| Money needed first | None | Up to $0.6M |
| Main risk | More breakdowns, and a backlog that a buyer finds | It shows little, and the money is gone |

*All `invented`, except that the pilot cases use `assumed` losses.*

**For the cut:** it is larger, quicker and sure to show in the accounts. Four of the five proofer breakdowns came one to four days before planned chain work was due, so the calendar did not protect us.

**Against it:** planned work on that chain is also what ended two of the seven alarms before a breakdown. Breakdowns may already cost us far more than $0.9M a year, though that rests on the weak company figure. If cutting maintenance made them somewhat more common, the saving would vanish, and our customers would notice first.

**We recommend against cutting now.** The pilot will show which planned jobs prevent failures and which could be moved, merged or dropped; we bring that list in June. The saving would be smaller, but would last.

## How sure we are

| Claim | Confidence | Why |
|---|---|---|
| The alarm warned of these five breakdowns | High | All five came with the alarm on. None came without it |
| The breakdowns caused most of the missing bread on those days | High | On a typical day without a breakdown, about 710 bags of bread do not go out. These were 13,900 to 25,600 short |
| Heat, damp, line speed, power cuts or the season was the cause | Tested, and unlikely | None fits all five |
| Acting on the alarm would have prevented them | Likely, not proven | Planned work ended two alarms out of seven, but work on 13 June did not stop a breakdown 10.7 days later |
| What a breakdown costs Waxahachie | Medium | Bags are counted, but prices and costs are estimates |
| The proofer explains the bakery's poor deliveries | Only in part | Its worst month was May, when the proofer did not break down |
| Other bakeries lose at the same rate | Low | One bakery's records |
| The pilot will cut losses by half | Not known | That is what the pilot is for |

*Counts are `plant`, to 30 November; costs are `assumed`.*

## If the Board says no

Five breakdowns at one bakery do not threaten this company, and we would still name an owner for the proofer alarm. But in a year we would face the same question about the $3.6M with no better answer and one year less before a sale.

We would rather spend up to $0.6M to find out.

*The operations chief*
