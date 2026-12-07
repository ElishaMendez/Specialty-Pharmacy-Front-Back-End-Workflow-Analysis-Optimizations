# Pharmacy Backend Workflow Optimization

# Background and Overview

In a pharmacy's backend, an order goes through a lot of steps before it leaves the building: prefill, fill, pharmacist verification, labeling/shipping, tech check and packing. A team can look busy and still not get orders out if one step can't keep up with the rest.

For this project I looked at the backend from three angles to figure out where work gets stuck:

1. **A process map** of each stage and how long it takes.
2. **A forecast model** that shows how many orders each station can handle with a given number of techs and process time.
3. **A schedule model** for a 10-tech fill team that shows how much output gets lost to lunches, breaks and moving people to other stations.

I started out thinking this was a filling problem. By the end, I realized filling is only one piece, and the whole line has to keep moving.

# Data Structure Overview

I built everything in Excel. The workbooks are:

**Process map**
- Each stage (Fill Tech, Pharmacist Verification, Shipper, Tech Check, Ice Packing, Taper, Finish) with time per order and per tote.
- Two versions: the initial workflow (30-order totes) and a shifted workload (15-order totes).

**Forecast model**
- *What If Calculator:* for each station I enter the number of techs and the process time in seconds. It gives orders per hour and checkpoints through the day.
- *Takt vs. Cycle Time:* compares how fast the line needs to move to hit the goal (takt time) with how long an order actually takes (cycle time).
- Stations covered: Fill Tech (Inj and Tab), Pharmacist, Label/Ship Tech, Tech Checkers and Tablet Packer.

**Schedule model**
- A grid of 10 techs in 30-minute blocks from 8:00 AM to 3:30 PM, with each block marked Fill, Lunch, Prefill, Packing or Shipping.
- Each tech has their own fill rate (46, 61 or 92 orders per hour, about 642 per hour for the team).
- Rows for potential output, lost output and completion checkpoints.

# Executive Summary

### Overview of Findings

- **Process map:** When I shifted work out of the fill stage and cut the tote size from 30 to 15 orders, fill time dropped from 25–30 sec to 10–15 sec per order. But the shipper went from 10–15 sec to 25–30 sec per order. The bottleneck didn't go away, it moved to the next station.
- **Forecast model:** My goal is 3,000 orders per shift (7 hours), which means a takt time of **8.4 seconds per order**, or about 252 seconds per 30-order tote. Most stations are under that, but two aren't: **Fill (Inj)** at 360 sec per tote and **Ship Station (Tab)** at 600 sec per tote.
- **Schedule model:** The team could produce **4,815 orders** if everyone filled all day. After breaks (321), lunches (321) and moving fillers to packing and shipping (572.5), actual output is about **3,600 orders**, a loss of roughly 25%.
- **Big takeaway:** Moving fillers was the largest source of lost fill output (about 47% of the loss). But once I saw the process map, I realized it's not just a loss. It keeps the next bottleneck staffed.

# Part 1: Process Map

I mapped the workflow from start to finish: **Fill Tech → Pharmacist Verification → Shipper → Tech Check → Ice Packing / Taper → Finish (pallet)**.

<div align="center">
  <img src="images/Process_Map_Rebalancing.JPG" width="800"/>
</div>

**Initial workflow (30-order tote)**
- Filling is the slowest step at 25–30 seconds per order, about 12.5–15 minutes per tote.
- Pharmacist verification is fast (3–6 sec per order), so it doesn't hold anything up.
- The shipper (10–15 sec) and tech check (10–12 sec) sit right behind filling, so they're the next in line to back up.

**Shifting workload (15-order tote)**
- Fill drops to 10–15 seconds per order.
- The shipper rises to 25–30 seconds per order and becomes the new slowest step.

Per-order hands-on time stays about the same in both versions (around 55 seconds). Moving work around doesn't make the line faster by itself. It just changes which step is the slowest. After the shift, filling is only about 25% of the hands-on time per order.

# Part 2: Forecast Model (Takt vs. Cycle Time)

**How it works:** For each station, I enter the number of techs and how many seconds one order takes. The model turns that into orders per hour and into checkpoints during the day, so a supervisor can compare actual counts with the plan.

**Takt time vs. cycle time**
- *Takt time* is how fast the line has to move to meet demand. For 3,000 orders in a 7-hour shift, that's 25,200 seconds ÷ 3,000 = **8.4 seconds per order**.
- *Cycle time* is how long it actually takes to get one order through the stages.

If cycle time is longer than takt, the line can't keep up. If takt is longer, there's spare capacity.

**What I found**
I compared each station's effective time per 30-order tote (process time ÷ number of techs × 30) with the takt of 252 seconds:

