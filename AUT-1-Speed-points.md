# Speed Points as an Alternative to Time Points (GAP)

**CIVL 2027 Plenary – Annexe-41-AUT-1** · Proposal: Speed points vs Time points · *Austria*

***This document is work in progress. It is not nearly ready and the author is aware of this. It is intended to gather feedback and - if received well - it could be elaborated to an actual proposal. The main idea is to propose the idea, while still making the deadline for the proposal, so it could be voted on in the next plenary IF we get the proposal to a “proposable” state.***

## Background

The current GAP formula uses time points, which are awarded to pilots who make goal or cross ESS (80% of the time points are awarded if a pilot crosses ESS but does not make goal).

Among pilots, these time points are often incorrectly referred to as *speed points*. In reality, they are time points, as they are only awarded based on the time it took a pilot to reach ESS. A speed is calculated from the time it took to cover the distance of the speed section, but the reference for the calculation is the time in the speed section. Therefore, they are called time points.

But, time points have their problems or weaknesses and this proposal wants to tackle those.

We propose introducing actual **speed points**, which would reward pilots for their speed throughout the task, regardless of whether they reach ESS or goal. This would address four issues with the current scoring system, in order of importance.

You can try the proposal yourself in the **[speed points simulator](https://speedpoints.wingspan.at)**. It scores a field of virtual pilots with today's GAP and with speed points, without the need for real tracklogs.

## Historical background

The way GAP rewards speed today is a product of the technology available when the formula was designed. Before GPS flight recorders were in general use, the only times a scorer could establish reliably were the start time and the time a pilot crossed the goal line. Speed could therefore only be measured as the average speed over the whole course, and only for pilots who actually finished. Rewarding only those pilots for speed was not a statement about what should be rewarded; it was the only thing that could be measured.

Today every competitor carries a GPS track log, and we know where each pilot was at every moment of the task. The speed of a pilot who lands short of ESS is just as measurable as that of a pilot in goal. The rule, however, was never adjusted to this new situation: time points are still awarded only to pilots who reach ESS, and two pilots who land at the same point receive essentially the same score, no matter how fast they flew.

This proposal therefore does not question the original design of GAP. It takes the original intention, to reward fast flying, and applies it with the data that is now available. It is an update which is actually already long overdue.

## Current Problems

### 1. The penalty for not reaching goal is disproportionately harsh

Under the current scoring system (time points), a pilot who flies most of the task but fails to reach ESS can receive a disproportionately low score compared to pilots who complete the task **and** compared to the pilots who barely manage any distance on the task.

For example, take the “Many at goal” scenario in the [speed points simulator](https://speedpoints.wingspan.at): a 100 km hang gliding task in which 60 of 84 pilots make goal. A pilot who flies at 40 km/h, as fast as the fastest goal pilots, but lands at 90 km scores 406 points. Had the same pilot made goal at the same speed, they would have scored 860 points, more than twice as much. With 406 points, they barely beat a pilot who reached goal at 25 km/h (392 points). In paragliding the picture is the same: 463 versus 967 points. It could be that the pilot flew 90% of the task on their own, doing an incredibly good job, but if they are unlucky at the end, the penalty is very harsh. Yes, the pilot should have a significantly lower score than those making goal, but losing more than half of the score is out of proportion. With speed points and the recommended 30% penalty, the same pilot would score 688 points.

We believe that the scoring system should better reflect the actual performance of pilots. Flying 90% of a task should earn a score that reflects that achievement, fairly compared to pilots flying a short distance and to pilots making the correct decisions to actually make goal.

Of course, reaching goal should still be rewarded. The intention is not to eliminate the distinction between pilots who make goal and those who don't, but to make the penalty for not reaching goal configurable, so it can be made more reasonable.

Currently, you are punished twice: once for not making the distance and a second time because you lose all the speed-related points.

### 2. Hang gliding: a pilot who misses goal can set the best time for everyone

In hang gliding, the best time is set by the fastest pilot to cross ESS, whether or not that pilot reaches goal. A pilot who flies so fast that they cannot make it to goal and lands between ESS and goal therefore sets the reference time, and with it the reference speed, for the whole task. Every pilot who does make goal is measured against a speed that got nobody to goal, and loses time points as a result.

As a result, slower pilots who make goal, lose time points because of a pilot who did not make goal, but was faster. This is not desired at all. Combined with the leading points, such a pilot could easily win the task, because the pilot is rewarded for excessive speed AND all the others are actually punished for that excessive speed!

The [speed points simulator](https://speedpoints.wingspan.at) shows this effect in both the “Many at goal” and the “Few at goal” scenarios. In both, the fastest goal pilots fly at 40 km/h, while one pilot crosses ESS at 45 km/h but lands just short of goal. That pilot's time becomes the best time, and in both scenarios that pilot wins the task:

| Hang gliding | Many at goal | Few at goal |
|---|---|---|
| Pilots in goal | 60 of 84 | 5 of 65 |
| Available time points | 440 (44% of the total) | 153 (15% of the total) |
| Time points of the fastest goal pilot | 333.8 of 440 | 116.1 of 153 |
| Time points lost per goal pilot, on average* | 82 | 28 |
| Pilot who missed goal | 1st, 894.3 points | 1st, 960.1 points |
| Fastest goal pilot | 2nd, 860.3 points | 2nd, 947.5 points |

\* Compared with a best time set by the fastest goal pilot.

The effect is worse when many pilots make goal, because time points then make up a much larger share of the total. In the “Many at goal” scenario, each goal pilot loses 82 time points on average because of a pilot who did not complete the task.

A speed that did not get anyone to goal should not set the standard for the pilots who did. Capping the speed used for scoring at the fastest goal speed, for everyone who does not make goal, makes the fastest goal pilot the reference again (see the speed cap in the proposed solution).

### 3. Safety: Too much incentive to cross ESS

The current system creates a very strong incentive to cross ESS, because pilots who fail to reach it, might lose a massive amount of points for the day.

So, we risk pilots flying low and slow to make it just over ESS, potentially disregarding essential safety aspects of normal landings (e.g. attempting a downwind landing which they otherwise never would do). We’ve seen this behavior both at goal cylinders as well as on ESS cylinders.

For ESS cylinders, this risk is bigger than at goal:

during task setting, the landing options around the ESS cylinder are not always checked thoroughly. As a result, pilots may feel pressured to cross an arbitrary virtual line on the ground, potentially forcing them to fly into areas with poor landing options.

If a high-risk landing is attempted and results in an accident, the pilot is probably quite far away from goal and likely out of vision.

A scoring system that does not impose such a severe penalty based on a small difference in distance would reduce this incentive to undertake a risky landing. The difference between making and missing ESS by a few hundred meters should not have such a dramatic impact on the final score that it invokes dangerous flying.

### 4. Speed should also be rewarded when a pilot does not reach goal

Currently, two pilots flying the same distance but not reaching ESS basically receive the same score, regardless of how fast they flew (leading points disregarded).

This raises a question about what XC racing should reward.

There are different philosophies: some consider the cross-country aspect, and therefore making goal, to be by far the most important part of the competition. Others consider the racing aspect equally important and believe that speed should also be rewarded, even when a pilot does not reach goal.

It should be noted that the original GAP authors did intend to reward fast flying. They just did not yet have the right technology available at the time for a better solution.

Think about two pilots who fly the same distance but one flies considerably faster. It is very reasonable that, in a cross country race, the faster pilot should receive a higher score.

This becomes particularly relevant in tasks where nobody makes goal. For example, an organizer might set an overly ambitious task that pushes too far into stable air. In this situation, should a pilot who flies at half the speed of the fastest pilots really receive the same number of points simply because they eventually hit the same wall?

We believe, just like the original GAP authors, that speed is an important part of XC racing and should be rewarded throughout the task, not only for pilots who reach ESS.

## Constraints

We want a solution which is “backwards compatible” or opt-in. We don’t want to disrupt scoring. We also need a solution which is still easy to understand.

## Proposed Solution

Instead of awarding time points only to pilots making ESS or goal, we propose the **option** to award **speed points instead of time points to all pilots**, based on their task speed and the distance they have flown.

The basic principle is:

- Pilots are **rewarded for their actual task speed,** regardless of whether they reach ESS or goal.
- Pilots who do not reach goal receive points **proportional to the distance they have flown** compared to the relevant reference distance.

An additional configurable penalty for not reaching goal can be applied, preserving an serious incentive to complete the task. Time points should never lead to a situation where pilots value speed over making goal. We just want to make it fairer for those who do not make goal.

For pilots who do not make goal, the speed used for scoring is capped at the fastest speed of the pilots in goal (or, if nobody reaches goal, the fastest speed among the pilots who flew furthest), preventing pilots from gaining points through excessive speed at the expense of distance. Again, avoiding any incentive for excessively fast flying.

Organizers should be able to opt-in on speed points: i.e. the have a choice to use the current time points or to use speed points if they wish so. Of course, this should be announced early (local regulations) and the parameters should be communicated upfront as well.

## More detailed explanation

### 1. A configurable penalty for not reaching goal

There should still be a penalty for not reaching goal, but it should be configurable so organizers can choose the balance they want between the two XC racing philosophies: prioritizing distance and goal completion versus rewarding racing speed.

We currently already have this in GAP. You get 80% time points when you reach ESS and 100% only if you reach goal. So, there is a 20% penalty (on the time points) for not making goal.

We suggest to keep that logic, but to make it configurable. If an organizer wants 50% reduction of speed points for those not making goal, he should be able to do so. However, be aware of the risk of introducing a large incentive for reaching goal (landing risk). This risk can be mitigated by using elevated goal. We recommend a default “not goal” penalty of 30% ($`f_{ESS}`$ = 70%). It is high enough that a fast pilot who misses goal no longer wins the task in realistic scenarios (see issue 2), while keeping the incentive to reach goal moderate. Higher penalties should only be used together with elevated goal, to limit the landing risk.

In the “Few at goal” scenario, a 30% penalty drops the pilot who missed goal to third place (944.8 points), and the fastest goal pilot wins with 984.4 points. Leading points are not capped, so a very fast pilot who misses goal can still come out on top: a pilot who reaches ESS at 80 km/h without making goal still wins narrowly with a 20% penalty (909.1 versus 908.9 points), but drops to second place with a 30% penalty (894.6 versus 908.9 points).

### 2. A cap on the speed used for scoring

The achieved task speed of every pilot who does not make goal, including pilots who reach ESS, should be capped at a reference speed. Only pilots in goal are never capped. Flying faster than the goal pilots therefore earns nothing extra unless you also make goal, which reinforces the incentive to complete the task. The best cross country distance is the distance of the speed section if at least one pilot reaches ESS and is the furthest distance covered in the ESS if nobody reaches ESS. We take the best cross country distance as the reference distance for all speed point calculations.

If one or more pilots reach goal, the reference speed is the fastest average speed of the pilots in goal. If nobody reaches goal, it is the fastest average speed among the pilots who flew furthest (if it would happen that 2 or more pilots reach the exact same distance). A pilot who reaches ESS but not goal therefore never sets the reference speed, as long as anyone flew further.

The average speed of pilots who do not make goal is capped to this reference speed. This **prevents pilots from receiving additional points for excessive speed that did not help them fly further.** In other words, there is nothing to be gained by flying faster than the speed that optimizes XC distance.

## The Algorithm to Calculate Speed Points

We can introduce actual speed points as an alternative to the current time points. The calculation would work as follows:

1. Calculate each pilot's task speed: the speed section distance flown divided by the time it took to do so (with the usual start gate calculations).
2. Cap the task speed of each pilot who does not make goal at the reference speed (pilots in goal are not capped):
   - If at least one pilot reaches goal, use the fastest task speed of the pilots in goal.
   - If nobody reaches goal, use the fastest task speed among the pilots who flew furthest.
3. Calculate speed points for all pilots, not only those reaching ESS or goal.
   - Available speed points exactly the same calculation as available time points (no change in the distribution between the different types of points, except for a solution when nobody achieves ESS - needs to be worked on)
   - Keep using the existing speed factor calculation. The input for that calculation is the pilot’s time vs the best time, so for pilots in goal we use their actual speed section time, and for pilots who do not make goal we use their projected speed section time at their (capped) average speed. The best time is the time of the reference speed over the speed section ($`t_{best} = D_{SS} / v_{ref}`$), i.e. the time of the fastest pilot in goal. This way, the speed factor calculation is essentially the same as we do for time points.
   - Calculate the progress factor which expresses the proportional aspect (get speed points for the distance you flew, taking the not-at-goal penalty into account).
   - Speed points = Speed factor \* progress factor \* available speed points

     For pilots not reaching goal, calculate their speed points proportionally to the distance they flew compared to the reference distance (speed section, see graph below)

     If at least one pilot reaches goal, apply an additional configurable no-goal factor to pilots who did not reach goal (only pilots in goal get 100% of speed points, see graph below).

![Figure 1: share of the speed points a pilot receives, depending on how far they got](proposal-images/figure-1-progress-factor.png)

*Figure 1: Share of the speed points a pilot receives, depending on how far they got ($`f_{ESS}`$ = 80%).*

### Expressed in mathematical formulas

For pilots who do not make goal: speed over the distance flown in the speed section, capped at the reference speed $`v_{ref}`$ (fastest speed in goal, or the fastest speed among the furthest pilots if nobody reaches goal):

```math
v_p = \min\left( \frac{d_p}{t_p},\; v_{ref} \right)
```

Projected time for the whole speed section at that speed (for pilots in goal, $`t^*_p`$ is simply their actual time), then the unchanged GAP2020+ speed fraction with $`t_{best} = D_{SS} / v_{ref}`$:

```math
t^*_p = \frac{D_{SS}}{v_p}
```

```math
SF_p = \max\left( 0,\; 1 - \left( \frac{t^*_p - t_{best}}{\sqrt{t_{best}}} \right)^{5/6} \right)
```

Progress factor (Figure 1) and resulting speed points:

```math
PF_p = \begin{cases} 1 & \text{in goal} \\ f_{ESS} & \text{at ESS, not in goal} \\ f_{ESS} \cdot \dfrac{d_p}{D_{SS}} & \text{landed before ESS} \end{cases}
```

```math
SP_p = P_{time} \cdot SF_p \cdot PF_p
```

## Worked examples

A typical HG task: 100 km speed section, 60 pilots launched, 18 in goal, fastest pilot at 40 km/h, no-goal factor 80%. All values are calculated with the GAP2026 formulas; the full calculation is in Appendix B. Other scenarios can be explored in the [speed points simulator](https://speedpoints.wingspan.at).

![Figure 2: time points today and speed points under the proposal for six example pilots](proposal-images/figure-2-example-pilots.png)

*Figure 2: Time points today and speed points under the proposal for six example pilots.*

In this example (nobody who missed goal was faster than the fastest goal pilot), pilots in goal and at ESS score exactly as today. The proposal only changes the result for pilots who land before ESS.

A pilot who flies 90 % of the course at a good speed (D) gets 203 points instead of 0. A pilot landing at the same place but much slower (E) gets 96: speed is rewarded.

The speed cap and the progress factor limit a fast pilot who only gets halfway (F) to 129. F still scores more speed points than E, but don’t forget that E will have almost twice as many distance points, compared to F, so distance and speed will cancel each other out in this scenario and both pilots will have a similar points total, which seems fair: one flew half the distance fast, one flew far, but very slow.

![Figure 3: speed points by landing position for three speeds](proposal-images/figure-3-points-by-distance.png)

*Figure 3: Speed points by landing position for three speeds. Today (dashed) there are no points until ESS; with the proposal (solid) points grow with distance and the cliff at ESS disappears.*

## Conclusion

The proposed change addresses these shortcomings of the current GAP scoring system:
- **A fairer penalty for not reaching goal:** Pilots who complete most of a task should receive points that better reflect their actual performance, rather than suffering a disproportionately large penalty for narrowly missing ESS.
- **No reward for excessive speed without goal (HG):** Pilots who fly faster than the goal pilots but do not reach goal no longer gain from that speed or take time points away from the pilots in goal. Because leading points are not capped, it remains possible, but much less likely, for such a pilot to win the task.
- **Improved safety:** Reducing the scoring cliff at ESS removes some of the incentive to take unnecessary risks just to cross an arbitrary boundary.
- **Better recognition of racing performance:** Pilots should be rewarded for flying faster, even when they do not reach goal.

The configurable no-goal factor allows competition organizers to determine the balance between rewarding goal completion and rewarding speed throughout the task, while obviously still awarding an important aspect of XC flying, which is reaching goal.

This proposal is for both Paragliding and Hang gliding, but can be limited to Hang gliding if Paragliders are not interested.

Alexandra Serebrennikova & Jochen Zeischka
