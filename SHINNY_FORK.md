# Shinny fork notes

- Upstream baseline: `amplitude/Amplitude-Swift` tag `v1.17.5`
  (`4131e9147e4cfaf1717247afa3bab26875c1f15f`)
- Local change: add `Configuration.forceDisableDiagnostics`. When enabled,
  diagnostics starts disabled and receives no remote-config client, so remote
  config cannot enable diagnostics or `CrashCatcher`.
- Native dependency baseline: pin AmplitudeCore to `1.4.5`, matching the app's
  analyzed and validated dependency graph.
- Compatibility: the option defaults to `false`, preserving upstream behavior.
- Removal condition: remove this fork after an upstream release provides an
  equivalent hard-disable guarantee and the app has migrated to that release.
