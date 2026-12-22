# Cookeville value map

Simulated plant. Data from 2026-01-05 to 2026-12-14. Written 2026-12-16.

## The answer

The problems we found touch about **$1.82M a year**, or 7.3% of Cookeville's $24.7M in assumed sales. It is not all waste: much of it is normal cost, such as overtime pay and power, that the problems sit inside.

About **$361,000** looks avoidable. Of that, about $231,000 comes from this year's furnace faults and the rush freight that probably followed them, so it repeats only if the faults do. The other $130,000 is steadier but weaker: it rests mostly on pay and times we assumed, and its largest part (Saturday assembly, $75,200) is likely, not proven.

Separately, about **$1.66M of cash** could be released once, nearly all from surplus bearings. Count the shelves first.

Three actions matter most: compare the furnace gas readings with the probe on every load, keep a small stock of the loose gears, and pause bearing purchases. The most serious risk has no dollar figure: most shafts are never tested for cracks.

## How to read the tables

- **Never add the five groups together.**
- **Counted** is the part of an amount that goes into the total, so each dollar appears once.
- **Tag:** `plant` is plant records, `assumed` is our own data, `mixed` is both. Plant dollars still use a machine rate of $77.75 an hour that we worked out from the plant's costs.
- Yearly amounts are scaled from 344 to 365 days. One-time events are as recorded: rush freight, the furnace episodes (Y01 to Y03) and the late assemblies (S06). Summer cooling already covers the full season.
- Every finding went through a second, separate check. Corrected values are used, and none is left unverified. Fresh checkers then recalculated every one of the 68 rows with their own scripts; each row's verdict is kept in the working repository.
- Scrapped furnace loads are priced by the parts that were in the furnace, not by the one part the quality decision names.

## 1. Yearly cost

