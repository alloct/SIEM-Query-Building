# Detection Engineering

Detection queries and threat hunts I've written for CrowdStrike Falcon. Each query opens with a header listing its purpose, the MITRE
ATT&CK techniques it covers, the data it needs, what it returns, and where to
tune it.

## CrowdStrike Falcon / LogScale (CQL)

| Query | Type | ATT&CK |
| --- | --- | --- |
| [ClickFix / paste-and-run execution](crowdstrike-logscale/clickfix-execution.logscale) | Detection | T1204.004, T1059.001, T1218 |
| [Windows brute force / password spraying](crowdstrike-logscale/windows-brute-force.logscale) | Detection, severity-scored | T1110.001, T1110.003 |
| [Removable media exfiltration](crowdstrike-logscale/removable-media-exfiltration.logscale) | Detection | T1052.001 |
| [Cloud storage exfiltration](crowdstrike-logscale/cloud-storage-exfiltration-hunt.logscale) | Hunt | T1567.002 |

### Using a query

1. Open Advanced Event Search in Falcon, or a LogScale search.
2. Paste the query and set a time range. Start with 7 days to see your baseline.
3. Work through the **Tuning** notes in the header before you turn a query into a
   scheduled search or correlation rule.

Queries that use `#repo="base_sensor"` expect Falcon sensor telemetry. Change
the repo tag if your data lives somewhere else.

## Conventions

- One query per file, with a `.logscale` extension.
- Every file starts with the standard header block.
- Thresholds and allow-lists are marked in comments, so tuning never
  requires reading the logic.

## Disclaimer

These queries are shared for defensive use and learning. Test and tune them
in your own environment before relying on them for alerting.
