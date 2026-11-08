## Summary

| Field | Value |
|---|---|
| Tool name | `manage_ribbon` |
| MCP title | `Manage classic Dataverse ribbon buttons and customizations` |
| Category | `mutation` |
| Implementation | `DynamicsCrm.DevKit.Cli/Mcp/Tools/ManageRibbonTool.cs` |
| Estimated token count | `~1119 tokens (tools/list tool JSON, o200k_base, measured 2026-11-08)` |
| Last verified | `2026-11-08` |

## MCP Tool Description (Exact)

```text
Classic RibbonDiffXml customization for Dataverse entities via 'devkit-ribbon' solution import. Actions: list | buttons | detail | update | undo. update runs validate → backup → import → PublishAll async; undo restores from a backup file. The update result's backupPath points to the pre-import backup — pass it as ribbonxml to action='undo' to restore.

WHEN TO USE:
- classic/legacy ribbon & button customization — 'ribbon', 'classic', 'legacy', 'button', 'custom button', 'action button', 'JavaScript button', 'sub_grid/homepage grid button', or generic button
- the 10 operations: add_button, update_button, hide_button, show_button, add_split_button, update_split_button, add_flyout_static, update_flyout_static, hide_flyout_item, show_flyout_item
- update_button identifies by 'button_id' (then 'label' = new value) or by 'label' (then 'new_label' = new value)
- add_button requires surface (form/main_grid/sub_grid), label, library, function, enable_library, enable_function. Optional: modern_image, tooltip_title, tooltip_description, sequence; grid buttons also support selection_min/selection_max.
- add_split_button requires those same fields plus non-empty items; add_flyout_static requires surface, label, items. Each item requires label, library, function, enable_library, enable_function. hide/show_button require button_id. hide/show_flyout_item require item_label and flyout_id or flyout_label.
- Read docs://instructions_for_manage_ribbon BEFORE update: it specifies the JSON string format, required and optional fields for every operation, and examples. Do not guess fields.
- entity_name and web-resource fields resolve Display Name contains first, then logical/unique/schema
- NOT for the modern Power Fx command bar (appaction)

RELATED TOOLS:
- manage_command → modern Power Fx command bar (appaction)
- get_system_jobs → poll the PublishAll async job
- publish_customizations → manual publish if the async publish did not finish
- manage_webresource → list/verify web resources used as button libraries and icons
```

## Parameters

| Name | Type | Required | Default | Description |
|---|---|:---:|---|---|
| `action` | `string` | No | `""` | 'list', 'buttons', 'detail', 'update', or 'undo'. |
| `entity_name` | `string` | No | `""` | Entity Display Name or logical name. Required: detail/update/undo/buttons. |
| `operations` | `string` | No | `""` | update: non-empty JSON array serialized as a string. Each object has an action and action-specific fields; read docs://instructions_for_manage_ribbon for the complete contract and examples. |
| `ribbonxml` | `string` | No | `""` | undo: backup file path from result.backupPath. update: alternatively, inline RibbonDiffXml or a file path; applied as a patch preserving missing existing elements. If operations is provided it takes precedence. |

## Input Schema

```json
{
  "type": "object",
  "properties": {
    "action": {
      "description": "'list', 'buttons', 'detail', 'update', or 'undo'.",
      "type": "string",
      "default": ""
    },
    "entity_name": {
      "description": "Entity Display Name or logical name. Required: detail/update/undo/buttons.",
      "type": "string",
      "default": ""
    },
    "operations": {
      "description": "update: non-empty JSON array serialized as a string. Each object has an action and action-specific fields; read docs://instructions_for_manage_ribbon for the complete contract and examples.",
      "type": "string",
      "default": ""
    },
    "ribbonxml": {
      "description": "undo: backup file path from result.backupPath. update: alternatively, inline RibbonDiffXml or a file path; applied as a patch preserving missing existing elements. If operations is provided it takes precedence.",
      "type": "string",
      "default": ""
    }
  }
}
```

## Related MCP Resources

| Resource | URI / URI template | MIME type | Reason |
|---|---|---|---|
| `instructions_for_manage_ribbon` | `docs://instructions_for_manage_ribbon` | `text/markdown` | The tool description says to read docs://instructions_for_manage_ribbon BEFORE update — it specifies the JSON operations format, required/optional fields for all 10 operations, and examples. |

## When To Use

- Add a classic ribbon button to a form, homepage grid, or sub-grid — with JavaScript command/enable rules, icons, tooltips, and multi-select constraints — via the `add_button` operation.
- Re-shape existing classic buttons: update labels or handlers, hide/show buttons, or build split buttons and static flyouts with child items.
- Inventory ribbon customizations: `list` shows which entities have ribbon diffs, `buttons` shows the buttons per surface, and `detail` breaks down CustomActions, CommandDefinitions, EnableRules, and LocLabels.
- Apply a set of operations atomically in one `update` call (validate → backup → solution import → PublishAll) instead of editing RibbonDiffXml by hand.
- Roll back a bad ribbon change with `undo` using the backup file returned by the previous `update`.

## Notes

- `update` and `undo` are gated behind the System Administrator role; both write through the `devkit-ribbon` solution import and start PublishAll asynchronously (the result carries `asyncJobId` and a `WaitReason`).
- Read docs://instructions_for_manage_ribbon before `update` — `operations` is a JSON array serialized as a string, each object with an `action` plus operation-specific fields; guessing fields fails validation. `operations` takes precedence over raw `ribbonxml`.
- Every `update`/`undo` backs up the current ribbon to `.devkit/manage_ribbon/{entity}/` first; the result's `backupPath` is the input for `undo` (`ribbonxml` parameter).
- While a PublishAll/solution-import job is still running, ribbon readbacks (`buttons`/`detail`) are blocked with a wait reason — poll `get_system_jobs` instead; after three polls (~210 s) stop and report rather than reading back.
- Dry-run mode: `update` and `undo` return a `[DryRun]` summary (`status: "not_executed"`) without importing anything.
- Entity and web-resource names resolve Display Name contains first, then logical/unique/schema name.
- Not for the modern Power Fx command bar (appaction) — use `manage_command` for that.

## Example

```json
{
  "action": "update",
  "entity_name": "case",
  "operations": "[{\"action\":\"add_button\",\"surface\":\"form\",\"label\":\"Escalate\",\"library\":\"v4_/entities/Case.ribbon.js\",\"function\":\"DevKit.Ribbon.onEscalateClick\",\"enable_library\":\"v4_/entities/Case.ribbon.js\",\"enable_function\":\"DevKit.Ribbon.canEscalate\"}]"
}
```

## Output

Success returns structured JSON (`ManageRibbonResult`) with a `[Success]`-prefixed `summary` line; `list`/`buttons`/`detail` return the entities, per-surface button counts, and ribbon diff components found, while `update`/`undo` return `entityName`, the applied operations summary, `backupPath`, `asyncJobId` for the started PublishAll, `published: false` until the async job finishes, and a `WaitReason` telling you to wait before ribbon readback. Errors return `[Error]` text with a `[Hint]` (e.g. the operations JSON contract or the System Administrator gate) and `IsError: true`; dry-run uses a `[DryRun]` prefix with `status: "not_executed"`.

## Prompt Examples

- "Show me how to use `manage_ribbon` to add a JavaScript button to the case form's classic ribbon."
- "Use `manage_ribbon` to hide the obsolete Merge button from the account homepage grid."
- "Check the current ribbon buttons on the lead entity with `manage_ribbon` and summarize what I should do next."
