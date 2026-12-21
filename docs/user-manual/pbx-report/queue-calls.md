---
title: Queue calls and callbacks
sidebar_position: 1
---

# Queue calls and callbacks

To count missed calls, open **Queue report → Performance** and read **Not processed**. To find the numbers that may still need a callback, open **Data → By Lost call**. These views answer different questions.

## Follow a call through the queue {#by-call}

1. Open **Data → By Call**. Select the day, time range and queue. Leave the agent filter empty to see all agents. When you select an agent, the table can still include unanswered calls with no assigned agent.
2. Find the caller by number or contact. The name and company come from the phonebook when a match is available.
3. Check **Position**, hold time and result. For an answered call, **Position** shows the entry position. For abandoned and timed-out calls, it shows the exit position. If a caller enters fifth and abandons in second place, the table shows 2. For an answered call, you can also check who answered, which other agents were involved and how long the conversation lasted.
4. For an unsuccessful call, check **Recalled** and **Recall time**. The report measures from the start of the original incoming call to the start of the first answered callback by a queue agent to the same number. It counts callbacks with a positive connected duration that start on the same calendar day as the original call.

For example, a call starts and enters the queue at 10:00. The caller hangs up at 10:02 and an agent starts a successful callback at 10:05. **Recall time** shows five minutes.

Use **Data → By Caller** to group the same number’s calls by queue and period. Compare the number of calls, outcomes, successful callbacks, queue positions, wait times and talk times. In **Data → Summary**, **Unique caller ID** counts each number once within the selected group and outcome. The same number can occur in several groups.

## Interpret call outcomes {#outcomes}

**Data → Summary** groups calls by outcome. The **Performance** table uses the following labels.

| Label | What happened |
| --- | --- |
| **Processed** | A queue agent answered the call. |
| **Failed** | The caller hung up after waiting longer than the null call threshold. This is an abandoned call. |
| **Null** | The caller hung up after waiting for at most the configured threshold. |
| **Timeout** | The maximum queue wait expired before an agent answered. |
| **ExitKey** | The caller chose an option to leave the queue. |
| **ExitEmpty** | The caller was already waiting when the queue ran out of eligible agents. |
| **Full** | The queue had reached its maximum number of waiting calls and could not admit the caller. |
| **JoinEmpty** | No eligible agent was available when the caller tried to join. |

An administrator can check **Settings → General → Null call time (seconds)**. This threshold applies to caller hang-ups. With a setting of `5` seconds, a hang-up at 5 seconds counts as **Null** and one at 6 seconds as **Failed**. **By Call** can show **Abandon** in both cases. Check the hold time to reproduce the split in **Summary**.

## Decide whom to call back {#callbacks}

During the overnight update, **By Lost call** lists callers whose last interaction for that queue in the period being processed was unsuccessful. Check the date, number, direction and reason. The last interaction can be an incoming queue call or any outgoing call to the same number.

For example, a caller rings the same queue twice from one number and abandons both calls after the threshold. The queue records two abandoned calls. If the second call is the last interaction in the update period, the number appears once in **By Lost call**. If a later outgoing call to that number is answered and is the last interaction in the same period, the number is omitted from the list. Both abandoned calls still count.

For a period covering several days or queues, the same number can appear again. Check the [performance calculations](performance.md#totals) before combining totals.
