---
title: PBX Report
sidebar_position: 4
---

# PBX Report

Use **PBX Report** to check how calls reached the PBX, how queues handled them and how much outgoing calls cost. In NethVoice CTI, open **Applications** and select **PBX Report**. The report selector at the top of the left sidebar lists the reports you have permission to use.

## Choose a report {#choose}

| What do you want to find out? | Where to start |
| --- | --- |
| Who called, what happened and who still needs a callback? | [Queue calls and callbacks](queue-calls.md) |
| How many calls went unanswered and how quickly did agents answer? | [Queue performance](performance.md) |
| Which agent answered, when were agents logged in and which menu options did callers choose? | [Agents, sessions and IVR](agents-ivr.md) |
| When did calls peak and where did they come from? | [Queue dashboards and charts](charts.md) |
| Which number received a call or which group incurred a cost? | [Call records and costs](calls-costs.md) |

Use **Queue report** for activity within a queue. Use **CDR & cost report** for call records across the PBX or for your own calls. A call may reach the PBX, pass through a voice menu and then enter a queue. The time spent in the menu precedes the queue wait.

## Run and repeat a search {#filters}

1. Select the report and open a view. If the filters are hidden, select **Show filters**.
2. Select a period. Where grouping is available, choose day, week, month or year. To investigate a discrepancy, start with one day and one queue or phone number.
3. Set the other filters and select **Search**. Check **Active filters** before comparing two results.
4. To repeat the search, select **Save search**, give it a name and confirm. Use **Saved search** to retrieve it. Check the dates when you use it again.

On NS8, **Queue report** updates overnight. Today’s calls appear the next day in all views, including **Performance**, **Data** and **Graphs**. For current queue activity, open [Queue Manager in NethVoice CTI](../nethcti/other.md#queue-manager).

## Read and export results {#export}

Select **Show details** where available to see the numbers behind a chart. Charts with a limit of eight categories group additional entries under **Others**. Narrow the selection to examine a specific entry.

Use **Export CSV** for calculations. Some charts also offer **Export PDF** or **Export PNG**. Check the selected period and remove personal data you do not need before sharing an export.

If the maximum results warning appears, shorten the period or narrow the filters before calculating totals. An administrator can adjust **Settings → General → Max results** using the gear icon in the top toolbar.
