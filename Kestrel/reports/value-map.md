# Kestrel Greenville: value map

Data: 5 January to 15 December 2026 (345 days). Sources: separate analyses of the plant's records, one per subject (cost of quality, capacity, maintenance, energy, stock, customers and others), each then rechecked independently. A machine-readable copy, with totals checked by a separate script, stays in the working repository. Every analysis produced results, and every result was rechecked.

## The answer

The plant's own cash losses are small. Counted once, the recurring yearly cost found is about **$191k a year**. The plant's own best performance shows about **$26k a year** of it can be avoided, most of that being gel scrapped when batches were started for a coater or room that could not take them. The real money is in output. Since late June every lot has made about 6% fewer patches because of a heavier coat, which puts about **$0.8M a year** of sales (less materials) at risk. Line breakdowns keep lots coated about 1.1 a week below the plant's own best 8 weeks since mid-July (18.9 a week; its best 8 weeks of the year, early on, were 33.5), which is another **$0.70M a year** at risk. Both are fully shown to be avoidable by the plant's own record. Separately, customers have cut their order sizes. About **$4.7M a year of order value** may not come back once capacity returns. That is a conditional, low-confidence figure, not margin. The once-off amounts are **$142k of bought-material cash** that could be released ($79k of it proven) and **$102k of standard material** in the cases packed from 2026's rejected lots, an episode that has not recurred since 18 September.

The five groups below are never added together. Most sales-at-risk rows sit inside the $4.0M of orders customers cancelled from 6 April to 15 December, so that group has no total.

Tags: **plant** = plant records only; **assumed** = our supplement data; **mixed** = plant volumes valued at assumed prices or tariffs. All prices, tariffs and sales values are assumed.

## 1. Yearly cost

| Id | Problem | Greenville amount ($/yr) | Part shown avoidable ($/yr) | Tag | Confidence | Second check | How it was found |
|---|---|---:|---:|---|---|---|---|
| V-01 | Steady laminate loss at the cutter and in packing (about 950 patches a lot) | 128,658 | - | plant | medium | confirmed | Laminate cost of web not cut and cut patches not packed. The April-June one-off ($8.7k) is removed. It is the same in the best weeks, so none is shown avoidable |
| V-02 | Gel batches scrapped at the 72 h hold limit and gel expired in the mixers | 35,700 | 24,300 | plant | medium | corrected / confirmed (5 analyses) | 13 scrapped lots plus 536 kg of expired gel, at standard cost (paid prices are about 3% lower). The avoidable part is the 10 batches started after a pump repair had opened or into a full room B on a Thursday afternoon |
| V-03 | Off-shift electricity for the rooms, water loop and pressure fans (the remainder of the base load) | 17,673 | - | mixed | high | confirmed | Main meter off shift at the assumed tariff, less V-04 to V-06 |
| V-04 | Air compressor runs off shift for 38 scfm of leaks; two idle on shift | 5,972 | 303 | mixed | medium | confirmed | Compressor kW at the assumed tariff. Only the on-shift sequencing is shown avoidable |
| V-05 | Empty kettle held at 80 C off shift since 7 July | 1,073 | 1,073 | mixed | medium | confirmed | Blending meter at the assumed tariff, before against after. The plant let it cool in the first half |
| V-06 | Chiller runs on winter nights while the boiler heats | 941 | - | mixed | low | confirmed | Chiller kW at the assumed tariff. The plant never ran without it |
| V-07 | Interest on lots held for waits that are not test time | 560 | - | mixed | high | corrected ($1,020 to $560) | 303 extra cases at material cost x assumed 6.75% |
| | **Total, counted once** | **190,577** | **25,676** | | | | |

## 2. Cash once