| ID | Problem | Amount | Counted | Shown avoidable | Tag | Confidence | How it was found |
|---|---|---|---|---|---|---|---|
| Y01 | Gears scrapped because furnace loads came out too soft (37 loads, 5,555 gears). Mostly two one-time drifts, counted as recorded, not scaled to a year; only the 9 other soft loads are scaled. The avoidable part is the drifts less the normal 1% of loads lost. Alarm levels were chosen with hindsight. | $123,300 | $123,300 | $97,400 | `plant` | high | QA decisions matched to furnace gas readings, which drifted before most of the scrap |
| Y02 | Gears scrapped for wrong case depth (4 loads, 473 gears). The avoidable part is the 3 probe loads, less the normal 1% of the 112 loads run on the faulty probe. One-time probe fault, as recorded, not scaled. | $15,100 | $15,100 | $8,700 | `plant` | high | Same QA decisions; 3 of the 4 loads ran on the faulty furnace 1 oxygen probe |
| Y03 | Gears lost when the one furnace gas generator failed (2 loads, 450 gears). $13,000 at book value. Valued up to carburizing, where both loads were lost. Two one-time events, as recorded, not scaled. | $8,700 | $8,700 | - | `plant` | high | QA notes matched to generator signals |
| Y04 | Transmissions torn down after failing the noise test twice (1,855 units). Regrinding borderline gears would cost more than it saves. | $80,000 | $80,000 | - | `plant` | medium | Noise test results matched to build records |
| Y05 | Parts scrapped at first-piece checks (1,506 pieces). $41,600 at book value. | $28,100 | $28,100 | - | `plant` | high | Scrap tickets, valued at cost up to the step |
| Y06 | Cracked shafts scrapped (651 shafts). An extra check would cost more than it saves. The real case is customer risk (R01). | $10,600 | $10,600 | - | `plant` | high | Scrap tickets, crack-test counters and straightening records |
| Y07 | All other scrap, steady from month to month. No machine, shift, steel lot or tool stood out as a cause. Includes 416 pieces QA scrapped at review (totes and marked gears, $13,000). | $405,000 | $405,000 | - | `mixed` | medium | What is left of $670,800 real scrap cost after Y01 to Y06 |
| Y08 | Regrinding and second furnace passes. Machine time, not cash. The avoidable part is the repeat laser mark, wash and kit on the 113 of 282 regrind totes whose gear-analyser fail was recorded before their first mark: a hold on that fail would avoid them. | $36,800 | $36,800 | $2,600 | `plant` | medium | Repeat moves for the same tote, at the $77.75 machine rate |
| Y09 | Testing noise failures a second time (4,700 units). Machine time, not cash. | $8,100 | $8,100 | - | `plant` | medium | Second noise test for the same serial number |
| Y10 | Rush freight. Recorded amount, not scaled: mostly one autumn event. The avoidable part is the freight on the two gears whose soft loads QA scrapped on 2026-09-07 (CDG-1005, CDG-1103), from the next day, less their own earlier run rate; it needs the same furnace fix as Y01, whose alarm level was chosen with hindsight. About $12,600 a year is the repeatable part. The records disagree on load L26246-1-01: its scrap decision names CDG-1101, but its load sheet lists 212 CDG-1103 and 24 CDG-1101; the load sheet is used. | $152,357 | $152,357 | $124,530 | `plant` | high | 60 freight bookings matched to late orders; daily stock rebuilt for each gear |
| Y11 | Overtime Saturdays (20 days), without the shaft crew. The avoidable part is the assembly crew, if weekdays can absorb the work: likely, not proven. | $393,400 | $393,400 | $75,200 | `mixed` | low | Saturday machine work compared with weekdays; pay from our assumed staffing |
| Y12 | Furnace burner tubes replaced 57 times. The count is plant fact; the dollars are a share of an assumed parts budget. | $216,300 | $216,300 | - | `mixed` | medium | Repair orders with double entries removed |
| Y13 | Ten large breakdowns that gave early signs. Repairs would still be needed. More than half of the same alarms had no failure after them. | $26,300 | $26,300 | - | `mixed` | high | Temperature, vibration, noise and current before each repair |
| Y14 | Five machines adjusted repeatedly while a part was failing. Only the lost hours are counted here; the repairs are in Y13. The avoidable part is the lost time that is not the repair itself: operator trips and adjustments, and 10.5 hours waiting for maintenance, which a planned repair would not have. | $20,800 | $7,300 | $1,800 | `mixed` | medium | Repair orders compared with the reading before and after |
| Y15 | Repairs that followed postponed service (12 repairs). The furnace fan ($4,100) is counted in Y13. The avoidable part is the repairs above the rate the same faults show after services done on time. | $6,100 | $2,000 | $1,100 | `mixed` | medium | Postponed services matched to the fault they should prevent |
| Y16 | Power and gas used while the plant is closed. The whole bill for those hours; some of it is needed. | $85,100 | $85,100 | - | `mixed` | high | Meter readings on Sundays, idle Saturdays and closed days |
| Y17 | Summer air conditioning. About $2,400 falls in closed hours, in Y16 (our estimate). | $31,100 | $28,700 | - | `mixed` | medium | Meter use above the cool-weather level |
| Y18 | Steady compressed air flow, even with nothing running. Upper limit; some may be real use. $6,300 is in Y16. | $21,900 | $15,600 | - | `mixed` | medium | Air flow in closed hours, carried into working hours |
| Y19 | Chiller that cools 148 F quench oil. $3,500 is in Y16. | $14,200 | $10,700 | - | `mixed` | medium | Chiller load by hour |
| Y20 | Mist collectors running beside stopped machines. Needs controls and a safety check; neither is costed. This is the upper figure: counting only idle stretches of 30 minutes or more, where switching off is surely practical, gives $9,800. | $14,000 | $14,000 | $14,000 | `mixed` | medium | Collector fan on while every machine it serves is idle, by minute, in stretches of 10 minutes or more |
| Y21 | Gas burned in empty furnaces in working hours. | $2,600 | $2,600 | - | `mixed` | medium | Furnace step number and gas meters |
| Y22 | Typing records by hand (1.18 million rows). The avoidable part is the fault log, which machines already record. Paid time, not cash. $7,200 is rows typed on the overtime Saturdays, in Y11. | $128,000 | $121,000 | $19,000 | `assumed` | low | Row counts x our assumed 10 seconds each |
| Y23 | Clearing quality holds (10,166 holds). Upper figure. The avoidable part is the five shaft checks that always end in release. Paid time, not cash. | $57,900 | $57,900 | $16,600 | `assumed` | low | Hold records x our assumed 5 minutes each |
| Y24 | Less: pay, power and repairs already inside the machine rate. Our estimate. | -$32,800 | -$32,800 | - | `mixed` | medium | These counted rows are 7.7% of all conversion cost, so the same share comes off $423,000 of machine time |
|  | **Total** |  | **$1,816,157** | **$360,930** |  |  |  |

