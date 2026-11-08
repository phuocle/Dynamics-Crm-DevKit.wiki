You are updating the DynamicsCrm.DevKit MCP wiki documentation.

Read this file first, then read:

```text
<repo-root>\DynamicsCrm.DevKit.Wiki\mcp\mcp_template_doc.md
```

The template is the documentation contract. Follow it unless the user explicitly asks to change the structure.

## Repository Paths

All paths in this file are relative to the repository root:

```text
E:\src\github\Dynamics-Crm-DevKit\v5
```

Older copies of this prompt used `D:\github\Dynamics-Crm-DevKit\v5` (a different machine). Resolve every path below against the root above.

## Goal

Synchronize the MCP wiki docs with the real current MCP server/tool metadata.

The docs live here:

```text
<repo-root>\DynamicsCrm.DevKit.Wiki\mcp
```

Each tool gets exactly one page:

```text
mcp_<exact_tool_name>.md
```

The root index lives here:

```text
<repo-root>\DynamicsCrm.DevKit.Wiki\MCP-Tools.md
```

`MCP-Tools.md` must stay similar to:

```text
<repo-root>\DynamicsCrm.DevKit.Wiki\Analyzers.md
```

That means a compact Markdown table linking to each tool page. There is no `MCP.md` in this repo — do not create one.

## Non-Negotiable Rules

1. The exact tool description must come from the real MCP metadata for the current build.
2. Do not paraphrase `tool.description` in the `MCP Tool Description (Exact)` section.
3. Do not derive the final tool description from C# source comments if real MCP metadata is available.
4. Do not silently delete stale tool pages. If a tool disappeared, report the stale page and ask the user before deleting it.
5. Do not change `mcp_template_doc.md` unless the template itself must evolve. If you change it, explain why.
6. Preserve the existing page structure unless the user explicitly requests a new structure.
7. Preserve file naming: `mcp_<tool.name>.md`.
8. Update `MCP-Tools.md` whenever tool docs are added, removed, renamed, or token counts change.
9. Keep generated temp metadata outside the Wiki folder, or clean it up before finishing.
10. Do not run full solution builds for documentation-only work.
11. The live tool count is authoritative. Never hardcode a count from this prompt, from `mcp_template_doc.md` (which still mentions older counts such as 33/36), or from an old page. The count comes from `devkit mcp --tools` and the `tools/list` probe in the same run. Reference counts written anywhere else are informational only.
12. Touch only Wiki `.md` files in this task. The Wiki is a git submodule of the main repo: commit inside `DynamicsCrm.DevKit.Wiki` first, then the main repo picks up the pointer bump — and only when the user asks for a commit. Preserve unrelated working-tree changes everywhere.

## Source Of Truth

Preferred source, in order:

1. MCP `tools/list` response from a probe of the currently installed `devkit` (the build under `Published/<version>/` — see step 3 for the exact probe recipe).
2. MCP `resources/list` and `resources/templates/list` from the same probe run.

Also verify with:

```powershell
devkit mcp --tools
```

That command gives the tool count and one-line summaries only. Full descriptions and input schemas require the `tools/list` probe — do not document from the summary lines.

Caution: tool definitions exposed inside an AI session's own toolset may be stale until the MCP client reconnects (especially right after a release). The stdio probe of the installed `devkit.exe` wins over the session toolset whenever they disagree.

Source code is only for cross-checking category, implementation path, related resources, output shape, behavior notes, and examples. For real output shape, also cross-check:

```text
<repo-root>\DynamicsCrm.DevKit.Docs\TestAllMcpCall\
```

(one file per tool, numbered readonly `1`–`18` then mutation `19`–`40`; golden reference `3.get_audit_history.md`, format spec `format-template.md`).

Important source files:

```text
DynamicsCrm.DevKit.Cli/Mcp/McpServerHost.cs
DynamicsCrm.DevKit.Cli/Mcp/Tools/*.cs
DynamicsCrm.DevKit.Cli/Mcp/Resources/*.cs
DynamicsCrm.DevKit.Cli/Mcp/Tools/Models/*.cs
DynamicsCrm.DevKit.Cli/Mcp/Tools/Helper/*.cs
```

Category derives from the tool's `annotations.readOnlyHint` in `tools/list` (fastest), cross-checked against `[McpServerTool(ReadOnly = ...)]` on the tool method:

```text
readonly   (ReadOnly = true)
mutation   (ReadOnly = false)
```

These are the only two category values. Old pages using `basic`/`standard`/`advanced` are stale — replace them.

## Step-By-Step Workflow

### 1. Inspect current state

Run:

```powershell
Get-ChildItem -LiteralPath '<repo-root>\DynamicsCrm.DevKit.Wiki\mcp' -File |
  Select-Object Name,Length

Get-Content -LiteralPath '<repo-root>\DynamicsCrm.DevKit.Wiki\mcp\mcp_template_doc.md' -TotalCount 360

Get-Content -LiteralPath '<repo-root>\DynamicsCrm.DevKit.Wiki\MCP-Tools.md' -TotalCount 120
```