| Id | Problem | Greenville amount ($, once) | Part shown avoidable | Tag | Confidence | Second check | How it was found |
|---|---|---:|---:|---|---|---|---|
| V-08 | Bought materials held above lead-time need, mostly lidocaine HCl (a standing floor of 400-500 kg) | 142,000 | 79,000 | mixed | medium | corrected (cause) | Average Q4 stock less use x (3.5 days + lead time), at assumed paid prices. The proven part comes from each item's leanest month with no shortage. Carrying it costs about $9.6k a year (not added) |
| V-09 | Material in the 28 rejected lots (May-September episode) | 101,800 | 86,000 in the episode; 0 going forward | plant | medium | confirmed / corrected | Cases packed from the rejected lots x each item's standard material cost, which with V-16's margin makes up the lots' sales value. All material issued to them, at standard cost, was $108,278; the difference was issued beyond the packed cases. Avoidable means above the best-eight-weeks reject rate. None rejected since 18 Sep |

## 3. Sales at risk

Valued at assumed prices less materials unless the row says otherwise. These are at risk, not shown lost. Rows marked one-off or recorded are not annualised.

| Id | Problem | Greenville amount | Part shown avoidable | Tag | Confidence | Second check | How it was found |
|---|---|---:|---:|---|---|---|---|
| V-10 | Heavy coat since the 22 June restart: about 1,600 fewer patches a lot on a lot-limited line | $800k/yr run rate ($340k recorded 13 Jul to 15 Dec) | $800k/yr | mixed | medium | confirmed / corrected (4 analyses) | Metres short of standard in the coating records since 13 July (cutter-limited weeks dropped), 70 patches a metre, x 0.985 packing yield x $0.565 a patch. The plant hit standard on all 726 lots before |
| V-11 | Lots coated about 1.1 a week below the plant's own best 8 weeks since mid-July (mostly breakdown weeks) | $697k/yr | $697k/yr | mixed | medium | confirmed | (18.875 - 17.737) = 1.138 lots a week x 24,508 good patches a lot x 52.14 weeks x $0.479 a patch = $696,758. 18.875 is the best 8 weeks since mid-July (lots coated, from the status history); 17.737 the average, 3 August to 13 December; the year's best 8 weeks, early on, were 33.5 |
| V-12 | Kettle heater-element burnouts | $257k recorded (27 Jul-7 Dec) | - | mixed | medium | corrected | 21.3 lots short against clean weeks (21.0 lots coated, counted from the status history) x $12,087 a lot. The current warned before 6 of 7 burnouts |
| V-13 | Mixer 2 bearing failure, 14 Sep | $202k one-off | $199k | mixed | medium | confirmed | 16.7 lots. The October repair of the same warning took 2.7 h, not 154 h |
| V-14 | Coater gel-pump seizures after weekly strip-downs were put off | $159k recorded | $159k | mixed | medium | corrected | 13.2 lots. No seizures January to mid-May while strip-downs were done, so the plant's own record shows it avoidable if the put-off strip-downs are the cause. That is likely, not proven: a change in the gel is not ruled out |
| V-15 | Room B air-unit repairs, Oct and Nov | $59k recorded | - | mixed | low | corrected | 4.9 lots, weak attribution |
| V-16 | Rejected lots used the limiting step while customers cancelled | $378k one-off (margin) | $342k in the episode; 0 going forward | mixed | medium | corrected (4 analyses) | 27 lots on the cutter or room B, sales less replacement material |
| V-17 | June cutter die cracks while the cutter was the limit | $97k one-off | - | mixed | low | corrected ($200k to $97k) | Coating lost while room A was full. Uncut lots were delayed, not lost |
| V-18 | April-June checkweigher excess rejects after the cutter | $41.5k one-off | - | mixed | medium | corrected | Patches above the plant's own 1.42% rate. Back to normal since July |
| V-19 | November polyacrylate late delivery stopped dispensing | $26.5k one-off (sales) | $26.5k | mixed | medium | corrected (2 analyses) | Shortage-only share, about 1.7 lots, at the assumed selling price ($0.637 a patch). V-12 to V-15 value a lot at that price less materials ($12,087), so a V-19 lot counts for more. One more week of stock (about $2.6k-2.9k) would have covered it |
| V-20 | Summer voltage sags stopped the bottleneck cutter in June | $5.8k one-off | - | mixed | medium | confirmed | 57 cutter minutes |
| V-21 | Methyl salicylate cancelled more often than lidocaine | $241k/yr (sales) | - | mixed | medium | corrected ($768k to $241k) | Excess over the lidocaine cancellation rate |
| V-22 | Past-due cases at the cut-off with no lot to cover them | $41k one-off (sales) | - | mixed | medium | corrected ($77k to $41k) | Open lines against lots on hold and cancel days |
| V-23 | Customers cut order sizes about 39%; demand that may not return | $4.65M/yr order value (conditional) | - | mixed | low | corrected (2 analyses) | H1 release rate ($23.9M a year) less Sep-Nov intake ($19.2M a year). This is an association across 7 customers, not proven cause, and which rate to compare with is not settled, so confidence is low |

