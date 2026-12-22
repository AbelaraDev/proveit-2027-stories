# Value map: Waxahachie bakery

> Simulated bakery. Bags, pounds, hours and machine readings are plant records (`plant`). Every dollar rests on our own prices, pay and costs, so **every dollar on this page is assumed**. Covers production days 2026-01-05 to 2026-12-15. Nothing here is scaled to the company.

## The answer

- **The problems we can size cost this bakery about $3,080,000 a year (assumed), with each dollar counted once.** About $2,510,000 of that is margin on bags that stores ordered and did not get. That part is an upper limit, because some stores will have bought later. Ingredients, energy and overtime make up only about $570,000.
- **The plant's own best results show about $760,000 a year of it as avoidable (assumed).** $610,000 of this is margin on short bags. Except in Y12, the cost of getting there is not taken off.
- **Lost dough is the main link.** The plant cut 1,494,800 bags from orders in 11 months. For 1.27 million of them, the same product lost enough dough that day to have made them.
- **Two warnings stand out.** Put-off weekly services, and a proofer alarm that no one turned into a planned repair, came before 24 of the 48 breakdowns on the three lines in the plant's fault record. Those breakdowns cost about $430,000 a year (assumed), already inside the total.
- **Every customer is exposed on buns**, about $13.0M of sales a year (assumed). No record shows a customer leaving or ordering less.
- **The avoidable figure has a soft spot.** $355,610 of it is bread at its best quarter. Luck alone would give a quarter that good about 7% of the time.

The five groups below measure different things. Never add them together.

## 1. Yearly cost

Amounts for the period are scaled by 260/247 to a full year of production days.

### Counted in the total

| ID | Problem or gain | Amount at this plant | Part shown avoidable | Tag | Confidence | How it was found | Checker's verdict |
|---|---|---|---|---|---|---|---|
| Y01 | Orders cut short on days when the same product lost enough dough to make them: about 1.27 million bags in 11 months | $2,099,167 a year (assumed) | $529,951 (assumed) | mixed | medium | Short bags beyond the planned cut, matched to lost dough by product and day. Avoidable: bread $355,610 and rolls $42,429 at their best quarter; buns $131,912 against quarters of similar volume only | Confirmed. The checker accepted $823,547 avoidable (assumed). This map counts less, because the best bun quarter had far fewer orders |
| Y02 | The last sesame bun run of the day was never made on 39 of 247 days: its only dough was not mixed, and 46,778 bags were cut | $123,494 a year (assumed) | $77,965 (assumed) | mixed | medium | Sponges set with no dough mixed. The cause, a sponge that waited too long, is inferred. No run was lost when the dough before it was mixed within 4.4 hours | Confirmed. Another checker, using a different test, got $84,000 avoidable (assumed) |
| Y03 | All other short bags: about 174,400 with no matching lost dough that day | $283,387 a year (assumed) | None shown | mixed | low | Contribution on every short bag, less Y01 and Y02 | Worked out again separately, using the checker's figure for Y01: $284,189 (assumed), slightly higher, because that check values Y02 on its own. The bun part, about $194,000 (assumed), is part of a total that was confirmed |
| Y04 | Ingredients in dough and product thrown away; nearly all lost pieces go at the proofer and the oven | $332,067 a year (assumed) | $77,400 (assumed) | mixed | high | Pounds lost at ingredient cost. Machine counters in and out show where pieces go | Confirmed at $380,689 including Y05, with $100,523 avoidable (assumed). Lowered here to $77,400: buns against quarters of similar volume |
| Y05 | Bread dough is cut 1.5% over its recipe weight | $48,622 a year (assumed) | $7,819 (assumed) | mixed | high | Hourly check weights times pieces cut. Avoidable: every month at January's 1.26% | Corrected: the money holds, but the divider must be steadied before the weight is lowered |
| Y06 | Filling, topping, pecans and pans on lost sweet rolls, which the loss report leaves out | $26,156 a year (assumed) | $17,877 (assumed) | mixed | medium | Lost rolls times recipe amounts. Avoidable: the line's best quarter, 0.74% loss against 2.33% | Corrected: the money holds, but it explains the plant's material use variance and must not be added to it |
| Y07 | Overtime from lines running late, half of it on Fridays | $27,483 a year (assumed) | $15,998 (assumed) | mixed | medium | Recorded minutes late times assumed crew and pay. Avoidable: each line's best quarter with a similar load | Confirmed at $40,976 in all (assumed). The bun line's idle part is moved to Y08 |
| Y08 | The bun line was held open 75 minutes late on 40 days after its last bag was packed | $13,493 a year (assumed) | $13,493 (assumed) | mixed | medium | Last bag on the machine counter against the overtime log | Corrected from $11,000. Assumes the crew was only waiting |
| Y09 | Ovens and lines run empty for about 4 to 7 hours after the last product | $50,900 a year (assumed) | $14,100 (assumed) | mixed | high | Gas and power meters after the last piece leaves the oven. Avoidable: the hold each line already reaches on its shortest tenth of days | Confirmed. The gas part, about $8,800 a year (assumed), is the firmer part of the saving |
| Y10 | The plant draws about 235 kW all weekend with nothing running, not counting compressed air | $40,670 a year (assumed) | None shown | mixed | high | Meter readings from Friday night to Sunday night | Confirmed at $41,000. Some of it must stay on |
| Y11 | More than half of all compressed air feeds a constant demand that never stops: leaks or equipment left open | $26,800 a year (assumed) | None shown | mixed | medium | Air flow at weekends, at its share of compressor power | Corrected from $31,500 |
| Y12 | Sweet roll returns creep up as the bagger's seal heaters cool between services | $8,138 a year (assumed) | $5,170 (assumed) | mixed | medium | Return rate by daily seal temperature, against days at 161 °C or more | Corrected: the cost of earlier services is taken off the saving |
| | **Total** | **$3,080,377 a year (assumed)** | **$759,773 (assumed)** | | | Sum of Y01 to Y12 | |

