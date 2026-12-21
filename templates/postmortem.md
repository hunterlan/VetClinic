# Postmortem: <short description of what users experienced>

<!--
Blameless: describe what the system and the process allowed to happen, not who erred.
Write within a few days of the incident. Keep in docs/postmortems/YYYY-MM-DD-slug.md.
Guidance: SeniorProject/07-operability.md › Incidents and postmortems
-->

- **Date of incident:** YYYY-MM-DD   **Duration:** <hh:mm, detection → resolution>
- **Severity:** SEV1 | SEV2 | SEV3   **Status:** Draft | Final
- **Environment:** production | staging   **Real or game day:** real | chaos experiment <link>
- **Author:** <you>

## Summary

<Two or three sentences a non-engineer could understand.>

## Impact

- **Who / what was affected:** <users, features, data>
- **Size:** <failed requests, delayed emails, wrong invoices…>
- **SLO / error budget:** <budget consumed, e.g. "38 % of the monthly availability budget">
- **Data:** <lost? corrupted? recovered how?>

## Timeline (all times UTC)

| Time | Event |
|---|---|
| hh:mm | <trigger / first symptom> |
| hh:mm | <alert fired / you noticed — how?> |
| hh:mm | <diagnosis steps, what you tried> |
| hh:mm | <mitigation applied> |
| hh:mm | <resolved / verified> |

## Detection

<How did you find out? Would you have found out without looking? How long from start to detection, and why?>

## Contributing factors

<Plural on purpose. Technical, process, tooling, environmental (power, Windows Update, disk…). Ask "why" until you reach things you can change.>

1. <factor>
2. <factor>

## What went well

- <…>

## What went badly

- <…>

## Where we got lucky

- <things that could have made it much worse>

## Action items

| Action | Type (prevent / detect / mitigate / process) | Issue | Status |
|---|---|---|---|
| <action> | | #<n> | open |

## Lessons

<What you'd tell someone building a similar system. Link updated runbooks/ADRs.>