V-12 to V-15 total $678k recorded over about 19 weeks. A week's lots short of the clean weeks are shared between them by planned repair hours; the planned hours the dispensing booth was short of material are placed in the weeks its signal shows them (35.8 in the week of 9 November, 5.9 in the next). V-11 is the proven-avoidable yardstick for the same lots, so the two are not added.

## 4. Capacity

| Id | Problem or gain | Greenville amount | Part shown avoidable | Tag | Confidence | Second check | How it was found |
|---|---|---|---|---|---|---|---|
| V-24 | Cutter in reduced-crew mode 31% of planned time; second-shift packaging one short on 65% of shifts | About 2.0M patches (72 lots) a year of cutter capacity, 25% slower | - | plant | high | confirmed / corrected | Machine mode against the roster. It costs no output while the cutter is starved |
| V-25 | Crew hours not turned into output since August | About 12,500 h a year (1.3M more patches a month possible) | - | plant | medium | corrected ($410k removed) | Patches per crew hour against the plant's own January-March rate |
| V-26 | Mixer 102 loses its third batch on most days | About 2.5 batches a week once room B is eased | - | plant | medium | confirmed | Third-batch rate on clean days: 82% on MIX-101, 18% on MIX-102 |
| V-27 | Hand keying | About 440 crew hours a year (assumed 1 min an entry) | - | mixed | medium | corrected ($14.3k removed) | 24,752 keyed rows; 5.7% keyed and then repaired |

## 5. Risks not sized

| Id | Risk | Tag | Confidence | Second check | How it was found |
|---|---|---|---|---|---|
| V-28 | Order-level on-time-in-full near zero for every customer since May | mixed | high | confirmed | Order OTIF by due month. The 80% watch line is assumed |
| V-29 | Short-notice orders almost never on time; own brand orders at shortest notice | plant | high | confirmed | On-time by order lead |
| V-30 | Finished stock too thin to release cash; shortest cover is KR-MSM-05 | mixed | medium | corrected | Rebuilt balance from an assumed opening stock |
| V-31 | Polyacrylate held at about one week of cover on a 7-day lead | mixed | high | confirmed | Cover at receipt |
| V-32 | Kettle at 5 of 8 elements at the cut-off; burnouts rose after the empty kettle was held hot | mixed | low | corrected | Heater current and work orders. Timing only |
| V-33 | Cutter torque above 110% since 25 Nov, the pattern before each die crack | plant | medium | confirmed | Torque episodes: 5 of 5, no false alarm |
| V-34 | Room B humidity rises with rack fill; all peel and water failures cured above 62% RH. It matters if the racks go back to 160 | plant | medium | corrected | Per-lot RH during cure |
| V-35 | In-process checks missing from lot records, about a third of lots a month | plant | high | confirmed / corrected | Required checks with no row in the lot record, by lot and month. A record gap only |
| V-36 | First release samples missing results since September | plant | high | corrected / confirmed | qc_samples against qc_results |
| V-37 | Plates are read Monday to Wednesday only; Friday-afternoon and early-week samples wait longer | mixed | medium | corrected (money removed) | Result times. A Saturday read would cost about $14k a year (assumed) |
| V-38 | Cost of quality is a minimum: appraisal is assumed, external failure not recorded | mixed | high | confirmed | No complaint, return or deviation tables |
| V-39 | Ten planned maintenance orders left open for months | plant | medium | confirmed | No link specific to the open status |
| V-40 | 522 packaging alarm stops never reached the fault log | plant | high | corrected | Alarm signals against the fault log. The machine ranking is unchanged |

