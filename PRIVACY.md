# Privacy

Dev-Box is a container image and Helm chart for a self-hosted, air-gapped development environment.
It has no account with the developer and sends nothing to the developer.

- **Your code and settings** live in the workspace and code-server volumes (PVCs in Kubernetes, or the
  `workspace/` folder with Compose) on infrastructure you control.
- **Telemetry and updates are off.** The bundled code-server settings set `telemetry.telemetryLevel`
  to `off` and turn off update and extension update checks, so the editor does not contact Microsoft,
  Open VSX or the code-server project at run time.
- **Access** is protected by the code-server password you set. Anyone with it can run commands in the
  container.
- **Build time only:** building the image downloads Go, Zarf, code-server, the .NET SDK, Go tools and
  extensions from their official sources, which see the build machine's IP address under their own
  privacy policies. The offline bundle and Zarf package need no network once built.
