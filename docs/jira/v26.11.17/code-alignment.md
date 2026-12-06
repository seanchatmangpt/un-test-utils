# code-alignment — un-test-utils v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/un-test-utils`
- Branch at generation: main
- HEAD: aa86d5f164a67bd8db81429a2528ff61b3d12f00
- Tracked files: 1218
- Tracked docs markdown: 117

## Build manifests (tracked at the commit above)
- `package.json`
- `Justfile`
- `CLAUDE.md`
- `AGENTS.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 29
- `.claude`: 139
- `.ctu`: 1
- `.github`: 2
- `citty-test-utils`: 568
- `docs`: 138
- `examples`: 5
- `hive`: 54
- `packages`: 109
- `playground`: 36
- `projects`: 14
- `scratch`: 1
- `scripts`: 2
- `src`: 15
- `src-backup`: 55
- `temp-test-config`: 3
- `templates`: 5
- `test`: 42

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/un-test-utils
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