### Already inside the total: causes and other views

These explain the rows above. Do not add them.

| ID | Problem or gain | Amount at this plant | Part shown avoidable | Tag | Confidence | How it was found | Checker's verdict |
|---|---|---|---|---|---|---|---|
| Y13 | 48 breakdowns on the three lines: about 393,000 bags short and 498,000 lb of dough lost | $725,317 a year (assumed) | $364,338 (assumed) | mixed | high | The 48 line breakdowns in the plant's fault record, 5 January to 15 December 2026: breakdown days against normal days of the same line and weekday. The repair orders also hold 48 breakdowns, but not the same 48: they include one on the shipping stacker and lack the bun divider's breakdown on 2 September, whose repair order was never keyed | Corrected from $703,859. The checked avoidable figure was $418,291; this map uses the lower checked figures in Y14 and Y15 |
| Y14 | Weekly service put off on six bread and bun machines: breakdowns became about 14 times as likely (19 in 150 machine-days against 12 in 1,332) | $270,313 a year (assumed) | $230,851 (assumed) | mixed | medium | Service orders against breakdowns. Other causes were tested. The cost of the services, about $28,000 (assumed), is not taken off | Confirmed by two checkers. The other gives $285,476, with $265,172 avoidable (assumed) |
| Y15 | The bread proofer's chain alarm was on 5 to 19 days before all five of its breakdowns | $155,361 a year (assumed) | $133,487 (assumed) | mixed | high | Alarm and motor current against repair orders. Avoidable is likely, not proven, and the top of the range: two alarms ended in planned work with no breakdown, but chain work on 13 June did not stop a breakdown 10.7 days later | Corrected. The other checker gives $153,119, all of it avoidable at most (assumed) |
| Y16 | 13 breakdowns came within days of a completed service | $130,554 a year (assumed) | None shown | mixed | medium | Production days since the last service | Corrected from $109,190. No cause is recorded |
| Y17 | The bun panner and the bread moulder break down and have no service orders on record | $102,568 a year (assumed) | None shown | mixed | medium | Repair orders against service orders | Confirmed. Nothing proves that a service would prevent it |
| Y18 | The bun divider shut off a lane 2 to 21 hours before all five of its breakdowns | $82,232 a year (assumed) | $32,503 (assumed) | mixed | medium | Lane signals against breakdowns | Confirmed, but the saving is weak: the plant has never made such a repair in the cleaning gap |
| Y19 | Days with more small repairs (125 hours in all) also had more short bags and lost dough | $611,792 a year (assumed) | None shown | mixed | low | Regression by line and day | Corrected from $268,345. A link only: these may simply be bad days |
| Y20 | Bagger motors drew more current on the run before many breakdowns: three warned days not already in Y14 | $25,423 a year (assumed) | None shown | mixed | medium | Motor current against earlier runs | Corrected. The signal is real, but it mostly repeats the late service and has many false alarms |
| Y21 | One line-day in six, those with a written stop over 30 minutes, holds 47% of the dough lost and 53% of the short bags | $148,432 a year (assumed) | None shown | mixed | medium | Stop log joined to loss by day | Corrected. Only about $99,700 (assumed) is above the usual rate |
| Y22 | Pieces lost at the proofer and the oven, matched to 1.07 million short bags | $1,766,106 a year (assumed) | $632,254 (assumed) | mixed | medium | Pieces lost against bags short by product and day | Confirmed. The saving is a rough guide, and it also uses the low-volume quarter for buns |
| Y23 | Ingredients in those pieces: 63% go at the proofer, 37% at the oven | $297,305 a year (assumed) | $95,219 (assumed) | mixed | high | Machine counters in and out | Confirmed |
| Y24 | 155 sponges never mixed and 208 doughs never cut | $53,336 a year (assumed) | $35,900 (assumed) | mixed | medium | Sponge and dough records against divider counters | Confirmed, but a few long breakdowns drive the saving |
| Y25 | About 170 doughs were started more than 10 minutes into a full stop further down the line | $38,591 a year (assumed) | None shown | mixed | medium | Dough start times against stops | Confirmed as a ceiling. A stricter count of 71 doughs that made no bag gives $10,350 (assumed) |
| Y26 | Short stops at the bun depanner spoil buns that are already baked | $20,214 a year (assumed) | $3,000 (assumed) | mixed | medium | Each lost piece tied to the fault active at that minute | Corrected from $4,510 avoidable |
| Y27 | All bun cuts: 689,235 bags | $1,266,057 a year (assumed) | $148,225 (assumed) | mixed | medium | Fill compared between quarters of similar volume | Corrected from $359,577 avoidable, because the best single month could be luck |
| Y28 | One heavy bread weight in three drew no adjustment | $3,619 a year (assumed) | $3,619 (assumed) | mixed | medium | Check weights against divider setting changes | Confirmed |
| Y29 | Ten make-up runs were added and never packed, eight of them on buns | $17,206 a year (assumed) | $12,602 (assumed) | mixed | medium | Plan changes against runs packed | Corrected from $17,742, with $15,099 avoidable |
| Y30 | Lines stopped for the day with doughs unpacked on eight line-days: 10,398 bags | $19,858 a year (assumed) | None shown | mixed | medium | Overtime cut-offs against the last runs | Corrected from $33,745: 6,911 of the bags had other causes or are counted elsewhere |
| Y31 | Short products are cut from the last routes while the first routes send the same bake back unsold: sharing would sell about 176,000 more bags | $329,495 a year (assumed) | None shown | mixed | medium | Simulation: each day's shortage shared over all routes in proportion to orders | Confirmed by one checker, corrected by two. Checked range $271,000 to $345,000 (assumed). Never tried, so nothing is shown avoidable |
| Y32 | Extra loaves and buns go to thrift while a later run of the same loaf or bun is short: 68,714 bags | $36,153 a year (assumed) | None shown | mixed | medium | Thrift and short bags by run order | Confirmed as an upper limit |
| Y33 | Friday bakes, for Saturday shelves, are cut harder: bread 7.0% against 4.0%, buns 12.2% against 9.3% | $240,589 a year (assumed) | None shown | mixed | medium | Friday cut rate against other days of the same quarter | Corrected: the claimed saving of $107,467 is withdrawn as chance. The bun gap is borderline |
| Y34 | Sweet roll cuts before Thanksgiving: 2,538 packs | $5,355 (assumed) | None shown | mixed | low | Holiday order peaks against the rest of the season | Corrected from $40,019: the bun holiday effect could be chance |

