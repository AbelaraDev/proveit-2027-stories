# Suggested roadmap: Cookeville pilot discovery workshop

> Simulated workshop and company. What people said was invented from the plant's records.

Prepared for Orrendale Industries: the operations chief and the Cookeville plant manager.

**Bottom line.** First, the plant manager decides who watches readings, and planning settles why one gear had 4 short lines from the end of July to 1 September, before the furnace loads scrapped in early September, and 8 more to 13 November. Alongside those, the plant makes the changes that need no decision. They are generator repairs and corrective actions closed only after a reading shows the fix worked; the hold list reaching the pack station whenever a hold is placed; a written rule for a second hardness reading before any release, with the decision staying with quality; a written date for the lathe 601 decision; next-day entry of shift sheets and a new furnace stop reason; and counting the pilot's new measures. The shift check of the gas generator's dew point starts once its owner is named. Next come the agreed warning list with owners, shared recipe and shortage information, and a fix for the freezing floor terminals. Warning limits in the plant's shared live-data layer and a pack station that refuses held parts come last.

This is Abelara's suggested sequence, ordered by how sure the evidence is and what each step depends on. It carries no dates, costs or vendors, and it is not an implementation plan. Kinds: a decision is a choice the plant makes first; a quick win needs nothing bought; a foundation sets up what later steps rely on; a modernization changes a plant system. Owners are suggestions. Progress is judged on the measures in the value tree. Left open with the plant's quality function, outside this sequence: how conflicting decisions on one held load are recorded and settled (27 loads in 2026 carry two or more different decisions); Abelara gives no view on which decision stands on any load. Crack-test sampling is being handled above the plant's quality function. Also open: moves entered in batches, which staff attributed to crews not leaving running machines to reach a terminal; the terminal fix covers only moves entered twice.

## Now

| Step | Kind | Depends on | Suggested owner |
|---|---|---|---|
| Decide who watches the furnace and machine readings on each shift: named leads and operators, or added help. Leadership said one manager watching screens all night will not work, and operations reported supervisors have no spare time and there is no budget for another person; operators and shift leads said they would watch a few readings with a limit and a name to call | Decision | Nothing | Plant manager |
| Settle why one gear, among the three behind most order lines shipped short and reported never to have been in a scrapped load, had 4 short lines from the end of July to 1 September, before the furnace loads scrapped in early September, and 8 more to 13 November. Planning's view is a long, tight route and heavy demand, made worse by the September furnace backlog; customer service's is that it was last in the furnace queue; neither has been proven. Then decide whether to set stock levels on the three gears | Decision | Nothing | Planner |
| Write a limit for the gas generator's dew point (the moisture in the furnace gas) and check it on each shift against that limit, with a person to call. This turns the informal checks staff reported making, the dew point shown on the generator panel during the floor walk, and the reading reported on the heat treat screen since October, into a written routine | Quick win | Who watches readings (the first decision) | The person the plant manager names |
| Close repair and preventive jobs on the gas generator only with the dew point read after the work | Quick win | Nothing | Maintenance manager |
| Close furnace and customer corrective actions only on the reading or check that shows the fix worked | Quick win | Nothing | Quality manager |
| Get the hold list to the pack station whenever a hold is placed, and add to the hold review a written rule requiring a second hardness reading before any release of a load held for a reading below the limit; the release decision stays with quality | Quick win | Nothing | Quality manager |
| Write down the date of hard-turning lathe 601's next planned stop and the decision to be made then about its X axis, which the plant's records show running warm. Maintenance said at the closing session it is on its list for that stop | Quick win | Nothing | Maintenance manager |
| Enter shift sheets into the ERP the next working day, and add a furnace stop reason for "waiting for a full load of one recipe" (the furnace held until enough parts of one heat-treat recipe are ready) | Quick win | Nothing | Operations manager |
| Start counting, from now, repairs and corrective actions closed on a reading that shows the fix worked, repeat failures with the same cause (counted both by same cause and by same result until the plant settles the definition), shift-sheet entry delay, held loads released without a second hardness reading, and pilot work done by plant staff without head office help, so the pilot has a baseline; once the dew point has a written limit and a named owner, also count its warnings reaching that owner within one shift | Foundation | Nothing | Plant manager |

## Next

| Step | Kind | Depends on | Suggested owner |
|---|---|---|---|
| Heat treat gives planning and soft machining its part-to-recipe list with each work order released to soft machining; planning tells the heat treat load builder which gears the plant is short of before loads are built | Quick win | Planning has settled why the gear short from the end of July was short, as both lists go out together with each release to soft machining | Planner |
| Agree the short list of readings that count as warnings, each with a written limit and a named owner, starting with two readings the sessions raised, the gas generator's dew point and lathe 601's X-axis temperature, and count each one reaching its owner within one shift, as the dew point already is. The plant has agreed to review the data points it already collects (its tag list); Abelara suggests doing that first | Quick win | The dew point check; owners follow who watches readings | Plant manager |
| Fix the floor terminals that staff reported freezing, so moves are not entered twice | Foundation | Nothing; later warning checks rely on current records | IT/OT (plant systems) lead |

## Later

| Step | Kind | Depends on | Suggested owner |
|---|---|---|---|
| Set limits in the plant's shared live-data layer (its unified namespace, or UNS) so each agreed warning reaches its named owner | Modernization | The agreed warning list; next-day shift-sheet entry and the terminal fix, since warning checks rely on current records | IT/OT (plant systems) lead |
| Make the pack station refuse a serial number under an open hold | Modernization | The hold list change | IT/OT (plant systems) lead |