- $40,000 of the avoidable total is only paid time or machine time (Y08, Y14, Y22, Y23). More than half of the furnace saving is also machine time. Time becomes cash only if hours are used or cut.
- The cost of the fixes is not deducted.

### Shown for reference, not counted

These are real findings, but their dollars are already above, or they are not a cost.

| ID | Finding | Amount | Avoidable, also in the rows above | Where it sits | Tag | Confidence | How it was found |
|---|---|---|---|---|---|---|---|
| M01 | Full cost of quality | $1,600,000 | - | Contains most of Y01 to Y09, plus M02. Includes $67,000 of returns that we assumed. | `mixed` | medium | Scrap, testing, repeat work, assumed returns and quality freight |
| M02 | Testing and inspection time | $827,000 | - | Normal running cost, not a loss. It includes the time in Y09. | `plant` | medium | Test hours at the machine rate |
| M03 | Scrap booked above its real cost | $246,100 | - | A correction, not a cost. The books charge full finished cost: $917,000 at book against the $670,800 of Y01 to Y07. Part of the gap is 1,856 good gears and shafts taken out at teardown and fitted again (about $46,800 a year at book): the books charge them as scrap with the whole unit. | `mixed` | medium | Book value less material and work done up to the loss |
| M04 | Scrap never booked, because 10 jobs never closed | $56,300 | - | In Y01 and Y02. At book value, as recorded: one-time furnace losses. | `plant` | high | Jobs with no cost record |
| M05 | Two furnace episodes (28 loads) | $147,200 | $48,900 | In Y01 and Y02. At book value, as recorded. Avoidable: the 13 first-episode loads, at real cost, that ran after an alarm on the furnaces' own dew point, set from normal running (first fired 2026-03-25), less the normal 1% of loads lost. That alarm did not fire in the second episode. The warning before September was a different reading, the gas generator's dew point, which this row does not use. | `plant` | high | QA decisions by date |
| M06 | Faulty oxygen probe on furnace 1 (14 loads) | $73,300 | $51,100 | In Y01 and Y02. At book value, as recorded. Avoidable at real cost after the same alarm on the furnaces' own dew point, less the normal 1% of loads lost. | `plant` | high | Gas sample per load against the probe reading |
| M07 | Furnaces kept running after QA confirmed soft loads | $88,700 | $63,100 | In Y01 and Y02. At book value, as recorded: 16 soft loads started after QA's second soft-load scrap on the same furnace within 7 days (2026-04-27, 2026-09-02). Counting from the first soft-load scrap gives $115,000. A later alarm than the one used in Y01. | `plant` | high | Load start times against QA decisions |
| M08 | Work added after a fault began | $49,300 | - | Mostly in Y01 to Y07. The starting step is inferred. | `plant` | medium | Cost of the steps between fault and discovery |
| M09 | Night-shift gear grinding slipped for 21 nights | $5,100 | - | In Y04. Cause not found. | `plant` | high | Tooth form by shift matched to noise failures |
| M10 | Scrap from worn induction coils | $2,200 | - | In Y07. At real cost up to induction hardening ($3,300 at book). Changing coils sooner only breaks even. | `mixed` | medium | Scrap by coil age |
| M11 | Setups from splitting jobs over many machines | $19,200 | - | In Y05. An upper limit at book value. | `plant` | low | First-piece scrap by number of machines used |
| M12 | Saturdays used to replace scrapped furnace loads | $98,900 | - | In Y11. An upper limit: 5.0 Saturdays at Y11's pay, without the shaft crew. | `mixed` | low | Scrapped gears divided by gears finished per Saturday |
| M13 | Rush freight on three loose gears | $145,032 | - | In Y10. 95% of rush freight. 324 spare gears (about $8,900) would have covered it, but only hindsight gives that size. | `plant` | high | Freight by part |
| M14 | Rush bookings beyond one per truck that cleared the goods | $64,055 | - | In Y10. No rush trip is on record. Check the carrier bills before claiming a saving. The most cautious rule (keep the dearest booking per truck); other matching rules give $67,600 to $101,000. | `plant` | medium | 60 bookings matched to 29 regular trucks |
| M15 | Rush freight in the week one customer ordered 38% above forecast | $5,057 | - | In Y10. One of the two bookings ($2,317) gives QA holding stock as its reason, so the part caused by demand is $2,740 to $5,057. | `plant` | medium | Orders against forecast |
| M16 | Chiller 1 running almost empty when closed | $3,300 | - | In Y16. | `mixed` | medium | Load and power in closed hours |
| M17 | Longer life for gear-cutting tools | $8,000 | - | A possible gain, not a cost. A ceiling. One gear failed more noise tests. | `mixed` | low | Six-week trial at a longer rated life |
| M18 | Interest on surplus bearings | $111,000 | - | Follows from C01. Not counted, because the rate is ours. 7.25% is the prime rate the ledger charges from 2026-12-10; the budget's 6.75% would give about $103,000. A full year on the whole surplus overstates it if the stock runs down over about five months. | `assumed` | low | Our assumed 7.25% rate x the surplus |

