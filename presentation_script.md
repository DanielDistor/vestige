# Vestige final presentation: 5-minute script

Format: 5 minutes presenting, 2 minutes of committee questions (7 minutes per team). Your own laptop on the projector.
Slot: check the sign-up sheet for Team SAINTS (Tue Dec 1 or Thu Dec 3). Every team member must be in the room.

Setup before the session:
- Dashboard open in Edge, full screen, Cmd+0 so zoom is 100%, on view **1 · Project and ask**.
- Finder (or ProjectLibre) open in a second window with `Vestige_Project_Plan_v5.xml` visible. The instructions say to have the dashboard and the XML file open.
- The dashboard has exactly 5 views (the 5-slide maximum), in the order the assignment lists them, plus a **Source** tab on the right for traceability. Scroll down within each view; click the next number to move on.

About 600 words (about 4.5 minutes). Rehearse with a timer. If you run long, shorten Staffing and the scope lists first. There is no product demo: this is a plan approval.

---

## 0:00 Problem and ask (35 sec) [1 · Project and ask, top]

"I'm Daniel, systems lead for Team SAINTS. 72 percent of U.S. companies pay in equity and 11.8 million Americans hold options or RSUs, but 63 percent don't understand the tax. A $40,000 grant left halfway through a vest can forfeit $15,000, and most people can't work that out before they quit.

Vestige fixes that: you enter your grant and your offer, and it shows what you'd lose by leaving, the tax, and a plain-English explanation. Our ask is on the navy bar: approve $620K, which is a $525K baseline plus a $95K reserve, and 185 working days, January 4 to September 17, 2027."

## 0:35 Scope, OpsCon, stakeholders (40 sec) [2 · Scope and stakeholders]

"In scope on the left, each tied to the WBS package that builds it. Out of scope on the right: no bank linking, no tax filing, no AI recommendations without limits.

The OpsCon reads left to right. The employee enters the grant and the offer, we pull the share price, a rule-based engine does the math, and the AI only explains it. It never calculates. Then they compare stay versus leave and can share it with HR or an advisor.

Leadership and employees are high-interest, so we manage them closely. At the bottom: who has to say yes. The executive sponsor signs the charter, the baseline, the extension decision and launch."

## 1:15 Organization and staffing (35 sec) [3 · Organization and staffing]

"19 people across 5 departments in a strong matrix, plus 6 vendors. Every WBS branch has one named lead in this table. The heatmap shows each person's load by week. Peak is 13 people in mid-May, and nobody goes over 100 percent in any week. We sized each package to its owner's hours and moved Rosa onto the comparison model only after her tax review ends. At the bottom is our escalation path: package owner, branch lead, the PM, then the sponsor. The PM can approve up to $10K from reserve; anything bigger, or CPI under 0.90, goes to the sponsor."

## 1:50 Schedule (55 sec) [4 · Schedule, scroll top to bottom]

[top: WBS] "11 phases, 51 work packages, 15 milestones, numbered straight from ProjectLibre."

[scroll to the Gantt, tick Critical path only] "The Gantt with our gates. Orange is critical: the three build tracks, engine, tax and AI, converge at integration, then pilot and launch run back to back."

[scroll to Critical path] "26 of 51 packages have zero float. Baseline finish is September 17, 11 working days inside the 9-month limit. From our three-point estimates: plus one sigma is October 1, plus two sigma is October 7. That gives a 91 percent chance of beating the limit. The pilot carries 45 percent of the uncertainty, so we recruit 120 users, not 100."

## 2:45 Cost (50 sec) [5 · Cost and risk, top]

"The top bar adds up to the BAC. Labor is $467K at BLS loaded rates, plus $29K of materials and $29K of contracts, for $525,214. Add the $95K reserve and $130K held by the sponsor and you get exactly $750K.

