---
title: Call records and costs
sidebar_position: 5
---

# Call records and costs

Open **CDR & cost report** to find a call in the call detail records (CDR), compare traffic across lines or check outgoing call costs.

## Find a call {#records}

**PBX data** covers calls on the phone system. **Personal data** covers your calls. The available sections depend on your permissions. Each view provides a summary and a table of individual calls.

1. Choose **Inbound calls**, **Outbound calls** or **Local calls**. Local calls are calls between extensions.
2. Select the dates and, if useful, a time range. In **PBX data**, you can search by caller or callee. In **Personal data**, search by caller for inbound calls and by callee for outbound calls. In **Personal data → Local calls**, use date, time, outcome or duration.
3. Narrow the search by outcome, such as answered, unanswered, busy or failed. For **Max call duration**, choose a preset or enter the maximum total duration in seconds.
4. Select **Search**. Match the timestamp, source, destination and result. The phone system may mask part of the number according to your privacy settings.

For inbound calls, the **DID** is the public number dialled to reach the PBX. The **Trunk** is the connection that carried the call. For example, to find calls to a shared support number, filter by its DID, then narrow the destination to a queue, call group or voicemail. For outbound calls, use the trunk and destination filters to investigate a particular route.

## Search by number {#numbers}

Where the caller or callee filter is available, search for a contact, user or CTI group, or type a number. Use `*` for any sequence of digits and `|` to combine alternatives.

- `02*` matches numbers starting with `02`.
- `*789` matches numbers ending in `789`.
- `201|204` matches either extension.
- `333*|*999|*555*` matches numbers starting with `333`, ending in `999` or containing `555`.

## Compare duration and wait {#duration}

**Total duration** runs from the start of the call to its end. **Actual duration** measures the connected part. For an answered inbound call with a total duration of 90 seconds and an actual duration of 65 seconds, the CDR wait is `90 − 65 = 25` seconds.

The PBX can answer a call with a voice menu before it reaches an agent. To measure how long callers waited specifically in a queue, use [queue performance](performance.md#times).

## Read the dashboard {#dashboard}

The dashboard excludes today. Select a period, then compare the incoming lines by trunk or DID. If you leave either filter empty, the corresponding charts include all available entries.

| Question | Charts to check |
| --- | --- |
| Which lines are busiest? | Incoming call counts, average duration and average wait by trunk and by DID. |
| When does traffic peak? | Hourly distribution during office hours and monthly distribution over the selected period, by trunk or DID. |
| Where is traffic concentrated? | Inbound and outbound breakdowns by region and province. |
| Which calls account for the cost? | Outgoing calls by trunk and user group, cost by group and the ten users with the highest outgoing call costs. |

To investigate a high group cost, compare the group’s call count and cost over the same period. Then open **PBX data → Outbound calls** and inspect the duration, destination and cost of individual calls.

## Resolve missing destinations and incomplete results {#warnings}

- **Unknown destination prefixes.** Some numbers do not match a configured destination. Ask the administrator to check **Settings → Destinations** and the destination prefixes. For a cost discrepancy, also check **Costs** for the relevant trunk and destination and the currency under **General**.
- **Maximum results reached.** Narrow the filters or split the query into shorter periods that do not overlap. If the warning persists, ask the administrator to check [the results limit](index.md#export). An export of a limited result may omit calls.