## 2. Cash once

One-time cash, not yearly profit.

| ID | Gain | Amount | Can be released | Tag | Confidence | How it was found |
|---|---|---|---|---|---|---|
| C01 | Surplus bearings and snap rings. Needs about five months without buying. A physical count must come first. About $1.05M of it is stock above 13 weeks of forecast need, which a standard excess-stock count already flags. | $1,527,896 | $1,527,896 | `mixed` | medium | Receipts less use, for all 8 items; purchases ran about 1.5 times use |
| C02 | Steel left over at the end of each heat. No older heat was drawn again once a newer one was in use (0 of 3,445 issues). The releasable part is the bar ends at least as large as the smallest real job. Needs small jobs and extra setups, not costed. Under $108,000 if our assumed bar loss is real. | $220,043 | $132,652 | `mixed` | medium | Receipts less issues, by heat, once a newer heat of the same item is in use: 86 tonnes of bar and 4,515 forgings |
| C03 | More shafts than assembly uses (two shaft types). Opening stock is unknown. | $20,122 | - | `plant` | low | Stock growth since the end of January |
|  | **Total** | **$1,768,061** | **$1,660,548** |  |  |  |

## 3. Sales at risk

Exposure, not loss. There is no total because the rows overlap: S01 contains all of S06 and much of S05. All dollars use assumed prices. No avoidable part was shown for any row.

| ID | Exposure | Yearly sales involved | Tag | Confidence | How it was found |
|---|---|---|---|---|---|
| S01 | Three assemblies, each bought by one customer, are 81% of sales. No sign that any customer is leaving. | $20,130,000 | `mixed` | high | Shipments x assumed price |
| S02 | One forge supplies every gear blank, with about 3 days of stock. Ten more days of blanks would cost about $137,000, once, counting the 239 days forgings are drawn (about $126,000 over all 259 production days). | About $94,000 per shipping day; 96% of sales | `mixed` | medium | Daily forging stock and supplier records |
| S03 | Customer DAT raised 13 of the 26 loose-gear complaints. The gap between customers could be chance (about 16%, testing all four customers). A test of DAT against the rest gives 3% to 5%, but DAT was picked after looking, so the four-customer test is the fair one. | $967,300 | `mixed` | low | Complaints traced to customer by part |
| S04 | Three loose gears caused 61 of the 71 late order lines. These gears' own sales. Customers KMT and VDS fell to 83% to 90% of lines on time in September and October. | $696,300 | `mixed` | high | Orders matched to shipments, oldest first |
| S05 | Gears used although their only hardness check was below the limit (2,242). 1,800 are in transmissions. No complaint so far. Most misses were small, and QA marked most of the loads as in specification. | $162,000 | `mixed` | high | Hardness readings (surface and core) matched to build records |
| S06 | Assemblies shipped late (969 units). Late, not lost. Three one-time episodes, as recorded, not scaled to a year. | $69,900 | `mixed` | high | Orders matched to shipments |

## 4. Capacity

Room or time, not cash. There is no total because the rows overlap. No avoidable part was shown for any row.

