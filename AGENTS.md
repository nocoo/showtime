# Showtime

Native macOS 14+ browser (Swift 6 tools / Swift 5 mode; WebKit + AVFoundation; Python 3.10+ CLI/MCP) for capture and H.264 recording.
Docs: [README](README.md) · [EN](docs/README.en.md) · [Studio](docs/studio.md) · [Dev/Release](docs/01-development-release.md) · [Versioning](docs/versioning.md) · [Signing](docs/signing.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- Checks: `scripts/test.sh` (S1+L1), `swiftlint lint --strict Sources Tests`, `scripts/version.py check`, `scripts/build.sh debug`.
- Release: `SHOWTIME_ARCH=universal scripts/build.sh release` (B1), `scripts/package_release.py --local-preview` (P1).
- Manual GUI (unlocked desktop; L4 needs FFmpeg): `scripts/test_integration.py` (L3) & `scripts/test_workflow.py` (L4) into fresh `artifacts/`.
- Root `package.json` is version/metadata-only (no root lockfile); React deps live only in `examples/overlay-react/`.

## Invariants

- Keep genuine WebKit/AppKit input and native windows; JS inspects/asserts only, never replaces clicks.
- Install/update tools only via AI Director; launch, navigation, and copying guides must not run Python or alter tools/PATH.
- Keep CLI/MCP in user support dir with shared schema/skills; keep dev paths/creds out of guides and bytecode out of signed apps.
- Launch on Orbit (never restore private URLs), keep [branding](docs/branding.md) loading, and isolate captures/connections in `artifacts/`.
- Preserve `FrameLayout`, even/proportional sizes, transparent overlays, and playable partial MP4s on cancel; report dup frames/FPS.
- `scripts/version.py` syncs Swift/plist from `package.json`; sync ZH/EN READMEs. Releases need auth and never alter other repos.

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml)); manual signed/notarized releases only (no CD).

- `L2`: `N/A`; `L3`/`L4`: `manual` (GUI); `G2` scans `examples/overlay-react/bun.lock`; local hooks `planned` (run `scripts/test.sh`).

## Skills

- `showtime` ([SKILL.md](skills/showtime/SKILL.md)): bundled CLI/MCP guide; sync with schema & `scripts/test_guides.py`.
- `showtime-project-demo` ([SKILL.md](skills/showtime-project-demo/SKILL.md)): bundled demo guide; sync with CLI/MCP & `scripts/test_guides.py`.

## Resources & Isolation

- Everyday (`studio.showtime.mac`): never use for docs checks; restore settings after runs.
- Isolated GUI: own bundle ID, `SHOWTIME_PORT`, `SHOWTIME_CONNECTION` in `artifacts/`; no whole-window motion checks.
