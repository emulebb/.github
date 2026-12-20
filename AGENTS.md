# Rules

- Read `EMULEBB_WORKSPACE_ROOT\repos\emulebb-tooling\docs\WORKSPACE-POLICY.md`
  first; it is authoritative for workspace-wide rules.
- Start from
  `EMULEBB_WORKSPACE_ROOT\repos\emulebb-tooling\docs\reference\AGENT-CHECKLIST.md`
  for the repeatable operating path.

This repository holds the public GitHub **organization profile** for the eMule
broadband edition org. Its only published artifact is `profile/README.md`, which
GitHub renders on the `emulebb` org landing page. Everything below is this repo's
local deltas only.

## Hard Rules

- The org profile is **text-first**, with the operator-approved proposal-5 Rust
  donkey identity image as its only in-page artwork. Use the shared contract's
  reviewed asset origin, explicit dimensions and descriptive alt text. Do not
  regenerate the image or add screenshots and unrelated artwork.
- Treat `emulebb-tooling` active/reference docs as the source of truth. The
  profile summarizes and links; it does not invent feature or release facts.
- Treat `emulebb-tooling\manifests\public-presence.v1.json` as the source for
  current lanes, repository roles, compatibility references, and public links.
  Regenerate `profile\README.md` with
  `python ..\emulebb-tooling\helpers\public-presence.py render-org-profile
  --output profile\README.md`; do not hand-edit generated profile content.
- Only shipped, landed, passed, or release-proven features belong in the public
  profile copy. Keep Rust release references in step with the public-presence
  contract and place legacy MFC releases under compatibility and diagnostics.
- Keep English canonical.
- Preserve technical terms such as `eD2K`, `Kad`, `REST`, `JSON`, `API`, `VPN`,
  `UPnP/NAT`, `x64`, `ARM64`, repo names, file paths, URLs, and code identifiers.
- Use granular commits: keep policy, content, and link/badge changes separate.
- Files are UTF-8 with LF endings (`.gitattributes`, `.editorconfig`).