## 2. Cash once

One-off events at the recorded amount, not scaled to a year. All but C04 also sit inside the yearly total, up to about $207,000 (assumed).

| ID | Problem or gain | Amount at this plant | Part shown avoidable | Tag | Confidence | How it was found | Checker's verdict |
|---|---|---|---|---|---|---|---|
| C01 | Six power cuts: about 62,000 bags short, on 8 June and on the days after the evening cuts | $110,300 (assumed) | None shown | mixed | medium | Power signal against short bags, sponges and start times | Corrected from $59,800: next-day losses added. A stricter baseline gives about $94,100 (assumed) |
| C02 | Six air compressor trips on summer mornings: about 34,300 bags short and bread dough lost | $54,700 (assumed) | $54,700 (assumed) | mixed | medium | Air pressure and compressor temperature against doughs in process. Temperature passed 220 °F 15 to 19 minutes before every trip | Confirmed. Disputed: one checker accepts all of it as avoidable, the other none |
| C03 | The bread slicer ran heavy on new bands before four breakdowns; nearly all the loss was one day, 29 April | $30,526 (assumed) | None shown | mixed | medium | Slicer motor current by band hours | Corrected: not a yearly cost |
| C04 | Two failing seal heaters sent badly sealed sweet rolls to stores: 3,726 extra packs returned | $11,133 (assumed) | $11,133 (assumed) | mixed | high | Seal temperature against returns. The weak seal is inferred | Confirmed by two checkers ($10,851 in the other) |
| C05 | One slicer band hold on 20 May cost the whole day's butter-top order: 4,649 loaves | $9,205 (assumed) | None shown | mixed | high | Holds against truck departures. Valued at full price | Corrected: the claimed $5,433 is not proven, because the plant has never cleared a hold at night |
| C06 | Wrong recipe used three times: 3,744 loaves destroyed and 929 short | $2,561 (assumed) | $2,561 (assumed) | mixed | high | The mixer's recipe number against the run's product finds these three doughs and no others | Confirmed by two checkers. The avoidable figure is an upper limit |

