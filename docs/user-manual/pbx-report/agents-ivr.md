---
title: Agents, sessions and IVR
sidebar_position: 3
---

# Agents, sessions and IVR

Open **Queue report → Data** and choose the view that matches what you want to count. An agent can receive several offers for the same call, and a caller can make several choices in a voice menu.

## Answered and unanswered calls by agent {#agents}

Select **By Agent**, then choose the period, queues and agents. Compare the number of answered calls, unanswered attempts, transfers and successful callbacks. The report also shows minimum, average and maximum call duration and the average time to call back.

**Unanswered** counts each time a call rang on an agent’s phone without an answer. Suppose the first agent misses a call and a second agent answers. The first agent has one unanswered attempt, the second has one answer and the queue has one processed call. If the first agent’s phone rings twice without an answer, that agent can have two unanswered attempts for the same call.

Use [By Call](queue-calls.md#by-call) to check which agent answered. Use **By Agent** to investigate how the queue distributed calls.

## Time and workload {#workload}

| Field | How to read it |
| --- | --- |
| **Logon days** and **Login** | Days with activity and time logged in to the queue. A static agent may show a dash for login time. |
| **Pause** and **Afterwork** | Time on pause and the time allowed after an answered call before the next offer. |
| **Effective** | Login time minus pauses and afterwork. |
| **Total call** | Total talk time on answered calls, expressed as a duration. |
| **Calls per hour** | Answered calls divided by hours logged in, excluding pauses. |
| **Occupation** | Talk time as a percentage of login time excluding pauses. |

For example, an agent logs in for 4 hours, takes 30 minutes of breaks and spends 15 minutes in afterwork. **Effective** is 3 hours 15 minutes. Calls per hour and occupancy use 3 hours 30 minutes. With 28 answered calls and 1 hour 45 minutes of talk time, the agent averages 8 calls per hour and 50% occupancy.

## Check a shift {#sessions}

Open **By Session** to check login, logout and pause activity. Filter by agent, queue, day, time and reason. Compare the start, end and duration of each activity with the period you are investigating. A missing login duration for a static agent does not establish that the agent was absent.

To check outbound work, see the outgoing calls by agent in **Summary** or **By Agent**. Compare completed calls, distinct numbers dialled and call durations. These totals can include calls unrelated to a callback.

## Check voice menu choices {#ivr}

Open **IVR** and select the voice menu and period. Each row identifies the menu, choice and number of selections. Filter by choice to investigate a particular route.

- A digit identifies a configured option.
- `i` indicates an invalid choice.
- `t` indicates that the caller made no choice before the timeout and followed the timeout route.

Compare the distribution of choices with [hourly traffic](charts.md#hourly). Count selections separately from callers, since one caller can make several selections.
