# New WebResource

Use this page when DynamicsCrm.DevKit asks you to create a new Dataverse web resource for the selected local file.

The dialog appears when no matching existing web resource is found or when the action is explicitly creating a new web resource mapping.

## Fields

| Field | Description |
|---|---|
| Solution | Dataverse solution where the new web resource will be created. |
| Prefix | Publisher prefix from the selected solution. DevKit fills this automatically. |
| New Web Resource | Web resource name after the prefix. DevKit initializes this from the local file path. |
| OK | Creates the mapping and continues the action. |
| Cancel | Closes the dialog without creating a new mapping. |

## Naming

Use a path-like name after the publisher prefix:

```text
prefix_/entities/Account.js
prefix_/forms/contact.js
prefix_/html/Dialog.html
```

Keep source paths stable. The mapping is stored by local file path in `DynamicsCrm.DevKit.Config.json`.

## Related

* [Mapping WebResource](Mapping-WebResource)
* [WebResource Project Template](WebResource-Project-Template)
* [CLI webresource command](cli-webresource)

