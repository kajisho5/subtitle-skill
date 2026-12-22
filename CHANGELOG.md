## v1.1.1 - 2026-12-22

- docs: keep only standing rules in CLAUDE.md and move its history to docs (#58) (faa5d70)
- docs(readme): give the older en-es OPUS-MT row its own explicit model directory (#57) (61f575d)
- docs(readme): opus-mt-en-zh is multi-target, list it as not yet supported (#56) (dbf238a)
- docs(readme): choosing an engine/model for English translation (opt-in, defaults unchanged) (#55) (d75568d)

## v1.1.0 - 2026-11-21

- feat(render): style presets as data (roadmap step 14) (#54) (0deb85d)

## v1.0.0 - 2026-11-21

- feat!: 1.0.0 - generate and render are STABLE; breaking changes to them only in a major release (ADR-014) (#53) (7f5aa88)

## v0.11.2 - 2026-11-21

- fix(render): refuse karaoke on overlapping cues (#45) (#52) (d50742a)

## v0.11.1 - 2026-11-21

- fix(render): mux with ffmpeg-skill 4.1+, which refuses --max-lines in mux mode (#37) (#51) (32c6a1e)

## v0.11.0 - 2026-11-20

- feat(render): caption quality for talking-head video (roadmap step 13) (#50) (31af99e)
- ci: a contract:breaking pull request on 1.x needs the major label (Velisa ADR-031 section 5) (#49) (c54fad6)
- ci: release gate leaves contract:* labels out of the count (#48) (5417e1e)
- ci: Velisa's reusable changelog-check/release-guard; dependencies PRs release a patch (D36, D37) (#47) (040b82b)
- ci(release): test the release commit before pushing; no release for chore/ci/docs-only changes (#46) (e0a7650)

## v0.10.3 - 2026-11-19

- ci: run contract-diff on every pull request (#44) (c3e4ca0)

## v0.10.2 - 2026-11-19

- ci: call Velisa's contract-diff on contract changes, one run per pull request (#43) (5c3fa9b)

## v0.10.1 - 2026-11-19

- ci: commit the contract as contract/contract.json (#40) (4093e7e)

## v0.10.0 - 2026-11-13

- feat(render): animated captions from cues via ffmpeg-skill caption (roadmap step 12) (#39) (91d2dcf)

## v0.9.2 - 2026-11-12

- docs(roadmap): animated captions from cues (animate, karaoke) through ffmpeg-skill caption (#38) (0805c0e)

## v0.9.1 - 2026-11-11

- fix(release): Dependabot labels cannot raise the release level (#36) (f4526eb)

## v0.9.0 - 2026-11-11

- feat(render): fonts_dir, a burn with the caller's own font files (#35) (eef35c7)

## v0.8.2 - 2026-11-11

- ci: fix the scheduled ffmpeg-skill compatibility check and report its failures (#34) (8a5f28b)

## v0.8.1 - 2026-11-11

- ci: stop running CI twice per pull request commit (#33) (ebf5014)

## v0.8.0 - 2026-11-06

- feat(render): shorts captions for vertical clips (roadmap step 11) (#32) (b243cf3)

## v0.7.0 - 2026-11-06

- feat: regional caption profiles (ja-broadcast), ruby and vertical text (roadmap step 10) (#31) (a4676dc)

## v0.6.0 - 2026-11-06

- feat(formats): TTML output as IMSC 1.1 Text Profile and EBU-TT-D (roadmap step 9) (#30) (dcfbb86)

## v0.5.0 - 2026-11-06

- feat(render): place captions away from faces (roadmap step 8) (#29) (e0bd945)

## v0.4.3 - 2026-11-06

- docs(roadmap): field review steps (2026-11-05) (#28) (6fe4f52)

## v0.4.2 - 2026-11-05

- docs(roadmap): step 8 (captions placed away from faces) and review (#27) (dc9c795)

## v0.4.1 - 2026-10-31

- ci: check ffmpeg-skill v3.0.0 alongside main in the compatibility workflow (#26) (ded29c8)

## v0.4.0 - 2026-10-31

- feat(translate): Argos weight licence check; add opus-mt and ollama engines (#25) (58e4882)

## v0.3.0 - 2026-10-31

- feat: machine translation and multi-language mux (roadmap steps 5 and 6) (#24) (69159a2)

## v0.2.4 - 2026-10-31

- docs: choose the subtitle translation engine (ADR-004, roadmap step 4) (#23) (4b9c1b9)

## v0.2.3 - 2026-10-31

- fix: single-source the version and the ffmpeg-skill dependency (roadmap step 1) (#22) (a60c26e)

## v0.2.2 - 2026-10-30

- ci: stop inferring major from PR titles; pin third-party actions by SHA (#21) (1606655)

## v0.2.1 - 2026-10-30

- fix: publish provides tool ids as subtitle/... (ADR-002) (#20) (047d570)

## v0.2.0 - 2026-10-30

- feat: ja/zh/ko locale profiles (width counting, kinsoku, per-locale defaults) (#19) (10020b4)

## v0.1.5 - 2026-10-30

- fix: report the release version, single-sourced from pyproject.toml (#18) (b02325b)

## v0.1.4 - 2026-10-30

- docs: subtitle translation is owned here (owner decision) (#17) (c506d55)

## v0.1.3 - 2026-10-30

- Add ECOSYSTEM_ROADMAP.md: gaps, wiring and PR-sized steps from the 2026-10-30 ecosystem audit (#16) (ace672c)

## v0.1.2 - 2026-10-25

- Add .github/FUNDING.yml (#15) (b8f3893)

## v0.1.1 - 2026-10-23

- ci: bump GitHub Actions (checkout v7, setup-python v7, codeql-action v4, github-script v9) (#14) (ebf9271)

# Changelog

## v0.1.0 - 2026-10-23

- ci: make release.yml parse (a comment held an empty ${{ }} expression) (#13) (51f034b)
- Add release automation, PR autolabeling, CodeQL, Dependabot, SECURITY.md (#7) (72f3d2e)
- ci: run the Python 3.9 jobs on ubuntu-24.04 (#10) (fcf491d)
- docs(readme): fresnel-style header with a Liquid Glass app icon (#9) (a950b38)
- fix: work with ffmpeg-skill 2.x; check compatibility instead of byte drift (#8) (d1a96ac)
- Wire SubtitleStyle.color/bold/size into caption.py burn (--color/--bold/--size) (#6) (608fa9d)
- Re-vendor ffmpeg-skill fixture to 0.12.2; expose --mode mux and --audio-stream on render (#4) (c061941)
- Fix engine_version null compatibility break with video-production-agent (d1b9773)
- Add ffmpeg-skill vendor drift detection; re-vendor _contract.py (0.9.1 -> 0.9.2) (6a83185)
- Add subtitle-skill install: Agent Skill discovery, matching ffmpeg-skill's flag convention (a6c4880)
- Add CLAUDE.md durable state, complete PyPI-ready package metadata (b2f6e33)
- Add provides: publish Capability ids for cross-repository discovery (29fe6d5)
- Add MIT LICENSE, matching ffmpeg-skill (264ee99)
- README: add a Support (GitHub Sponsors) section (8fa7583)
- README: add project logo to the hero (729031d)
- README: OSS landing page matching ffmpeg-skill's redesign as ecosystem reference (814dcc4)
- Restructure README as an OSS landing page (6749bdd)
- Implement subtitle-skill: typed validation, SRT/WebVTT generation, burn-in delegation (#1) (75b822c)
- Initial commit (2c5a1fc)

