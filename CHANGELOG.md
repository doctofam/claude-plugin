# Changelog

Every published content change requires a manifest version bump.

## 0.1.1

`clinic-administration` now comes verbatim from the canonical
`@doctofam/skills` package (`npx skills add doctofam/skills`), which is also
the MCP server's initialize-time instructions — one source, no drift. Its
frontmatter gains the `license`, `compatibility` and publisher `metadata` keys
the agentskills.io spec expects, and its description says when to use the skill
as well as what it does. The skill body is unchanged.

## 0.1.0

Initial source-ready release with one `clinic-administration` skill, the
hosted OAuth connector and explicit patient, clinical, write and
medical-decision exclusions.