## Overlaps removed

- **Internal-failure cash** ($324.6k recorded, confirmed) is an umbrella, split up so that nothing is counted twice. Floor laminate is V-01, gel scrap is V-02 and rejected-lot material is V-09 (a one-off episode). The short-web gel is dropped: it is the heavy-coat event in V-10 seen as material. Each batch is a fixed 400 kg, so no extra gel was bought.
- **Heavy coat** shows up in four analyses (cost of quality, capacity, early warning, records). It is counted once, in V-10. The gel views ($55.7k of extra gel at material cost, $58.7k, and $114k a year) are not added.
- **Rejected lots** show up in six findings. V-16 holds the margin and V-09 the lots' own material. Together they equal the gross sales value of the lots, once.
- **Scrapped gel** shows up in eight findings. It is counted once, in V-02. The gel inside the pump and bearing findings was moved there.
- **Breakdowns** were sized two ways: by the shortfall against clean weeks, and by the line model. The shortfall figures are used (V-12 to V-15). The line-model figures ($294k, $183k, $162k) are dropped. V-11 is the avoidable yardstick for the same lots.
- **November PAA-NA stop**: two analyses are merged into V-19, and the kettle's share of that week is in V-12.
- **Order cut**: two analyses are merged into V-23. It overlaps the value of the capacity lost at the plant's limiting steps.
- **Energy base load**: its off-shift parts are carved out into V-04 to V-06.
- **Merged rows**: cutter reduced crew (V-24, two analyses), missing checks (V-35, two analyses), release samples (V-36, three analyses).
- **Cancelled orders**: every sales-at-risk row except V-23 sits inside the $4.0M of orders cancelled from 6 April to 15 December and inside the capacity lost at the plant's limiting steps.

## What came to nothing

- **Rejected:** stock does not go first to the customer that cancels soonest. Allocation follows order date or due date.
- **Removed after checking:** the sales links behind the Friday-sample and weekend-plate delays ($81k and $281k). Released stock was on hand at almost every matched cancellation and late shipment.
- **No cash at the point of loss:** idle crew hours ($410k), keying time ($14.3k) and extra laboratory work ($7.3k). The pay is fixed.
- **Not shown:** that bringing the coat weight back would avoid the assay rejections, which stopped while the coat stayed heavy. The 8-day humidity warning was not reproduced either.
- **No difference** by shift, mixer or brand. There are no supplier quality or delivery problems apart from one late order, no shelf-life exposure, and no finished or packaging overstock.
- **No proven lever** in coater speed or setups, kettle phase supply, formula changes or rolls per lot.
- **Energy is small:** about $62k of electricity and $2.4k of gas a year in total.
- **No record faults that change a decision:** pass flags, material issues and lot codes all check out.
- **December scorecards are not final:** December lines are still inside their cancel limits.

## Conflicts

- **V-10 heavy coat.** The analyses gave $391k (sales, scaled by 365/345), $396k (recorded since 22 June) and $800k a year (run rate at margin). The run rate is used because the condition held every week. The recorded $340k, to 15 December, is shown beside it.
- **V-23 order cut.** $4.65M (against the H1 release rate) or $6.5M (against the January-March rate). The smaller figure is used. **Not settled:** which rate is the right measure of returning capacity.
- **V-02 avoidable scrap.** 4 batches ($11.5k) or 10 batches ($24.3k). Ten is used, because the plant's other starts into a full room were coated in time.
- **V-19 PAA-NA.** 1.7 lots ($26.5k) or 2 lots ($31k). The smaller is used.
- **V-16 and V-09 avoidable part.** It is shown for the past episode only. One recheck set it to nothing because the episode has ended. **Not settled:** the cause of either rejection cluster.
- **Week of 21 September.** About 1.4 lots could belong to the kettle (V-12) rather than the mixer (V-13). This is a judgement and does not change the total.
