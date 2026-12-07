# Specialty-Pharmacy-Front-Back-End-Workflow-Analysis-Optimizations

# Background and Overview

In a pharmacy fulfillment operation, each order moves through several stages: **prefill, fill, packing and shipping**. Production depends on how many technicians are filling at any moment, and that number drops every time someone takes a lunch, a break or is moved to another station.

This project is an Excel capacity-planning model for a **10-technician team working a 7.5-hour production day (8:00 AM to 3:30 PM)**. It answers three questions:

- How many orders could the team produce if everyone filled the whole day?
- How many orders are lost to lunches, breaks and pulling fillers over to packing and shipping?
- How many orders should be done by key checkpoints (12:00 PM, 1:30 PM and 3:30 PM) so supervisors can tell whether the team is on pace?

# Data Structure Overview

The workbook has two sheets:

**1. Workflow Analyzation**
- **Schedule grid:** 10 technicians across 30-minute blocks, with each block assigned a role (Fill, Lunch, Prefill, Packing or Shipping).
- **Potential output row:** orders per 30-minute block if every technician fills. The team produces about **642 orders per hour**, with individual rates of 92, 61 or 46 per hour depending on the technician.
- **Lost output row:** orders lost in each block to breaks, lunches and reassignments.
- **Completion breakpoints:** expected orders completed by 12:00 PM, 1:30 PM and 3:30 PM.
- **Estimated output table:** each technician's output per 6.5 hrs, 1 hr, 30 min and 15 min.

**2. Productive hours**
- Scheduled filling hours per technician: 6 full-time fillers at 8 hrs, plus 4 fillers pulled to other stations at 4 to 5 hrs.
- Hours remaining after the two 15-minute breaks.
# Process Map

To see where work builds up, I mapped the workflow from start to finish: **Fill Tech → Pharmacist Verification → Shipper → Tech Check → Ice Packing / Taper → Finish (pallet)**. For each stage I recorded the time per order and per tote.

<div align="center">
  <img src="images/Process_Map_Rebalancing.JPG" width="800"/>
</div>

**Initial workflow (tote of 30)**
- **Filling is the slowest step at 25–30 seconds per order** (12.5–15 minutes per tote). It's flagged yellow as the limiting stage.
- Pharmacist verification is fast (3–6 sec per order), so it rarely holds anything up.
- The shipper (10–15 sec) and tech check (10–12 sec) are marked red, since they sit right behind the slowest stage and are the next to overload if filling speeds up.

**Shifting workload (tote of 15)**
I tested moving work out of the fill stage and splitting totes into 15 orders:
- Fill drops to **10–15 seconds per order** (about 2.5–3.75 minutes per tote).
- The shipper rises to **25–30 seconds per order**, so the constraint moves from filling to shipping.
- Verification and tech check stay the same.

**What the map showed me**
- Moving work between stages doesn't make the whole line faster. It moves the slowest step. Per-order hands-on time is about 55 seconds in both versions (midpoints), and the slowest stage is about 27 seconds in both.
- After the shift, filling is only about **25% of the per-order hands-on time** (about 12.5 of 55.5 sec), which is why the filling model alone can't predict total output.

# Executive Summary

### Overview of Findings

- **Potential output is 4,815 orders** for the day if every technician and process flow is continuous.
- **Lost output is 1,214.5 orders (about 25%)**, leaving **3,600.5 orders of actual output**.
- Where the loss comes from:

| Source | Orders lost | Share of total loss |
|---|---|---|
| Breaks (two 15-minute breaks, all techs) | 321 | ~26% |
| Lunches (one 30-minute lunch each) | 321 | ~26% |
| Fillers reassigned to packing and shipping | 572.5 | ~47% |

- **Reassigning fillers is the largest single source of lost fill output**, larger than breaks and lunches combined.
- **Checkpoints:** about 2,354 orders by 12:00 PM, 2,935 by 1:30 PM and 3,600 by 3:30 PM.

# Recommendations

Based on the model, the following are worth testing:

# Recommendations

Based on the schedule model and the process map, these are the changes I would test.

1. **Manage the whole line, not just filling.**
   The process map shows filling is only a fraction of the workflow, and the slowest stage decides how many orders get out the door. Targets and staffing should be set for the slowest stage at any given time (fill in the initial layout, shipping after the workload shift), not only for fill output.

2. **Treat reassigning fillers as a tradeoff, not a loss.**
   In the schedule model, moving fillers to packing and shipping accounts for 572.5 lost fill orders (about 47% of the total loss). After the workload shift, shipping becomes the slowest stage at 25–30 seconds per order, so those moves are what keep the new constraint staffed. Reassign only when packing or shipping is the one holding up the line.

3. **When reassigning, move the lowest-rate fillers first.**
   Fill rates range from 46 to 92 orders per hour. Moving a 46/hr technician costs half the fill output of moving a 92/hr one, so protect the fastest fillers.

4. **Use smaller totes (15 instead of 30) to get work downstream sooner.**
   A 15-order tote leaves the fill stage in about 2.5–3.75 minutes instead of 12.5–15, so verification and shipping start earlier and wait less. This would need to be tested on the floor to confirm it doesn't add handling time.

5. **Watch the next constraint.**
   Shipping and Tech Check are marked red because they sit directly behind the slowest stage. Speeding up one stage without checking the next one only moves the pile-up. Check these two stages whenever fill speed or staffing changes.

6. **Check progress at each stage, not only at the end.**
   Use the schedule model's checkpoints (about 2,354 orders by 12:00 PM, 2,935 by 1:30 PM and 3,600 by 3:30 PM) and compare them with real counts. If the team is behind, check where orders are waiting before moving people.

7. **Stagger breaks as well as lunches.**
   Lunches are already staggered. Breaks are modeled as all 10 technicians at once, which causes a dip across every stage. Staggering them would keep coverage steady.

**Caveats and next steps**
- These are recommendations from the model and map, not tested results. The process-map times are ranges, so the effect of each change should be measured on a real shift.
- The schedule model counts only fill output. The next step is to extend it to packing and shipping so the real net effect of each reassignment is visible.

**Limitations and next steps:** The model counts only fill output. Work gained in packing and shipping from reassigned fillers isn't valued, so the cost of reassignment may be overstated. Extending the model to include packing and shipping output would show the real net tradeoff.

# Reflection

**The biggest thing I learned: filling is only about 25% of the whole workflow.**
I started by modeling the filling process, because that's where the output numbers come from. Building the model showed me that filling is only a quarter of the work. The other stages (Pharmacist Verification, packing and shipping) have to keep moving too, and they depend on each other. A bottleneck can appear at any stage, and a fast filling line doesn't help if packing or shipping can't keep up.

