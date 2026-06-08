# Example invocation

**Prompt:** "Turn our cloudza.ai discovery-engine intake into a reusable OD plugin."

**Expected behavior:**
1. Read `docs/plugins-spec.md`.
2. Capture the discovery-engine workflow (inputs: prospect signals; output:
   scoped architecture recommendation) into a new `generated-plugin/`.
3. Write SKILL.md + open-design.json; resolve plugin.repo via gh auth (or omit).
4. `od plugin validate` → `pack` → `install --source <abs path>`.
5. One summary turn, then stop. Point the user at the **Publish repo** /
   **Open Design PR** buttons rather than suggesting publish commands.