## 3. Sales at risk

These are yearly sales to customers or routes with poor service. They are not losses, and no avoidable part applies. Counted once, the three rows cover about $19.3M (assumed).

| ID | Problem or gain | Amount at this plant | Part shown avoidable | Tag | Confidence | How it was found | Checker's verdict |
|---|---|---|---|---|---|---|---|
| S01 | All seven customer groups: buns filled below 95% two months running, from March for four of them and June for the rest | $12,984,388 a year (assumed) | None shown | mixed | medium | Monthly fill by customer; yearly bun sales | Confirmed. This is all bun sales. The watch rule is ours, and it is one plant fact shared out by store count, not seven signals |
| S02 | The same 15 late routes were short of buns on 133 to 200 of 247 days: all sales on them | $8,472,138 a year (assumed) | None shown | mixed | high | Cut days by route | Corrected wording. Their orders did not fall |
| S03 | Own-label 8-pack hamburger buns are filled worse than the same branded bun; products baked later take the cuts | $835,914 a year (assumed) | None shown | mixed | medium | Same routes and days, own label against brand | Corrected from $7.9M: only this product has a clear, sizeable gap. A second checker confirms the run-order pattern |

## 4. Capacity

Room or time the plant already has. The dollars in K01 to K05 are margin on short bags that are already in section 1.

| ID | Problem or gain | Amount at this plant | Part shown avoidable | Tag | Confidence | How it was found | Checker's verdict |
|---|---|---|---|---|---|---|---|
| K01 | 570,900 short bags would have fitted in hours left inside the normal window, 400,400 of them buns | $996,000 a year (assumed) | None shown | mixed | medium | Hours left after the last dough times line rate | Confirmed as a ceiling: it supposes dough is ready at once |
| K02 | Making up losses after the last run would fit 242,100 bags, but needs an allergen clean in the day | $474,000 a year (assumed) | None shown | mixed | medium | Replay of each loss with the real lead times | Confirmed as an upper limit, before the cost of the clean |
| K03 | One spare bun dough a day could cover some late losses | $94,000 a year (assumed) | None shown | mixed | medium | Replay over 247 days | Corrected from $241,000: one sponge is usable for about 2 hours |
| K04 | Some early losses got no make-up run although there was time | $88,000 a year (assumed) | $21,000 (assumed) | mixed | low | Time of each loss against make-ups added | Corrected from $30,000 avoidable. Disputed: another analysis found no proven missed chance |
| K05 | The bread line has no time left on most Fridays | $99,000 a year (assumed) | None shown | mixed | medium | Last bag against the end of the window | Corrected from $155,000. A full line is not proven to be the only cause |
| K06 | About 47,700 hand-keyed lines, two in five, repeat what a machine already recorded: 398 hours | $13,358 a year (assumed) | None shown | mixed | low | Keyed tables against machine signals | Corrected from $21,321. The 30 seconds a line is a guess |

## 5. Risks not sized

No loss is on record, or none can be proven. None of this says whether any product was safe or unsafe.