| ID | Room or lost time | Size | Tag | Confidence | How it was found |
|---|---|---|---|---|---|
| K01 | Room for about 5.4% more gears. No unmet orders exist, so this is worth nothing today. | About $740,000 a year after material, tools and energy, only if new orders come | `mixed` | medium | Best full month (March) against the average |
| K02 | Furnaces hot with no load in working hours. The gas is in Y21. Related to K01. | About 1,060 furnace hours | `plant` | medium | Furnace step number |
| K03 | Four small faults that return every 10 to 13 hours. Crack-test lamp, two washer filters and one gauge. Paid time, not cash, at the operator rate paid after the April raise. | $19,500 of paid time (528 hours) | `mixed` | medium | Typed stops and machine readings |
| K04 | Short machine faults of an hour or less. Who cleared each one is not recorded. May contain K03. | 21,793 machine hours | `plant` | low | Cleaned fault log, 172,017 stops |
| K05 | Holds where nothing was scrapped. 267 hold events (holds placed at one station in the same minute), 5,272 holds, none with a scrap ticket or scrap decision. Y23's 5 minutes a hold at Y23's rate; the same time as part of Y23. | $30,000 of paid time | `assumed` | low | Holds matched to scrap tickets and scrap decisions |

## 5. Risks not sized

The data supports no honest dollar figure for these, and no avoidable part was shown.

