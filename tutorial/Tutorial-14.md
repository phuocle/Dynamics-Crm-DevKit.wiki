This tutorial shows the minimum DevOps shape for running DynamicsCrm.DevKit automation in CI/CD.

## Goal

Use `devkit` commands from a pipeline to deploy Dataverse assets without interactive login.

## Recommended Authentication

Use `ClientSecret` authentication for CI/CD. Store these values in the pipeline secret store:

| Secret | CLI option | Environment variable |
|---|---|---|
| Dataverse environment URL | `--url` | `DEVKIT_URL` |
| Azure AD application client ID | `--clientid` | `DEVKIT_CLIENT_ID` |
| Azure AD client secret | `--clientsecret` | `DEVKIT_CLIENT_SECRET` |
| Auth type | `--auth ClientSecret` | `DEVKIT_AUTH_TYPE=ClientSecret` |

Do not commit real secrets into `DynamicsCrm.DevKit.Cli.json`.

## Pipeline Steps

1. Restore NuGet packages and npm packages required by the projects being built.
2. Build the Visual Studio solution or the specific projects that produce deployable output.
3. Run DevKit CLI commands with a committed `DynamicsCrm.DevKit.Cli.json`.
4. Use one profile per pipeline stage, such as `DEV`, `TEST`, or `RELEASE`.

## Server-Side Deployment

Use `devkit server` for plugins, workflows, custom actions, custom APIs, data providers, and package projects:

```powershell
devkit server `
  --auth ClientSecret `
  --url $env:DEVKIT_URL `
  --clientid $env:DEVKIT_CLIENT_ID `
  --clientsecret $env:DEVKIT_CLIENT_SECRET `
  --json DynamicsCrm.DevKit.Cli.json `
  --profile RELEASE
```

## Web Resource Deployment

Use `devkit webresource` after the JavaScript or TypeScript project has been built:

```powershell
devkit webresource `
  --auth ClientSecret `
  --url $env:DEVKIT_URL `
  --clientid $env:DEVKIT_CLIENT_ID `
  --clientsecret $env:DEVKIT_CLIENT_SECRET `
  --json DynamicsCrm.DevKit.Cli.json `
  --profile RELEASE
```

## Solution Packaging

Use `devkit solution` when the pipeline needs to pack or extract solution files:

```powershell
devkit solution `
  --json DynamicsCrm.DevKit.Cli.json `
  --profile RELEASE
```

## Notes

- Prefer `ClientSecret` for unattended deployment.
- Use `FromPac` for local developer automation, not for a clean hosted pipeline unless PAC auth is provisioned in that runner.
- Keep pipeline profiles explicit and avoid reusing local developer profiles.
- Run only the commands needed for the changed component.

## Related

- [Connection](Connection)
- [Configuration](Configuration)
- [CLI Commands](CLI-Commands)
- [CLI server command](cli-server)
- [CLI webresource command](cli-webresource)
- [CLI solution command](cli-solution)