| ID | Problem or gain | Amount at this plant | Part shown avoidable | Tag | Confidence | How it was found | Checker's verdict |
|---|---|---|---|---|---|---|---|
| R01 | No metal detector test is recorded as a line finishes, so bags leave before the next test | About 592,000 bags, 2.4% of bags loaded | Not sized | plant | high | Last test of the day against truck departures | Confirmed |
| R02 | Nine missed metal detector tests, all on the night shift; eight came after the first "crew retrained" action was closed | 83,888 bags held and released; 28 hours of re-screening, about $941 of time (assumed) | Not sized | mixed | high | Holds, corrective actions and test times | Confirmed by two checkers |
| R03 | After the two failed detector tests, loaves were packed before the next recorded pass and not held | 17,737 loaves | Not sized | plant | medium | Bagger counters between the failed test and the next pass | Confirmed as a gap in the record. A retest may have been done and not written down |
| R04 | One in five oven flame failures has no relight temperature check on record | 54 of 264 failures | Not sized | plant | medium | Flame failures against temperature checks | Confirmed |
| R05 | Runs shipped with no metal test on record, and allergen changes with no signature; the bun film scanner was off all year | 47 runs (172,004 bags) and 6 changes (23,063 bags) | Not sized | plant | high | Missing records against runs and loads | Confirmed. A gap in proof, not evidence about the product |
| R06 | More safety checks with no record: 81 at the oven and 39 at the detectors | About 245,000 bags past the ovens and 163,000 past the detectors | Not sized | plant | medium | Product flow on the counters between checks | Confirmed. The checker counts more bags than the finding did |
| R07 | Slicer bands run far past their usual hours; band pieces were found twice on one such set | 5 band sets; 13,083 bags held and released | Not sized | plant | medium | Band hours against breaks and holds | Confirmed. Two finds do not prove the cause |
| R08 | Warm dough after water chiller trips gave very low butter-top loaves, with no hold on record | 4 batches, 18,795 bags | Not sized | plant | high | Dough temperature against loaf height checks | Confirmed. Height is a quality limit, and each batch rests on one measured loaf |
| R09 | Power cuts warmed the ingredient cooler above 41 °F, and no decision on the stock is on record | 5 of 6 cuts; up to 52.7 °F | Not sized | plant | high | Cooler and yeast tank temperatures | Confirmed. These are air readings, not product |
| R10 | One flour mill, and about half a day of flour when the first truck is due: one very late truck could stop all three lines | Dry on about 25 of 261 flour delivery days if one truck is late, about 77 if all are. One extra truckload, about $7,300 (assumed), covers it | Not sized | mixed | medium | Silo weights less use during a delay of 11.7 hours, the worst on record | Corrected by two checkers, confirmed by one. It has never happened |
| R11 | Some flour lots are on no mix sheet, so a search by lot number finds no product | 43 of 256 lots, 2.06 million lb; about 30 runs could hold a typical one | Not sized | plant | high | Flour receipts against mix sheets | Corrected: a trace by silo and time still works, but gives a wide list |
| R12 | Nearly half of breakdowns are written up as jams in the stop log | 22 of the 47 breakdown repair orders found in the stop log (the repair orders hold 48), 106 of 229 hours | Not sized | plant | high | Repair orders against the stop log | Confirmed. Already noted in the plant's downtime report; the repair orders are right |
| R13 | The bun panner has among the most fault time, but the stop log ranks it sixth | 269 fault hours against 42 in the log | Not sized | plant | medium | Machine states against the stop log | Confirmed. The log leaves out short stops by design |
| R14 | Return and flour receipt records are wrong in both directions | 7,944 bags returned twice ($15,565, assumed); about 14,900 bags never keyed ($28,839, assumed) | Not sized | mixed | medium | Double and missing rows | Corrected. No credit or payment record exists to show an effect |
| R15 | Unsold returns are not a saving: no route or product is over-ordered | Cutting the last 1% of every order would lose about $118,000 a year (assumed) | Not sized | mixed | high | Return rates by route, product and month | Confirmed |
| R16 | The cost of quality statement leaves out bags not shipped, and nearly half of it is assumed staffing | $340,054 of $703,061 is staffing (all assumed) | Not sized | mixed | high | The cost of quality statement split by source | Confirmed |
| R17 | Customer scorecards rest on a split by store count, because no record says which customer got a bag | Moves a customer's bun sales by up to 13% | Not sized | plant | high | Best and worst case split of each cut | Corrected: the split was tested and looks reasonable |

## Overlaps removed

Adding every yearly row would give $9,426,253 (assumed). Counting each dollar once gives $3,080,377 (assumed).

