---
title: Queue dashboards and charts
sidebar_position: 4
---

# Queue dashboards and charts

Use **Queue report → Dashboard** to locate a busy period. Open **Distribution** for the figures in each time slot or area, or **Graphs** to compare trends.

## Read the dashboard {#dashboard}

Select a completed period. Compare calls by queue, calls by agent, unique caller numbers and total arrivals. The hourly charts show arrivals, answers, missed calls, outbound calls by agent and IVR choices. Select a queue for the chart of calls waiting and an agent for the chart of outgoing calls.

A chart of arrivals counts new calls over an interval. A chart of calls waiting shows how many callers were still in the queue. An increasing number of arrivals can coincide with a short queue if agents answer quickly.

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
| **By Agent** | Answered and unanswered attempts by agent, outgoing calls and the number of agents logged in over time. |
| **Queue position** | The caller’s place in the queue on arrival. |
| **Average duration** | How long answered conversations lasted. |
| **Average wait** | How long callers waited before an answer or an unsuccessful outcome. |
| **Recall** | Successful callbacks and average time from the failed call to the callback. |

For example, if average wait rises at midday, compare arrivals, entry positions and logged-in agents for the same time slot. Check [agent sessions](agents-ivr.md#sessions) before attributing the increase to a staffing change.

## Compare geographic areas {#area}

**Distribution → Geographic** groups incoming calls by area code, municipality, province or region. Use **Graphs → By Area** to compare their shares. The report uses the caller’s number to infer the area. A phone prefix cannot establish the caller’s physical location.

If a graph is empty, explicitly select a queue, agent, IVR or origin as appropriate. Some charts require a selection even when the summary shows all queues. Use **Show details** to inspect categories grouped under **Others**.
