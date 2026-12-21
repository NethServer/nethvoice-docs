---
title: Queue dashboards and charts
sidebar_position: 4
---

# Queue dashboards and charts

Use **Queue report → Dashboard** to locate a busy period. Open **Distribution** for the figures in each time slot or area, or **Graphs** to compare trends.

## Read the dashboard {#dashboard}

Select a completed period. Compare calls by queue, calls by agent and unique caller numbers. The hourly charts show arrivals, answers, missed calls, outbound calls by agent and IVR choices. Select an agent to see their outgoing calls.

To see how many callers are waiting right now, open [Queue Manager in NethVoice CTI](../nethcti/other.md#queue-manager).

## Find the busiest time {#hourly}

1. Open **Distribution → Hourly** and select a queue and period.
2. Choose 60, 30, 15 or 10 minutes per time slot. Compare incoming and answered calls with [the other outcomes](queue-calls.md#outcomes) in the same slot.
3. Select agents to see their outbound calls. Select an IVR to see how the menu choices vary during the day.
4. Open **Graphs → By Hour** for the same period to check whether peaks in traffic coincide with abandonments or timeouts.

Hourly views use the configured office hours. A daily total can include calls outside the visible slots. If the chart stops early, check [the office hours setting](../../tutorial/faq/report-time.md).

## Compare load, staffing and wait times {#graphs}

| View under **Graphs** | What to check |
| --- | --- |
| **Load** | Total arrivals over time. Select an origin to compare traffic from a particular area. |
| **By Agent** | Answered and unanswered attempts by agent and outgoing calls. |
| **Queue position** | Average recorded [queue position](queue-calls.md#by-call). Answered calls use the entry position. Abandoned and timed-out calls use the exit position. |
| **Average duration** | Average of the recorded duration values, including the entry position stored as duration for abandoned and timed-out calls. For average conversation length, use **Duration** in **Performance** or the answered calls table in **Data → Summary**. |
| **Average wait** | How long callers waited before an answer or an unsuccessful outcome. |
| **Recall** | Successful callbacks and their average [recall time](queue-calls.md#by-call), measured from the start of the original call to the start of the first qualifying callback on the same calendar day. |

If average wait rises at midday, compare arrivals for the same time slot. Check [agent sessions](agents-ivr.md#sessions) for login and pause activity during that period.

## Compare geographic areas {#area}

**Distribution → Geographic** groups incoming calls by area code, municipality, province or region. Use **Graphs → By Area** to compare their shares. The report uses the caller’s number to infer the area. A phone prefix cannot establish the caller’s physical location.

If a graph is empty, explicitly select a queue, agent, IVR or origin as appropriate. Some charts require a selection even when the summary shows all queues. Use **Show details** to inspect categories grouped under **Others**.