| Overlap | What was done |
|---|---|
| Breakdowns, late services, the proofer, the lane shut-offs, small repairs, long stops and the depanner all measure the same short bags and lost dough | The total counts the loss itself (Y01 to Y04). Causes are shown but not counted |
| Most analyses valued the same short bags | All 1,494,800 bags are split once into Y01, Y02 and Y03. Their margin adds up to $2,506,048 a year (assumed) |
| Overweight bread dough was inside the dough loss | Moved to Y05 and taken out of Y04 |
| Three analyses found the lost sesame bun run | One row, Y02. Its overtime is Y08 |
| The bun line's idle overtime was inside all overtime | Moved to Y08 and taken out of Y07 |
| Three analyses proposed sharing cuts across routes | One row, Y31. Not counted, because it competes for the same short bags |
| Two analyses each found the air compressor trips, the seal heaters, the late services, the proofer and the wrong recipes | One row each: C02, C04, Y14, Y15 and C06 |
| Friday bakes and Saturday deliveries are the same bags | One row, Y33. K05 is its bread part |
| Three analyses covered late flour trucks | One row, R10 |
| Friday night oven time was in both the oven and the weekend findings | $330 (assumed) taken out of Y10 |
| $2.14M (assumed) of bun sales is on the late routes, and own-label buns are part of all buns | Sales at risk have no total row |

## Where findings disagreed

**Settled here**

- **Avoidable part of lost buns.** One checker confirmed $425,508 a year, using the first quarter as the yardstick. But orders were much lower then, and on days of similar size the first quarter lost about as much as the second. Compared only with quarters of similar volume, the figure is $131,912. That is close to the $148,225 another checker reached from customer fill, so the total uses $131,912. With the higher figure, and the matching bun figure for lost dough in Y04 ($100,523 avoidable rather than $77,400), the avoidable total would be about $1,080,000.
- **Seal heater temperature.** One finding gave it in °F. The signal is in °C.
- **Lowest flour stock on a late-truck day.** The checked figure is 12,080 lb on 21 October, not 16,763 lb. Stock was lower still on 29 May (9,030 lb), with no late truck.

**Not settled**

- **Air compressor trips (C02).** One checker accepts $54,700 as avoidable, because equally warm days had no trip. The other says nothing proves that 15 to 19 minutes of warning is enough.
- **Missed make-up runs (K04).** One analysis shows $21,000 a year as avoidable; another found no proven missed chance.
- **Small repairs (Y19).** On bread and buns, an hour of small repairs goes with more loss than an hour of breakdown. Nobody could show why.
- **Late services and the proofer (Y14, Y15).** Two checkers used different baselines. Together the avoidable part is $364,338 to $418,291. The lower figure is used.
- **Own-label products (S03).** Both checkers find them cut more. One says the smaller gaps on bread and 12-pack rolls could be chance; the other did not test for it.

## What came to nothing

**Claims the checkers withdrew**

- A $107,467 saving from better Fridays: the best quarter was chance.
- A $5,433 saving from clearing a hold at night: the plant has never done it.
- A $19,230 saving from remaking the last sesame run: the site's rules do not allow it once the allergen runs have begun.
- Buns cut harder before holidays: random days from the same season do as badly 11% of the time.

**Ideas that were tested and failed**

- **Customers:** routes that are cut often do not order less, or order more the next week. Returns are flat by route, product, weekday and month.
- **Lines:** there is no hidden speed loss. Late starts and product changes are not worth money on their own, and no better run order was proven. Planning more extra dough would recover only about 1% of short bags.
- **Shifts and products:** differences cannot be separated from the place in the day's run order.
- **Waste:** losses after the oven are small, about $8,500 in the period. Energy in pieces lost late is about $3,300.
- **Maintenance:** completed service orders match the machine counters. Longer band life, jam bursts and fouled filters gave no usable saving or warning.
- **Warnings:** no early sign was found for boiler lockouts or flame failures. Motor current gave none for the bun panner, divider and slicer or the bread moulder.
- **Energy:** air demand did not grow, warm-up gas is small, and the assumed prices have no demand charge.
- **Stock:** there is no cash to release, and late flour has not been shown to cut any order.
- **Food safety:** the mixers show no wrong recipe beyond the three already held. The film signal shows no run packed in the wrong film.
- **Not used:** Saturday overtime, pay, margin, late payment and purchase prices, because those figures are themselves assumed.

One row, Y03, is the remainder; a separate check worked it out again.

---

Built, and checked for overlaps, by scripts in the working repository, which also keeps the same rows as data.
