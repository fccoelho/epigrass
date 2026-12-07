# Installing the Epigrass Creator Skill

This skill ships inside the Epigrass repository, at `skills/epigrass-creator/`,
and is also published on ClawHub:
<https://clawhub.ai/fccoelho/skills/epigrass-creator>

> Note: earlier instructions pointed at `github.com/fccoelho/opencode-skill-epigrass`.
> That repository does not exist; the skill has always lived inside `fccoelho/epigrass`.
> See issue #16.

## Option 1 — ClawHub (recommended)

```bash
clawhub install fccoelho/epigrass-creator
```

## Option 2 — copy from the Epigrass repository

```bash
git clone https://github.com/fccoelho/epigrass.git
cp -r epigrass/skills/epigrass-creator <your-agent-skills-dir>
```

Where `<your-agent-skills-dir>` is the skills folder of the agent you use, for
example `~/.openclaw/skills` (OpenClaw), `~/.nanobot/workspace/skills` (nanobot)
or `~/.claude/skills` (Claude Code).

If you are working from a local clone of Epigrass, you can also point the agent
at the skill directory in place, without copying:

```
<local-clone>/skills/epigrass-creator/
```

## Verifying the install

The skill is installed when `SKILL.md` sits next to `wizard.py` in the skill
directory:

```bash
ls <your-agent-skills-dir>/epigrass-creator/SKILL.md
```

The wizard itself needs only `python3`. GeoPackage/Shapefile/GeoJSON import
additionally needs `geopandas` (or `fiona`):

```bash
pip install geopandas
```

Running the wizard by hand is optional — the agent drives it through
`epigrass_wizard.py`:

```bash
python3 <your-agent-skills-dir>/epigrass-creator/epigrass_wizard.py
```