Confirm the existing structure before editing.

### 2. Verify MCP availability

Run:

```powershell
devkit mcp --tools
```

Record the current tool count from this output. It works from any folder — no connection needed.

If a full metadata probe fails with stderr `[DevKit MCP ERROR] --auth or --conn is required for MCP server`, that is NOT "MCP is dead": the server was started from a folder without a `.env`. Re-run the probe with the working directory set to a folder that has one (see step 3). Only stop and ask the user to restart MCP if the probe still fails from a `.env` folder. Do not update docs from stale memory.

### 3. Export real MCP metadata

Probe the installed CLI over MCP stdio (newline-delimited JSON-RPC):

1. Spawn `devkit mcp` with the working directory set to a folder containing a `.env` with `DEVKIT_*` connection values — for example `<repo-root>\DynamicsCrm.DevKit.Tests\TestAllInOne2`. The server walks up from cwd for `.env`; without it the server exits with the auth error above.
2. Send these lines to stdin, each on one line:
   - `initialize` request (`protocolVersion` e.g. `2024-11-05`, any `clientInfo`)
   - `notifications/initialized`
   - `tools/list`
   - `resources/list`
   - `resources/templates/list`
3. Collect the JSON-RPC results from stdout. The stderr log shows the server banner `DynamicsCrm.DevKit (all) <version>` — confirm the version matches the current build (`Const.Version` / `Published/<version>/` manifest) before trusting the export.
4. Save the three result objects outside the Wiki folder, for example:

```text
%TEMP%\devkit-mcp-docs\tools-list.json
%TEMP%\devkit-mcp-docs\resources-list.json
%TEMP%\devkit-mcp-docs\resource-templates-list.json
```

A small Node script (`node:child_process` spawn + line-buffered stdout parse) is the proven way to do this. Do not paste temp exports into the Wiki folder.

If the AI environment exposes DevKit MCP tool definitions directly and they are confirmed to come from the same current build (server banner/version match), those definitions may be used as equivalent metadata. Otherwise, use the probe responses.

### 4. Compare metadata to current docs

Build these sets:

```text
current_tools = tool.name from tools/list
current_pages = mcp_*.md except mcp_template_doc.md and update.prompt.md
expected_pages = mcp_<tool.name>.md for each current tool
```

Then determine:

```text
new tools: expected_pages not present
existing tools: expected_pages already present
stale pages: current_pages not in expected_pages
renamed tools: possible stale page + new tool pair, but do not assume
```

Rules:

- Create pages for new tools.
- Update pages for existing tools.
- Report stale pages. Do not delete stale pages unless the user asks.
- If a tool was renamed, create the new page and report the old page as stale.

### 5. Generate or update each tool page

For every current tool, create/update:

```text
<repo-root>\DynamicsCrm.DevKit.Wiki\mcp\mcp_<tool.name>.md
```

Use the skeleton in `mcp_template_doc.md`.

Recommended pipeline (proven 2026-11-08): generate the mechanical sections by script directly from the exported JSON — Summary table, `MCP Tool Description (Exact)` block, Parameters table, `Input Schema` block, token line — so descriptions and schemas are byte-exact by construction. Then author only the semantic sections (When To Use, Notes, Example, Output, Prompt Examples, resource reasons) from source code and the TestAllMcpCall reference. Finish with the validator in step 7 comparing every page back against the JSON.

Mandatory sections:

```text
## Summary
## MCP Tool Description (Exact)
## Parameters
## Input Schema
## Related MCP Resources
## When To Use
## Notes
## Example
## Output
## Prompt Examples
```

The exact description section must be:

```markdown
## MCP Tool Description (Exact)

```text
<tool.description copied exactly>
```
```

If description is empty:

```text
(No description returned by tools/list.)
```

Parameter descriptions must come from:

```text
tool.inputSchema.properties.<parameter>.description
```

Required fields must come from:

```text
tool.inputSchema.required
```

Defaults must come from schema defaults when present. If no default exists, write `-`.

File conventions: UTF-8 without BOM, CRLF line endings, no Markdown H1 headings (GitHub Wiki renders the page title from the file name), no leftover placeholders/markers in the finished page.

#### Related resources

Use resources from `resources/list` or `resources/templates/list`.

Related resources can be identified by:

```text
URI/name mentioned in tool.description
URI/name mentioned in parameter description
implementation source references (e.g. ToolResourceMap in McpServerHost.cs)
resource description explicitly naming the tool family
```

Only list resources that are useful for that tool. Do not list every resource on every page. Exception: the `read_instruction` tool is the resource reader itself — its page lists the full resource catalog.

If no related resources:

```text
This tool does not require any MCP resources.
```

#### Token estimate

Estimate each tool's token count from the single minified JSON object for that one tool as returned by `tools/list` (the whole object: `name`, `title`, `description`, `inputSchema`, `outputSchema`, `annotations`).

Use:

```text
o200k_base
```

Python/tiktoken may not be installed on this machine. The proven method is Node with `js-tiktoken` (`npm i js-tiktoken` in the temp folder, never in the Wiki):

