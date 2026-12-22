# subtitle-skill

A deterministic subtitle Skill: it validates, generates, translates, burns in and muxes subtitles from a typed document. It
makes no editorial decisions (no transcription, diarization, wording or cue-splitting judgement). `README.md` and `SKILL.md`
have the full boundary.

If this file disagrees with the code or `docs/adr/`, they win; fix this file.

## Where to look

- `subtitle-skill contract --json` is the source for operations, formats, capabilities and errors (generated from
  `contract.py`, `errors.py`, `doctor.py`). Never keep a second copy of those lists.
- `docs/adr/`: decisions. Read the ADRs for the area you change.
- `ECOSYSTEM_ROADMAP.md`: open steps. `docs/maintainer-history.md`: how each feature was built and what was measured.

## Compatibility

- 1.0 promise (ADR-014, Velisa ADR-031): `subtitle.generate` and `subtitle.render` are `STABLE`; `subtitle.translate`,
  `subtitle.mux` and the newer opt-in fields ADR-014 lists are `EXPERIMENTAL`. A breaking change to a `STABLE` part needs the
  `major` label (`major-label-check.yml`), which only the owner applies.
- New behaviour is an opt-in field: without the field, the argv, the identity keys and the output stay the same, and a test
  says so.
- video-production-agent pins the contract. It runs `subtitle-skill run - --json` as a subprocess and compares `skill_id`
  exactly. Changing `operations`, `parameters` or `capabilities` means it must re-pin; say so in the pull request. Do not edit
  that repository from here.
- `engine_version` in a render response is always a non-empty string (`"unknown"` when it cannot be read): the agent treats
  `null` as an invalid result.

## ffmpeg-skill

- `engine.py` runs ffmpeg-skill's `scripts/caption.py` and `scripts/probe.py` directly. The dependency has a floor and no upper
  bound (ADR-003).
- `tests/fixtures/ffmpeg_skill_vendor/` is a fixed offline copy for CI. `vendor-drift.yml` runs the whole suite against
  ffmpeg-skill `main` daily and opens or comments on an issue when it fails. By hand: `python3 scripts/check_vendor_drift.py`.
- Check a flag's real behaviour by running it, not from its help text. Known traps:
  - `.mp4` / `.mov` mux silently drops a language tag that is not a 3-letter ISO 639-2 code; `.mkv` / `.webm` keep it.
  - `caption --fonts-dir` alone burns empty boxes and reports success, so `fonts.py` also names the family (ADR-010).
  - `caption.py` styles a whole burn, not a cue. Conflicting cue styles are `INVALID_INPUT`, never resolved by picking one.
- What cannot be honoured is refused with a reason, not approximated or dropped silently.

## Testing

```
pip install -e . pytest lxml
pytest -q
```

- Run the tests for what you changed once, and the full suite once at the end. A fix comes with a test that fails without it.
- Burn and mux tests need ffmpeg and a Japanese font (`fonts-noto-cjk`); without them they are skipped, so say so. When burned
  output changes, run them for real. A test that burns another script needs its font in `ci.yml` and `vendor-drift.yml` too.
- `ci.yml` does not clone ffmpeg-skill, on purpose: normal pull requests must not depend on another repository.

## Things intentionally NOT done, and why

- No PyPI publication until the owner decides; the README must keep saying so.
- No MCP server, plugin loader or OS SDK here.
- `SubtitleStyle.align` / `position` / `line` / `italic` are not forwarded to a plain burn: `caption.py` has no lossless
  equivalent.
