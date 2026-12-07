# dsh-farm-roster-streaming

Device identity, playback, population, measurement and operator presets.

This roster pack owns the `streaming` agent family. Every preset keeps peer delegation to the whole known roster and an independent reviewer path.

## Install

```sh
# from a standalone clone of this package
dsh plugin --profile <profile> add .

# from the monorepo root
dsh plugin --profile <profile> add ./plugins/farm-roster-streaming
```

Roster packages also require `dsh-deepseek-farm` in the same profile.

## Generated files

- `patches/roster.yml`
- `package.json` — manifest, DSH engine range and patch order
- `README.md`, `LICENSE`, `scripts/verify.mjs`, `.github/workflows/ci.yml`

Regenerate from the monorepo with `npm run harness:render`. Check drift with
`npm run harness:check`. A patch replaces a row's whole config, never a partial merge.

## Remove

Remove the package from the profile, or delete it from `profiles/farm-profiles.yaml` and run
the generator. No other plugin needs an edit.