```js
const { getEncoding } = require("js-tiktoken");
const enc = getEncoding("o200k_base");
const tokens = enc.encode(JSON.stringify(tool)).length;
```

Preferred wording:

```text
~123 tokens (tools/list tool JSON, o200k_base, measured YYYY-MM-DD)
```

If no tokenizer is available, use char_count/4 fallback and say so:

```text
~123 tokens (tools/list tool JSON, char_count/4 fallback, measured YYYY-MM-DD)
```

Do not include resource bodies in the tool token count.

#### Prompt examples

Every generated tool page must end with:

```markdown
## Prompt Examples

- "Show me how to use `<tool.name>` to <practical scenario>."
- "Use `<tool.name>` to <practical scenario>."
- "Check <target> with `<tool.name>` and summarize what I should do next."
```

Rules:

- Write at least three examples.
- Write examples in English.
- Make each example a natural user prompt, not a JSON input sample.
- Use practical Dataverse scenarios that match the tool purpose.
- Do not include Markdown H1 headings in generated tool pages. GitHub Wiki already renders the page title from the file name.

#### Implementation path

Use source code cross-checking to fill:

```text
DynamicsCrm.DevKit.Cli/Mcp/Tools/<ToolClass>.cs
```

Do not use absolute paths inside the page summary.

### 6. Update the root MCP index

Update:

```text
<repo-root>\DynamicsCrm.DevKit.Wiki\MCP-Tools.md
```

Keep the same compact table style as `Analyzers.md`.

Current expected columns:

```text
Tool | Category | Estimated Tokens | Notes
-----|----------|------------------|------
```

One row per current tool:

```markdown
`tool_name` | category | ~N tokens | [MCP title](https://github.com/phuocle/Dynamics-Crm-DevKit/wiki/mcp_tool_name)
```

Sort rows by category order and tool name, unless the current index already has a clearly intentional order. Category order:

```text
readonly
mutation
```

If a tool count changes, `MCP-Tools.md` must reflect the new count exactly.

### 7. Validate

Run a validation script or equivalent checks. Compare page content programmatically against the exported JSON — do not eyeball it.

Minimum checks:

```text
1. Current MCP tool count from devkit mcp --tools.
2. Number of generated tool pages equals current tool count.
3. Every expected filename exists (mcp_<tool.name>.md).
4. Every generated page has all mandatory sections.
5. Every exact description matches tools/list exactly — compare after normalizing line endings on both sides (the JSON meta uses \n inside strings; the wiki files are CRLF).
6. Every generated page has an estimated token count with the counting method recorded.
7. Every generated page has Related MCP Resources.
8. Every listed resource exists in resources/list or resources/templates/list.
9. Every generated page has a Prompt Examples section with at least three practical English prompts.
10. MCP-Tools.md has one row per current tool, with matching category and token estimate.
11. No temp metadata files remain in the Wiki folder.
12. No leftover placeholders/markers (FILL, TODO) and no H1 headings in any page.
13. Every page is UTF-8 without BOM with uniform CRLF line endings.
14. Parameters tables match inputSchema properties (names, order, required, defaults, exact descriptions).
```

Line-ending comparison note: normalize `\r\n` → `\n` on both the page excerpt and the JSON value before comparing; the content must be identical after normalization.

Example verification approach:

```powershell
$mcp = '<repo-root>\DynamicsCrm.DevKit.Wiki\mcp'
$pages = Get-ChildItem -LiteralPath $mcp -Filter 'mcp_*.md' -File |
  Where-Object { $_.Name -notin @('mcp_template_doc.md') }
$pages.Count
```

Also check git status:

```powershell
git -C '<repo-root>\DynamicsCrm.DevKit.Wiki' status --short -- MCP-Tools.md mcp
```

### 8. Final response

Report:

```text
- Current MCP tool count.
- Number of tool pages created/updated.
- New tools, if any.
- Stale pages, if any.
- Whether MCP-Tools.md was updated.
- Validation summary.
```

If stale pages exist and the user did not ask to delete them, explicitly say they were left in place.

## Do Not Do These

- Do not update from memory.
- Do not trust old generated pages as the metadata source.
- Do not trust the AI session's exposed toolset blindly — re-probe the installed devkit after any release.
- Do not treat the auth error from a probe started without `.env` as "MCP dead" — rerun from a `.env` folder first.
- Do not paraphrase exact descriptions.
- Do not delete stale pages silently.
- Do not hardcode any tool count written in this prompt, the template, or old pages — the live count wins.
- Do not place temporary JSON exports in the Wiki folder.
- Do not change unrelated Wiki files.
- Do not modify CLI source code for this documentation task.
- Do not run builds or tests for this documentation task.

## Prompt Examples

- "Update the MCP wiki docs from the current DevKit MCP metadata, keep the exact tool descriptions, and add practical prompt examples for every tool."
- "Regenerate the documentation for all MCP tools, verify the tool count, refresh the MCP index, and report any stale pages without deleting them."
- "Add a new MCP tool page from tools/list metadata, include related resources, input schema, output notes, and at least three English prompt examples."