| ID | Risk | What we know | Tag | Confidence | How it was found |
|---|---|---|---|---|---|
| R01 | About 87% of shafts are never crack tested | 669 totes were held for a crack, and no hold led to more scrap. A straight projection gives about 4,400 cracked shafts (95% range 4,100 to 4,800), but customers reported 4 or 5, so it is probably far too high. One tester looks able to check them all. | `plant` | high | Crack-tester counters: 39,266 of about 301,600 checked, 662 cracks |
| R02 | A hold does not stop the parts | About 2,450 of 2,922 held totes kept moving. On gears held one by one, 578 were fitted into transmissions while their hold was open and are still in them; 749 more had been fitted before the hold was placed, which only faster measuring would catch. | `plant` | high | Hold times against tote moves and build records |
| R03 | The three loose gears are close to running out again | Safety stock for all 12 loose gears would hold $40,000 to $54,000. That range is modelled (a replay of the plant's orders, and buffer sizes we chose); 1.5 days of orders, sized on demand alone, would be about $15,000. | `plant` | medium | Stock on 14 December: 3 to 5 days of orders |
| R04 | Hard turning lathe HTL-601 is warming up now | Both earlier cases ended in a ballscrew repair of 13 to 15 hours. Bring its service forward. | `plant` | medium | X-axis drive at about 38 C; its twin is at 30 C (December medians) |
| R05 | The same type of gear complaint keeps returning | The cost of complaints is not recorded. No note says the fix was checked, and no action covers late delivery. | `plant` | high | 26 of 31 complaints; 24 came after the first was closed |
| R06 | Some fixes are signed off before data can prove them | 3 grinding and 4 supplier actions cite data that did not exist yet. | `plant` | high | Dates and notes on 54 corrective actions |
| R07 | About 250 to 270 holds have no decision and no scrap record | About 2,000 to 2,300 pieces. Another 510 or so lack only a release note; 781 holds in all have no decision. | `plant` | high | Holds matched to decisions and scrap tickets |
| R08 | A recall would be wide | 29 of 100 decided held loads list too few gears (one or two whole totes each), and shipments carry no job or serial number. | `plant` | medium | Furnace load sheets and shipment records |
| R09 | Gauges found wrong, with no recheck on record | The bore gauge was out three times in a row, but other measurements show no sign of bad bores. | `plant` | medium | 36 calibration records |
| R10 | Part costs leave out setup | Setup adds about 6% to 7% to high-volume parts and up to about 10% to one shaft. Prices based on these costs favour small parts. | `plant` | medium | Machine hours less run time, by part |
| R11 | No recorded limit on sudden order jumps | One customer ordered 38% above forecast in one week; no other week passed about 7%. | `plant` | medium | Orders against forecast |
| R12 | Two small docks each get their own daily truck | 478 of 1,434 trips carry 3.6% of sales. Normal freight cost and who pays are not recorded. | `mixed` | medium | Shipments by dock |

## Overlaps removed

| Where | What was done |
|---|---|
| Scrap (Y01 to Y07) | Five topics sized the same scrapped gears, some at book value and some at real cost. Every scrap row now uses real cost, and the seven rows add to $670,800. |
| Furnace loads (Y01, Y02) | The probe, gas drift, stop rule, unbooked jobs and September failure are the same loads. Each load is counted once, split by what QA rejected it for. |
| Rush freight (Y10) | Six topics claimed parts of this money, from $5,057 up. Only the $152,357 on record is counted. |
| Freight and furnace | Two lost furnace loads started most of the rush freight. Fixing the furnace or keeping spare gears would avoid the same freight, so it is counted once. |
| Saturdays (Y11) | Replacing scrapped loads and covering breaks at the grinders are both inside the same Saturday pay. |
| Breakdowns (Y13 to Y15) | Five failing machines and one furnace fan appeared twice. Their repairs are counted only in Y13. |
| Energy (Y16 to Y19) | The closed-hours share of cooling, air and chillers is counted only in Y16. |
| Noise tests (Y04, Y09) | Teardowns are scrap. Repeat tests are separate machine time. |
| Machine rate (Y24) | The $77.75 hourly rate already includes pay, power and repairs, so an estimated share is taken off. |
| Bearings (C01) | Two topics found the same stock, with $1.53M and $1.52M to release; $1.53M is used. The interest on it is not added. |
| Crack testing (R01) | Four topics found the same risk. It is listed once. |

Three small overlaps remain. Fixing the furnaces would also save a little Saturday pay. The avoidable rows share an estimated $1,000 or less through the machine rate. A little hold-clearing time may fall on overtime Saturdays.

## What could not be settled

| Question | Detail |
|---|---|
| Was a shaft crew called in on Saturdays? | One check accepted $73,900 as avoidable pay. Another rejected it, because only our assumed staffing says the crew was there. It is left out. If the crew did attend, add about $74,000 to both totals. |
| How much rush freight was avoidable? (settled) | The checks gave several figures, among them $107,223, depending on the gears covered and when extra stock arrives. $107,223 is exactly the two gears' bookings from 17 September, a date nothing in the records picks. The map uses a rule the records support: the freight on the two gears whose soft loads QA scrapped on 2026-09-07, from the next day, less those gears' own earlier run rate, $124,530. Each lost load was larger than its gear's deepest backlog afterwards. It is avoidable only with the furnace fix of Y01, whose alarm level was chosen with hindsight, or a spare stock that only hindsight could size (M13); it is a one-time event. |
| Should one-time events be scaled to a full year? (settled) | No. The method says one-off events are not annualised, and that rule decides, not a vote of the checks. The two furnace drifts, the probe loads and the generator failures (Y01 to Y03) and the three late-assembly episodes (S06) are counted as recorded; only steady scrap is scaled by 365/344. |
| Do the furnaces limit output? (settled) | Yes: our confirmed findings, kept in the working repository, find carburizing the bottleneck. Between them the furnaces stood empty for 987 production-day hours, and in 98% of them a full load of totes was waiting; 28% of the empty time fell on Mondays. Supervisors wrote "waiting on totes" 191 times on the furnaces, 656 hours in all. In 108 of those stops no single recipe had a load's worth (9 totes) waiting. So the furnaces did not wait for want of work: a queue stood, but a load takes one recipe and the queue often held no full load of any one. How much more a different load rule or more fixtures would make is not known; only a trial would show it. |

## What came to nothing

- A shaft crew paid $74,000 to stand idle on Saturdays: rejected. The crew exists only in our assumed staffing, so the staffing data should be corrected.
- Running the gear grinders through breaks to replace Saturdays: not shown. It would add about 7% to grinder time; the furnaces would need about 8% more.
- Large Friday job releases: true, but no cost was found. The longer job time is only the weekend.
- Blaming one machine, shift, steel lot or forging lot for scrap: most differences were no bigger than chance.
- Changing grinding wheels or induction coils sooner: costs as much as it saves, or more.
- More inspection to catch gear faults earlier: most scrap is caught where it is made.
- Half-empty furnace loads and a growing furnace queue: both came from missing or mistyped records.
- Cash tied up in unfinished work: only about $57,000 to $80,000 in total.
- Lost customers or refused orders: none on record.
- Late payers, supplier delivery dates and purchase prices: these come from our assumed data, so they prove nothing about the plant.
- Compressed air getting worse, chillers wearing out and gas leaks: no sign of any. Voltage dips did not raise machine faults.
- Grinding burn, coolant strength and press force as warnings: no link to bad parts.
- Orders booked twice for rush freight: not supported. Each booking can be tied to a real late line.

Every topic produced at least one result. A machine-readable copy of the same rows, from the same script, which also checks the totals, stays in the working repository.
