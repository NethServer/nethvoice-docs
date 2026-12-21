---
title: Queue performance
sidebar_position: 2
---

# Queue performance

In **Queue report → Performance**, select the queue, period and grouping. Expand **Processed** and **Not processed** to see how each total breaks down. Keep the same filters when checking the results against **Data → Summary**.

## Reconcile the totals {#totals}

For each queue and period, use the following relationships.

- **Incoming** = **Processed** + **Not processed** + **Null**.
- **Not processed** = **Failed** + **Timeout** + **ExitEmpty** + **ExitKey** + **Full** + **JoinEmpty**.
- **Not Managed** counts [callers by their last interaction](queue-calls.md#callbacks). Keep this figure separate from call totals.

**Incoming** includes attempts rejected because the queue was full or had no eligible agents. Abandoned calls already count towards **Not processed**. A later successful callback leaves the original outcome unchanged.

### Example for one day {#example}

A queue received 100 calls. Agents answered 80. Of the remaining calls, 10 were abandoned, 5 timed out, 2 left via the exit menu and 3 were null.

| Metric | Calculation | Result |
| --- | --- | --- |
| Unanswered calls counted as **Not processed** | 10 + 5 + 2 | 17 |
| Total incoming calls | 80 + 17 + 3 | 100 |
| Answer rate | 80 / 100 × 100 | 80% |
| Abandonment rate shown in **Performance** | 10 / 100 × 100 | 10% |

If the same day shows 6 **Not Managed** entries, the queue still received 100 calls. To combine several days, add the counts first and divide by the combined incoming total. A simple average of daily percentages gives quiet and busy days equal weight.

## Measure response and talk time {#times}

**Waiting** measures the time until an agent answers or the call leaves the queue. **Duration** measures time in conversation. Compare minimum, average and maximum values to see how much individual calls vary.

- **60 sec %** in **Performance** uses all incoming calls as its denominator. It counts calls answered in less than 60 seconds.
- **Quality of service (QoS)** uses answered calls as its denominator. If agents answered 60 of the 80 calls above in less than 60 seconds, the 60-second row shows 75%. **Performance** shows 60% for the same calls.
- **Talk time** shows how many conversations lasted up to each listed duration and their percentage of the total.

The time thresholds are cumulative. A call answered after 4 seconds counts in both the 5-second and 10-second rows. Adding these rows would count the same call twice.

## Check callbacks {#recall}

Expand **Not processed** to review successful callbacks, the recall percentage and average recall time. The recall percentage divides the number of successful callbacks by the total number of unsuccessful queue calls, including null calls. **Performance** calculates its average from positive recall times only. The **Recall time** table in **Data → Summary** includes zero values for unsuccessful calls without a callback when it calculates the minimum, average and maximum.

With one 120-second recall time and one unsuccessful call with no callback, **Performance** reports an average of 120 seconds. **Summary** reports a minimum of 0 seconds, an average of 60 seconds and a maximum of 120 seconds. For a particular number, check [Recall time in By Call](queue-calls.md#by-call).