| Station | Effective time per tote | vs. takt (252 sec) |
|---|---|---|
| Fill (Inj) | 360 sec | Over |
| Fill (Tab) | 150 sec | Under |
| Pharmacist | 90 sec | Under |
| Ship Station (Inj) | 150 sec | Under |
| Tech Check | 112.5 sec | Under |
| Ship Station (Tab) | 600 sec | Over |

Cycle times (process time only, no waiting) come out to about **1.7 minutes for injectables** and **2.2 minutes for tablets**.

The way I think about it is like a highway. Filling tablets has 12 techs, so it's a wide road with a lot of lanes. Labeling and shipping tablets has only 3, so that's where the traffic jam happens.

Below is the overview page from my initial Excel dashboard & Power Bi dashboard. More examples are included throughout the report. The entire interactive dashboard can be downloaded <a href="(https://github.com/ElishaMendez/Specialty-Pharmacy-Front-Back-End-Workflow-Analysis-Optimizations/blob/main/images/forecastmodelbackend.JPG)" download>here.</a>

# Part 3: Schedule Model

I wanted to see what a real day looks like once lunches, breaks and reassignments are included. Using each tech's own fill rate, I laid out the 10-person team in 30-minute blocks.

- **Potential output:** 4,815 orders (7.5 hours at about 642 per hour).
- **Lost output:** 1,214.5 orders (about 25%).

| Source | Orders lost | Share of loss |
|---|---|---|
| Breaks (two 15-minute breaks) | 321 | ~26% |
| Lunches (30 minutes each) | 321 | ~26% |
| Fillers moved to packing/shipping | 572.5 | ~47% |

- **Actual output:** about **3,600 orders**.
- **Checkpoints:** about 2,354 orders by 12:00 PM, 2,935 by 1:30 PM and 3,600 by 3:30 PM.

# Recommendations

Here's what I'd test based on all three parts:

1. **Look at the whole line, not just filling.**
   The slowest stage sets the pace for everyone, so I'd set targets and staffing around whichever stage is slowest at that point in the day.

2. **Put more capacity where the forecast says it's short.**
   Ship Station (Tab) and Fill (Inj) are the two stations over takt. On paper, moving about 4–5 tablet fillers over to labeling/shipping would get both tablet stations close to takt, since Fill (Tab) has plenty of room. I'd check this on the floor, because it assumes techs can switch stations.

3. **Think of moving fillers as a tradeoff, not just lost output.**
   Moving fillers cost about 572.5 orders of fill output, but it keeps the next bottleneck covered. I'd only pull someone when packing or shipping is actually holding things up.

4. **Pull the slower fillers first.**
   Fill rates range from 46 to 92 orders per hour. Moving a 46/hr tech costs half as much fill output as moving a 92/hr tech.

5. **Try smaller totes (15 instead of 30).**
   A 15-order tote finishes filling in about 2.5–3.75 minutes instead of 12.5–15, so the next stations spend less time waiting. I'd test this first to make sure the extra handling doesn't cancel out the gain.

6. **Keep an eye on the next bottleneck.**
   If I speed up one stage, the pile-up just moves down the line. I'd check Shipping and Tech Check whenever fill speed or staffing changes.

7. **Check progress during the day.**
   If the team is behind at the 12:00 or 1:30 checkpoint, I'd look at where orders are stacking up before moving people around.

8. **Stagger breaks too.**
   Lunches are staggered already, but my model has all 10 techs on break at once, which slows every stage at the same time.

# Reflection

**The biggest thing I learned: filling is only about 25% of the whole workflow.**
I started this project focused on filling, because that's where my output numbers came from. Building the process map and the forecast showed me the line is only as fast as its slowest station, and that station changes depending on how work is split up. A fast fill team doesn't help if labeling and shipping can't keep up.

**Other lessons**
- **Checking my numbers mattered more than building the model.** My early versions double-counted some losses and had a few formulas pointing at the wrong station. One mixed-up reference made Tech Check look like the bottleneck when it wasn't.
- **Small definitions change the answer.** Whether a day is 7.5 or 8.5 hours, or lunch is 30 or 60 minutes, moved my results by hundreds of orders. I learned to write assumptions down first.
- **A model is only as good as its inputs.** My process times are estimates, and the cycle times don't include waiting between stations.

**Limitations**
- The schedule model only counts filling output, so it doesn't credit the work reassigned fillers do in packing and shipping.
- The Tablet Packer isn't included in the takt comparison, and wait time between stations is still unknown.
- The second break is charged to all 10 techs at their fill rate, even though four aren't filling then. That overstates the loss by roughly 57 orders.

**What I'd do next**
- Measure real wait times between stations and add them to the cycle times.
- Add packing and shipping output to the schedule model so I can see the real net effect of moving someone.
- Compare my predicted checkpoints to real counts from a shift.
