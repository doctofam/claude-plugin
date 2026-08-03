# DoctoFam plugin for Claude

Read-only clinic administration inside Claude. This plugin connects to the
hosted DoctoFam MCP over OAuth and teaches Claude how to review safe clinic
metadata, bookable availability, provider display names, room and procedure
catalogs, non-identifying calendar blocks, subscription entitlements and
aggregate schedule counts.

## Requirements

A DoctoFam account with access to the intended organization. There is no API
key to copy and nothing to self-host.

## Example requests

- “List my clinics and show the administrative overview for the first one.”
- “Show aggregate schedule counts for the next seven days.”
- “Show bookable availability and provider display names.”
- “List room names and procedure-catalog prices.”
- “Show my plan status and safe entitlements.”

## Privacy and safety

The public connector does not expose patient identities or records,
individual appointment records, diagnoses, treatments, notes, medical
history, images or other clinical data. It cannot create, update, cancel,
message or delete records and does not diagnose, triage, prescribe, recommend
treatment or make medical decisions.

The account you authorize determines which organization Claude can access.
See the [privacy policy](https://www.doctofam.com/en/privacy-policy/) and
[connector documentation](https://www.doctofam.com/developers/#mcp).

## Contents

- `clinic-administration` — the single skill covering all ten read-only tools.
- `.mcp.json` — the hosted DoctoFam OAuth connector.

## Support and license

`info@doctofam.com` · [www.doctofam.com](https://www.doctofam.com/)

Apache-2.0. See [LICENSE](./LICENSE).
