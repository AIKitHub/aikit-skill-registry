# healthvietnam-skills installation guide

Install the five `CC BY 4.0` clinical, nutrition, and multilingual health literacy Agent Skills from
[`healthvietnam/healthvietnam.com`](https://github.com/healthvietnam/healthvietnam.com).

Included skills:

- `lab-result-interpreter` — Reference-range context and follow-up questions for common blood/lab panels.
- `maternal-and-family-wellness` — Antenatal, pediatric, and caregiver education guides with red-flag triage.
- `medical-qa-research` — Cited clinical, medication, and preventive-care Q&A in 8 languages.
- `nutrition-and-diet-planner` — WHO Asia-Pacific BMI, BMR/TDEE, and dietary guidance.
- `sea-multilingual-health-navigator` — Localized health topic navigation across 8 live and 7 gateway languages.

## Safety notes

- Educational and research reference only; not a substitute for diagnosis or care by a licensed clinician.
- When connecting the optional zero-auth read-only Remote MCP server (`https://healthvietnam.com/mcp`), **never** send personally identifiable information (PII), patient names, national IDs, or identifiable medical records over HTTPS. Use de-identified queries and numbers only.

## Step 1: Clone upstream

```shell
git clone https://github.com/healthvietnam/healthvietnam.com.git /tmp/healthvietnam-skills
```

## Step 2: Install into your project

Copy any or all five skill directories into the skill directory for your Agent.

```shell
# Cursor
mkdir -p .cursor/skills
cp -R /tmp/healthvietnam-skills/skills/* .cursor/skills/

# Codex
mkdir -p .agents/skills
cp -R /tmp/healthvietnam-skills/skills/* .agents/skills/

# Claude Code
mkdir -p .claude/skills
cp -R /tmp/healthvietnam-skills/skills/* .claude/skills/
```

## Step 3: Optional zero-auth Remote MCP setup

No API key or account is required. Add the streamable HTTP server to your MCP client config:

```json
{
  "mcpServers": {
    "healthvietnam": {
      "type": "http",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

## Step 4: Verify

- Confirm each copied directory under your agent's `skills/` folder contains a `SKILL.md` file.
- Ask your Agent to interpret a de-identified lab value with `lab-result-interpreter` or retrieve cited condition references with `medical-qa-research`.

## Upgrade

Pull the latest upstream skills and copy them again:

```shell
git -C /tmp/healthvietnam-skills pull
```
