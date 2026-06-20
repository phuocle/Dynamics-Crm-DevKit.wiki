# Review T4 Output

The Review window shows the code generated from the current T4 template and the current wizard selections. Use it before saving a custom template or making it the default.

## What Review Checks

Review runs the template through the same T4 pipeline used by item generation:

1. The current editor text is processed as T4.
2. The current wizard selection is passed as `Context`.
3. The generated code or T4 error messages are shown in the Review window.

## What To Verify

Before saving a template, check:

| Area | What to look for |
|---|---|
| Namespace | Uses `Context.PluginNameSpace` correctly. |
| Class name | Uses `Context.ClassWithOrder` when plugin order matters. |
| Registration metadata | Uses message, stage, execution mode, entity, and order consistently. |
| Images | Only generates image code when `Context.HasPreImage` or `Context.HasPostImage` is true. |
| Data provider | Every generated operation has the expected data source and helper calls. |
| Tests | Target-specific test code is only generated when `Context.HasTestTarget` is true. |
| T4 syntax | No `<#`, `<#=`, or `<#+` blocks remain in generated output. |

## Common T4 Errors

| Symptom | Likely cause |
|---|---|
| A line and column error is shown | C# code inside a T4 control block does not compile. |
| Generated code has a missing identifier | The template used a context property that is empty for this item type. |
| T4 syntax appears in output | A control block was not closed correctly. |
| A class name is duplicated | The template used `Context.Class` where `Context.ClassWithOrder` was needed. |

Return to [T4 Templates](T4-Templates) for the context property reference.