The curve is cumulative BCWS on the same January to September timeline as the Gantt. Spending peaks in March at $109K, when all three build tracks run at once. The reserve is priced from five risks. We check CPI and SPI every two weeks; below 0.90 triggers a recovery plan within a week."

## 3:35 Risk (40 sec) [5 · Cost and risk, scroll to Top 3 risks]

"Our top three risks, each with a rating, an owner, a response and reserve money behind it.

One: tax and vesting math errors, rated high, owned by Rosa Okafor. A tax SME reviews the logic and a regression suite checks every result to the cent.

Two: AI explanations that mislead, rated high, owned by Maria Reyes. Guardrails, an accuracy review before the pilot, and disclaimers.

Three: schedule slip past 9 months, rated medium, owned by Ethan Park. Earned value every two weeks and a go or no-go on the extension at gate G7, June 16."

## 4:15 Traceability (25 sec) [Source tab, point at the XML window]

"Every number comes from this XML file, exported from ProjectLibre. The panel reads the file name, start and finish, and the counts of tasks, resources and links straight from it. This table computes the BAC, finish date and labor hours separately on each tab and checks them against our Assignment 5 baseline. They all match. You can type any WBS number and compare the raw XML with the dashboard."

Optional, only if ahead of time: click **Load ProjectLibre XML** and pick `Vestige_Project_Plan_v5.xml` to show it reading the file live.

## 4:40 Close (15 sec) [5 · Cost and risk, bottom: "The ask, again"]

"So: $620K with reserve, 185 working days, a 91 percent chance of finishing on time. We ask you to approve this schedule and cost baseline. Thank you."

---

## Likely committee questions (keep answers under 20 seconds)

**Why is half the plan critical?** Three parallel build tracks meet at integration, and pilot then launch are strictly sequential. The buffers are the 11 working days to the limit, the reserve, and the G7 checkpoint.

**How did you size the reserve?** Five priced items from A5: schedule overrun $33K, estimating error $19K, tax rework $18K, AI rework $14K, vendor prices $12K. That's $95,079, rounded to $95K, or 18% of BAC.

**Why leave $130K unallocated?** It stays with the sponsor and is not in the baseline. With the reserve we use 83% of the budget, which leaves room before the $250K extension is ever needed.

**Why no overhead in the rates?** Staff come from existing departments whose overhead the company already pays. Adding 40% overhead pushed the BAC to 98% of budget and left no room for the reserve.

**How is value earned?** 0/100 for packages of 5 days or less, 50/50 for 6 to 10 days, weighted milestones above that, and level of effort for 1.6 and 5.2.

**Where do the sigma dates come from?** Three-point estimates on the critical path from Assignment 4. The XML only holds single durations, so the dashboard shows the A4 results.

**How do you know the dashboard isn't made up?** The Source tab. It parses the XML directly, recomputes the critical path from durations and links, and the cross-check matches our A5 baseline exactly.

**What if the vesting engine runs late?** It's critical, so a late finish costs about $2,344 a day in burn. Mei owns it and Lucas checks it against hand calculations, so we'd catch it in March, not in the pilot.

**How did you rate the risks?** Likelihood times impact. Risks 1 and 2 are medium likelihood but high impact because a wrong number or misleading explanation stops a gate. Risk 3 is low likelihood because PERT gives a 9% chance of missing.

---

## Also due

- **Thu Dec 3, 10:00 am (before your 10:10 slot):** "Project Plan Final Project Presentation-Slides". Since you present from the dashboard, upload `Vestige_Five_Views.pdf` (all five views plus Source) and paste the dashboard link in the comment box.

- **Mon Dec 7, 11:59 pm:** one member uploads the `.pod` and the `.xml` the dashboard was built from, named with the team number, for example `TeamNN_Plan.pod` and `TeamNN_Plan.xml`.
- **Fri Dec 18, 11:59 pm:** Final Project PMP report (500 points). Its risk section needs at least 10 risks with IDs, a likelihood and impact definitions table, and a risk matrix. That is more than the top 3 shown here.
