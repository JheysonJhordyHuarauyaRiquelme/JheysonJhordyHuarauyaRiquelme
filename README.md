## Hi, I'm Jheyson 👋

Backend developer (.NET · SQL Server · Python) from Peru, studying Systems Engineering at the
Universidad Nacional Agraria de la Selva (UNAS). I like building tools that make database
changes safer and less stressful.

### 🛡️ Featured project: [sprocguard](https://github.com/JheysonJhordyHuarauyaRiquelme/sprocguard)

A safety net for SQL Server stored procedures. It captures what a procedure does today
(result sets, table writes, errors) and tells you exactly what changed after someone, or an
AI agent, edits it.

- Available as a CLI on [PyPI](https://pypi.org/project/sprocguard/), an MCP server for AI
  agents, and a [GitHub Action](https://github.com/marketplace/actions/sprocguard-verify)
- Open source (MIT), with contributions from the community
- Article: [A "harmless" refactor changed a total from 33.75 to 33.80](https://dev.to/jheyson_jhr/a-harmless-refactor-changed-a-total-from-3375-to-3380-heres-how-i-catch-that-in-sql-server-32bp)

```text
$ sprocguard verify dbo.usp_PlaceOrder
FAIL  dbo.usp_PlaceOrder: 3/5 case(s) behave exactly as in the baseline.
  XX  VIP customer gets 10% off
        - Result set #1, row 1: Total "33.75" -> "33.80"
```

### 🧰 What I work with

`C#` `.NET` `SQL Server` `T-SQL` `Python` `GitHub Actions` `MCP`

### 📫 Where to find me

[LinkedIn](https://www.linkedin.com/in/jheyson-huarauya) · [dev.to](https://dev.to/jheyson_jhr)

Issues labeled [good first issue](https://github.com/JheysonJhordyHuarauyaRiquelme/sprocguard/labels/good%20first%20issue)
in sprocguard are a good place to start if you'd like to contribute.
